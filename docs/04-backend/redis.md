# Redis 缓存与消息系统

## 背景与痛点

Redis 在 Web3 后端的定位远超"缓存"二字——它是分布式锁的协调者、事件总线的中枢、限流计数器的原子操作引擎。但实际使用中常见以下痛点：

1. **缓存策略选错**：Cache-Aside、Read-Through、Write-Behind 各有适用场景，用错导致缓存与数据库不一致。
2. **分布式锁的死锁**：SETNX + EXPIRE 分两步执行，如果在 SETNX 之后、EXPIRE 之前进程崩溃，锁永不释放。
3. **大 Key 问题**：把整张事件表缓存到一个 Key 里，序列化/反序列化耗时、网络传输阻塞、DEL 操作阻塞主线程。
4. **热 Key 倾斜**：热门 NFT 集合的元数据被频繁请求，单 Key QPS 撑爆一个 Redis 分片。
5. **发布订阅的可靠性陷阱**：Redis Pub/Sub 不持久化消息，消费者离线期间的消息直接丢失。

## 核心模块（含Demo代码）

### 缓存策略 — Cache-Aside（旁路缓存）

```typescript
// cache-aside.ts
import Redis from 'ioredis';
const redis = new Redis();

async function getNftMetadata(tokenId: string): Promise<NftMetadata> {
  const cacheKey = `nft:metadata:${tokenId}`;

  // 1. 先查缓存
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }

  // 2. 缓存未命中，查数据库
  const metadata = await db.nft.findUnique({ where: { tokenId } });
  if (!metadata) {
    // 缓存空值防止穿透（TTL 短一些）
    await redis.setex(cacheKey, 60, 'NULL');
    throw new NotFoundError(`NFT ${tokenId} not found`);
  }

  // 3. 回填缓存（TTL 30 分钟 + 随机抖动防止雪崩）
  const ttl = 1800 + Math.floor(Math.random() * 300);
  await redis.setex(cacheKey, ttl, JSON.stringify(metadata));
  return metadata;
}

// 4. 写操作时删除缓存（而非更新）
async function updateNftMetadata(tokenId: string, data: Partial<NftMetadata>) {
  await db.nft.update({ where: { tokenId }, data });
  await redis.del(`nft:metadata:${tokenId}`); // 删除而非更新
}
```

**为什么"删除"而非"更新"缓存**？并发写操作可能以错误顺序更新缓存，删除后下次读操作会从 DB 加载最新数据，天然避免竞态条件。

### 分布式锁 — Redlock 简化实现

```typescript
// distributed-lock.ts
import Redis from 'ioredis';
import crypto from 'crypto';

async function acquireLock(
  redis: Redis,
  resource: string,
  ttlMs: number = 10000
): Promise<string | null> {
  const lockValue = crypto.randomUUID();
  const lockKey = `lock:${resource}`;

  // ✅ 正确：SET key value NX PX ttl —— 原子操作
  const result = await redis.set(lockKey, lockValue, 'PX', ttlMs, 'NX');
  if (result === 'OK') return lockValue;
  return null;
}

async function releaseLock(
  redis: Redis,
  resource: string,
  lockValue: string
): Promise<boolean> {
  const lockKey = `lock:${resource}`;

  // Lua 脚本保证"GET + DEL"原子性：只有 value 匹配才删除
  const script = `
    if redis.call("GET", KEYS[1]) == ARGV[1] then
      return redis.call("DEL", KEYS[1])
    else
      return 0
    end
  `;
  const result = await redis.eval(script, 1, lockKey, lockValue);
  return result === 1;
}

// 使用示例：防止同一交易被重复处理
async function processTransaction(txHash: string) {
  const lockValue = await acquireLock(redis, `tx:${txHash}`, 30000);
  if (!lockValue) {
    console.log(`Transaction ${txHash} is already being processed`);
    return;
  }
  try {
    // 处理交易...
    await doProcess(txHash);
  } finally {
    await releaseLock(redis, `tx:${txHash}`, lockValue);
  }
}
```

**Redlock 算法核心**：在 N 个独立 Redis 节点上获取锁，超过半数成功且总耗时 < TTL 才算获取成功，防止单点 Redis 故障导致锁失效。

### 发布订阅 — Redis Stream（替代 Pub/Sub）

```typescript
// redis-stream.ts — 生产者
import Redis from 'ioredis';

// 生产者：链上事件监听器
async function publishEvent(event: ChainEvent) {
  await redis.xadd(
    'stream:chain-events',
    'MAXLEN', '~', 100000, // 近似上限，超出自动裁剪
    '*', // 自动生成 entry ID
    'blockNumber', event.blockNumber.toString(),
    'txHash', event.txHash,
    'eventName', event.eventName,
    'payload', JSON.stringify(event.params),
  );
}

// 消费者组：多个 worker 并行消费
async function startConsumer(consumerName: string) {
  // 创建消费者组（幂等）
  try {
    await redis.xgroup('CREATE', 'stream:chain-events', 'event-processors', '0', 'MKSTREAM');
  } catch (err: any) {
    if (!err.message.includes('BUSYGROUP')) throw err;
  }

  while (true) {
    // 读取消息：阻塞 2 秒，每次取 10 条
    const results = await redis.xreadgroup(
      'GROUP', 'event-processors', consumerName,
      'COUNT', 10,
      'BLOCK', 2000,
      'STREAMS', 'stream:chain-events', '>', // '>' 表示只读新消息
    );

    if (!results) continue;

    for (const [, messages] of results) {
      for (const [id, fields] of messages) {
        await processStreamMessage(fields);
        // 确认消费
        await redis.xack('stream:chain-events', 'event-processors', id);
      }
    }
  }
}
```

**为什么用 Stream 而非 Pub/Sub**：
- Pub/Sub 消息不持久化，消费者离线期间的消息永久丢失
- Stream 有消费者组、ACK 机制、消息回溯，天然适合事件溯源
- `MAXLEN` 限制内存占用，`XREADGROUP` 支持多消费者并行不重复

### 限流 — 滑动窗口 Lua 脚本

```typescript
// rate-limiter.ts
const SLIDING_WINDOW_SCRIPT = `
  local key = KEYS[1]
  local window = tonumber(ARGV[1])  -- 窗口大小（秒）
  local limit = tonumber(ARGV[2])   -- 窗口内最大请求数
  local now = redis.call('TIME')[1]  -- 当前秒数

  -- 移除窗口外的旧记录
  redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

  -- 统计窗口内请求数
  local count = redis.call('ZCARD', key)
  if count >= limit then
    return 0  -- 限流
  end

  -- 添加当前请求（score = 时间戳, member = 唯一 ID）
  redis.call('ZADD', key, now, now .. ':' .. math.random())
  redis.call('EXPIRE', key, window + 1)
  return 1  -- 放行
`;

async function isAllowed(userId: string): Promise<boolean> {
  const result = await redis.eval(
    SLIDING_WINDOW_SCRIPT, 1,
    `ratelimit:${userId}`, '60', '100'
  );
  return result === 1;
}
```

**滑动窗口 vs 固定窗口**：固定窗口（如每分钟 100 次）在窗口边界可能被双倍请求击穿（第 59 秒 100 次 + 第 61 秒 100 次 = 2 秒内 200 次），滑动窗口使用 Sorted Set 记录每次请求的真实时间戳，精确限流。

## 核心原理

### Redis 单线程事件循环：为什么单线程能这么快？

Redis 的核心架构是**单线程事件循环 + I/O 多路复用**。这不是"Redis 只能单线程"，而是精心设计的工程取舍。

**第 1 层：单线程事件循环 (ae.c)**

Redis 的主线程运行在一个事件循环中（文件 `ae.c`），核心流程是：

1. `aeProcessEvents()` → 调用 `epoll_wait()` / `kqueue()` 等待 fd 就绪事件
2. 按顺序处理：先处理时间事件（如 `serverCron` 每 100ms 执行一次），再处理文件事件（客户端读写）
3. 每个命令在当前事件处理器中**原子完成**——因为单线程，天然无竞争条件

这意味着 O(N) 的 `KEYS *` 会阻塞整个 Redis 实例 N 毫秒，所有其他客户端在此期间完全无响应。

**第 2 层：Redis 6.0+ 的 I/O 线程**

Redis 6.0 引入了 I/O 线程，但仅用于**网络读写**（解析请求 + 序列化响应），命令执行仍然是单线程。这解决了网络带宽瓶颈（单个 CPU 核心的 `read()`/`write()` 系统调用速度有限），同时保持了命令执行的原子性。

**第 3 层：数据结构驱动的性能**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant epoll as epoll_wait
    participant Cmd as 命令处理
    participant DB as 内存数据结构

    Client->>epoll: TCP 连接 (fd readable)
    epoll->>Cmd: 单线程读取命令
    Cmd->>Cmd: 解析 RESP 协议
    
    alt HSET user:1:profile name "Alice"
        Cmd->>DB: dictFind(db, "user:1:profile")
        Note over DB: O(1) Hash 查找
        DB-->>Cmd: 找到或创建
        Cmd->>DB: hashTypeSet(field, value)
        Note over DB: O(1) 设置 Hash Field
    else ZADD leaderboard 100 user:5
        Cmd->>DB: zskiplistInsert(zsl, score, ele)
        Note over DB: O(log N) 跳表插入<br/>N = 元素数量
    else SINTERSTORE result set1 set2 set3
        Cmd->>DB: 取最小集合遍历
        Note over DB: O(N*M) N 最小集合大小<br/>M 集合数量
    end
    
    Cmd-->>Client: 单线程写回 RESP 响应
```

> 跳表（zskiplist）是 Redis 的最精巧设计之一——多层索引结构实现了 O(log N) 的 ZSET 操作，比平衡树实现更简单，且支持范围查询（`ZRANGEBYSCORE`）。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 缓存穿透/击穿/雪崩怎么解决？ | 穿透：布隆过滤器 + 缓存空值；击穿：互斥锁（SETNX）保证只有一个线程重建缓存；雪崩：TTL + 随机抖动（±10%）、多级缓存、限流降级 |
| Redis 分布式锁可靠吗？ | 单节点不可靠（主从切换可能丢锁）；Redlock（多节点过半成功）更强但仍非 100%；对一致性要求极高的场景用 ZooKeeper 或数据库唯一约束 |
| 大 Key 怎么发现和处理？ | `redis-cli --bigkeys` 扫描；大 JSON 拆分为 Hash 结构（HSET 逐字段存储），大列表拆为多个小 Key 按分片存取 |
| 热 Key 怎么解决？ | 本地缓存（node-cache）+ Redis 二级缓存；Key 拆分：`nft:metadata:1` → `nft:metadata:1:shard0` ... `shardN`；读写分离多副本 |
| Redis Stream vs Kafka？ | Stream 适合轻量场景（已有 Redis 基础设施）；Kafka 适合 TB 级吞吐、多消费者组、跨数据中心复制 |
| 缓存与 DB 双写一致性？ | Cache-Aside 删除缓存（非更新）；延迟双删；订阅 binlog（Canal/Debezium）异步刷新缓存 |

## 参考资料

- [Redis 官方文档](https://redis.io/docs/latest/) — 数据类型、命令参考与运维指南
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) — 消息队列与消费者组
- [Redis 分布式锁](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/) — Redlock 算法与最佳实践
- [Redis 缓存模式](https://redis.io/docs/latest/develop/use/patterns/) — Cache-Aside / Read-Through / Write-Behind
- [Redis 内存优化](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/) — Maxmemory 策略与 Key 驱逐
- [Redis 持久化](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) — RDB 快照与 AOF 日志
