# 压测与性能分析

## 背景与痛点

Web3 后端常处理高吞吐场景（批量交易提交、链上数据扫描、事件处理），上线前不做压测等于盲开。痛点：不知道系统瓶颈在哪（CPU/内存/DB/链 RPC），上线后被打爆才发现。

## 核心模块

### 1. k6 — JS 编写压测脚本

```javascript
// load-test.js
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "30s", target: 50 },   // 30s 爬升到 50 VU
    { duration: "1m", target: 50 },    // 保持 1min
    { duration: "30s", target: 100 },  // 爬升到 100
    { duration: "1m", target: 100 },   // 保持高峰
    { duration: "30s", target: 0 },    // 下线
  ],
  thresholds: {
    http_req_duration: ["p(95)<500"],  // 95% 请求 <500ms
    http_req_failed: ["rate<0.01"],    // 错误率 <1%
  },
};

export default function () {
  const res = http.get("http://localhost:3000/api/swap?tokenIn=ETH&tokenOut=USDC");
  check(res, { "status 200": (r) => r.status === 200 });
  sleep(1);
}
```

```bash
k6 run load-test.js
k6 run --out json=results.json load-test.js  # 导出结果
```

### 2. wrk — C 语言极致性能

```bash
# 简单压测
wrk -t4 -c200 -d30s http://localhost:8080/api/quote

# -t4: 4线程
# -c200: 200连接
# -d30s: 持续30秒

# Lua 脚本自定义请求
wrk -t4 -c100 -d30s -s post.lua http://localhost:8080/api/swap
```

```lua
-- post.lua
wrk.method = "POST"
wrk.body = '{"tokenIn":"ETH","amount":"100"}'
wrk.headers["Content-Type"] = "application/json"
```

### 3. Go pprof — 火焰图

```go
import (
    "net/http"
    _ "net/http/pprof"
    "runtime"
)

func main() {
    runtime.SetBlockProfileRate(1)
    go func() {
        http.ListenAndServe("localhost:6060", nil)
    }()
    // 启动主服务...
}

// 采集分析
// go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
// (pprof) web    # 生成 SVG 调用图
// (pprof) top10  # CPU 热点 Top10

// 火焰图
// go tool pprof -http=:8080 http://localhost:6060/debug/pprof/heap
```

### 4. 性能瓶颈定位清单

| 瓶颈层 | 工具 | 排查方向 |
|--------|------|---------|
| CPU | pprof / top / flamegraph | 热点函数、序列化开销 |
| 内存 | pprof heap / valgrind | 内存泄漏、GC 频率 |
| 数据库 | EXPLAIN ANALYZE / pg_stat | 慢查询、索引缺失、连接数 |
| RPC | curl 延迟测试 | 节点响应时间、批次大小 |
| 网络 | tcpdump / wireshark | 连接复用、TIME_WAIT |

## 核心原理

### 压测的阶梯加压法：找到系统的真实瓶颈

压测不是"打满 QPS 看能不能扛"，而是**逐步加压，找到第一个瓶颈点**。

**第 1 层：阶梯加压 (Step Load)**

正确的压测方法是阶梯式增加并发，每个阶梯保持 3-5 分钟稳定期：

```
并发: 100 → 500 → 1000 → 2000 → 5000 → 10000
       │      │      │       │       │        │
       └── 稳定 5min，观察 p50/p99/错误率
```

在每个阶梯记录四个关键指标：**吞吐量 (QPS)、响应时间 (p50/p99)、错误率、资源利用率 (CPU/Memory/DB connections)**。当 QPS 不再随并发增加而线性增长，或 p99 突然飙升时——这就是第一个瓶颈。

**第 2 层：瓶颈定位方法论**

```
┌─ CPU 100% ───→ 火焰图定位热点函数 → 算法优化/缓存
│
瓶颈定位 ─┼─ DB 慢查询 ──→ slow query log + EXPLAIN → 索引优化
│
├─ 连接池耗尽 → pool.waiting > 0 → 增大 pool/加 PgBouncer
│
├─ GC 暂停 ───→ GC log 分析 → 堆调优/减少对象分配
│
└─ 网络带宽 ──→ iftop/nload → CDN/压缩/减少 payload
```

**第 3 层：性能拐点与容量规划**

```mermaid
graph TD
    subgraph 压测曲线
    A[并发 100<br/>QPS 500] --> B[并发 500<br/>QPS 2500]
    B --> C[并发 1000<br/>QPS 4800]
    C --> D[并发 2000<br/>QPS 5000]
    D --> E[并发 3000<br/>QPS 4900]
    end
    
    B -->|线性增长| B_OK[✅ 健康区]
    C -->|亚线性增长| C_WARN[⚠️ 接近瓶颈]
    D -->|到达拐点| D_PEAK[🔴 性能拐点]
    E -->|吞吐下降| E_DOWN[❌ 过载区]
    
    style D_PEAK fill:#f87171,color:#000
    style E_DOWN fill:#ef4444,color:#fff
    style B_OK fill:#4ade80,color:#000
```

> 性能拐点就是系统的**安全容量上限**。生产流量不应超过拐点的 70%——留 30% 余量应对突发流量和节点故障。

## 面试痛点与核心逻辑

1. **QPS vs TPS 区别？**
   → QPS：每秒查询数（读）
   → TPS：每秒事务数（写，含数据库事务）

2. **怎么确定系统瓶颈？**
   → 逐步加压，观察资源消耗
   → 先找 CPU 100% 还是 DB 慢查询
   → 用火焰图定位具体函数

3. **压测环境 vs 生产环境？**
   → 缩小比例（生产 10x）推估
   → 关注相对瓶颈而非绝对数字
   → 灰度发布 + 真实流量验证

## 参考资料

- [wrk — HTTP Benchmarking](https://github.com/wg/wrk) — 高性能 HTTP 压测工具
- [Grafana k6 文档](https://k6.io/docs/) — 现代负载测试工具，JavaScript 脚本化
- [Apache Bench (ab) 文档](https://httpd.apache.org/docs/2.4/programs/ab.html) — Apache HTTP 基准测试工具
- [JMeter 用户手册](https://jmeter.apache.org/usermanual/index.html) — 全功能压测平台
- [Brendan Gregg: Linux Performance](https://www.brendangregg.com/linuxperf.html) — Linux 性能分析与火焰图权威参考
