# 限流算法

## 背景与痛点

Web3 后端 API（RPC 节点代理、索引器、交易所 API）面临比 Web2 更严重的流量压力：MEV bot 高频轰炸、DDoS 攻击、链上清算高峰。不做限流，一个 API 被刷爆会导致所有用户不可用。

## 核心模块

### 1. 固定窗口 (Fixed Window)

```go
// 最简单的方案，但边界突变问题严重
type FixedWindowLimiter struct {
    limit    int
    window   time.Duration
    counters map[string]int
    mu       sync.Mutex
}

func (l *FixedWindowLimiter) Allow(key string) bool {
    l.mu.Lock()
    defer l.mu.Unlock()
    // 问题: 窗口边界时可能放行 2x 请求
    if l.counters[key] < l.limit {
        l.counters[key]++
        return true
    }
    return false
}
```

### 2. 滑动窗口 (Sliding Window) — 生产推荐

```go
import "github.com/go-redis/redis/v8"

// Redis + Lua 原子操作实现滑动窗口
const slidingWindowScript = `
local key = KEYS[1]
local window = tonumber(ARGV[1])
local limit = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

-- 移除过期记录
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

-- 获取当前窗口请求数
local count = redis.call('ZCARD', key)
if count < limit then
    redis.call('ZADD', key, now, now .. '-' .. count)
    redis.call('EXPIRE', key, math.ceil(window / 1000))
    return 1
end
return 0
`

type SlidingWindowLimiter struct {
    rdb    *redis.Client
    window time.Duration
    limit  int
}

func (l *SlidingWindowLimiter) Allow(ctx context.Context, key string) bool {
    result, _ := l.rdb.Eval(ctx, slidingWindowScript,
        []string{key},
        l.window.Milliseconds(), l.limit, time.Now().UnixMilli(),
    ).Int()
    return result == 1
}
```

### 3. 令牌桶 (Token Bucket) — 允许突发

```go
type TokenBucket struct {
    rate       float64 // 每秒生成令牌数
    capacity   float64 // 桶容量
    tokens     float64
    lastRefill time.Time
    mu         sync.Mutex
}

func (tb *TokenBucket) Allow() bool {
    tb.mu.Lock()
    defer tb.mu.Unlock()
    
    now := time.Now()
    // 补充令牌
    elapsed := now.Sub(tb.lastRefill).Seconds()
    tb.tokens = math.Min(tb.capacity, tb.tokens + elapsed*tb.rate)
    tb.lastRefill = now
    
    if tb.tokens >= 1 {
        tb.tokens--
        return true
    }
    return false
}
```

### 4. 漏桶 (Leaky Bucket) — 恒定速率

```go
// 请求先入队，以固定速率处理
// 队列满了就拒绝
type LeakyBucket struct {
    rate     time.Duration // 处理间隔
    queue    chan struct{}
}

func NewLeakyBucket(capacity int, rate time.Duration) *LeakyBucket {
    lb := &LeakyBucket{
        rate:  rate,
        queue: make(chan struct{}, capacity),
    }
    go lb.drain()
    return lb
}

func (lb *LeakyBucket) drain() {
    ticker := time.NewTicker(lb.rate)
    for range ticker.C {
        <-lb.queue // 以恒定速率释放
    }
}

func (lb *LeakyBucket) Allow() bool {
    select {
    case lb.queue <- struct{}{}:
        return true
    default:
        return false // 桶满，拒绝
    }
}
```

## 核心原理

### 令牌桶算法：突发容忍的数学原理

限流算法的选择本质是在**平滑度 vs 突发容忍度**之间的权衡。

**第 1 层：四种限流算法对比**

| 算法 | 原理 | 突发容忍 | 实现复杂度 | 适用场景 |
|------|------|---------|-----------|----------|
| 固定窗口 | 计数器在整秒重置 | 边界双倍击穿 | 最低 | 不推荐 |
| 滑动窗口 | 过去 N 秒内的请求计数 | 可控 | 中（Redis Sorted Set） | API 限流 |
| 令牌桶 | 以固定速率补充令牌，请求消耗令牌 | 高（桶容量 = 最大突发） | 中（Lua 原子操作） | 允许突发 |
| 漏桶 | 请求进入 FIFO 队列，固定速率处理 | 零（强制排队） | 中 | 流量整形 |

**第 2 层：令牌桶的核心公式**

```
令牌补充速率: r (tokens/second)
桶容量: b (max tokens)

当前令牌数 = MIN(b, 上次令牌数 + r × (now - last_refill_time))

如果 当前令牌数 ≥ 1: 消耗 1 令牌，放行
如果 当前令牌数 < 1: 拒绝
```

**第 3 层：分布式限流的 Redis Lua 原子操作**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant GW as API Gateway
    participant Redis as Redis

    Client->>GW: GET /api/nfts (第 101 次请求)
    GW->>Redis: EVAL rate_limiter.lua<br/>KEYS[1]=ratelimit:user:0x...<br/>ARGV[1]=100 (limit)<br/>ARGV[2]=60 (window)
    
    Note over Redis: Lua 脚本原子执行：<br/>1. GET 当前计数<br/>2. if count < limit: INCR + EXPIRE<br/>3. return {allowed, remaining, retry_after}
    
    alt 未超限
        Redis-->>GW: {1, remaining=30}
        GW->>GW: 放行
        GW-->>Client: 200 OK
    else 超限
        Redis-->>GW: {0, remaining=0, retry_after=15}
        GW-->>Client: 429 Too Many Requests<br/>X-RateLimit-Retry-After: 15
    end
```

> 为什么用 Redis Lua 而不用 `INCR` + `EXPIRE` 两条命令？因为它们是两次网络往返——`INCR` 成功后如果 `EXPIRE` 失败（网络异常），Key 永不过期，用户被永久限流。Lua 脚本在 Redis 内部原子执行，消除了这个竞态条件。

## 面试痛点与核心逻辑

1. **令牌桶 vs 漏桶区别？**
   → 令牌桶：允许突发（基于时间流逝补充令牌）
   → 漏桶：恒定速率（强制排队，拒绝突发）

2. **为什么分布式限流要用 Redis？**
   → 多实例部署时，本地计数器无法共享
   → Redis Lua 脚本保证原子性

3. **固定窗口的致命缺陷？**
   → 窗口边界时两个窗口的请求叠加，实际 QPS 达到 2x 限制

4. **Web3 API 限流特殊性？**
   → RPC 节点有限流（Infura/Alchemy 按计划）
   → 需要在网关层做聚合限流，防止单一用户耗尽配额

## 参考资料

- [Redis Rate Limiting 模式](https://redis.io/docs/latest/develop/use/patterns/rate-limiting/) — 固定窗口、滑动窗口、令牌桶实现
- [NGINX 限流模块](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) — 漏桶算法限流
- [Envoy Rate Limiting](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/ratelimit/v3/rate_limit.proto) — 服务网格全局限流
- [Token Bucket 算法](https://en.wikipedia.org/wiki/Token_bucket) — 令牌桶算法原理与数学分析
- [node-rate-limiter-flexible](https://github.com/animir/node-rate-limiter-flexible) — Node.js 限流库（支持 Redis / Memory / Cluster）
