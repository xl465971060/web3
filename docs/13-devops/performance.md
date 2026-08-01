# 性能监控 (Grafana + Prometheus)

## 技术背景

Web3 应用的性能不仅取决于传统的 CPU/内存/网络指标，还非常依赖**区块链交互的性能**：RPC 延迟、区块同步速度、事件处理吞吐量、数据库查询效率。这些指标互相影响——RPC 慢会导致索引器积压，索引器积压会导致用户查询 API 超时。

**Grafana + Prometheus** 是业界标准的监控可视化组合：Prometheus 负责采集和存储时序指标，Grafana 负责可视化。结合自定义的 Web3 指标（链上数据、合约状态），可以建立完整的性能可观测性。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 不知道系统瓶颈在哪 | 全链路延迟追踪 |
| 容量规划靠猜 | 历史趋势数据驱动 |
| 用户投诉才知道慢了 | 主动监控 + 阈值告警 |
| 部署后性能退化 | 部署前后指标对比 |

## 模块与 Demo

### 1. Prometheus 指标定义

```go
// Go — Prometheus 指标
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    // RPC 调用延迟
    RPCLatency = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "web3_rpc_duration_seconds",
            Help:    "RPC call duration by method",
            Buckets: []float64{0.01, 0.05, 0.1, 0.5, 1, 2, 5, 10},
        },
        []string{"method", "provider"},
    )

    // 区块索引吞吐量
    BlocksIndexedPerMinute = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "web3_blocks_indexed_per_minute",
            Help: "Blocks indexed per minute",
        },
        []string{"chain"},
    )

    // 索引器落后量
    IndexerLag = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "web3_indexer_lag_blocks",
            Help: "Indexer lag behind chain head in blocks",
        },
        []string{"chain"},
    )

    // 事件处理队列大小
    EventQueueSize = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "web3_event_queue_size",
            Help: "Number of events waiting to be processed",
        },
        []string{"queue"},
    )

    // 数据库查询延迟
    DBQueryDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "web3_db_query_duration_seconds",
            Help:    "Database query duration",
            Buckets: prometheus.DefBuckets,
        },
        []string{"query_type", "table"},
    )
)
```

```typescript
// Node.js/TypeScript — prom-client
import { Registry, Counter, Gauge, Histogram } from 'prom-client'

export const registry = new Registry()

// RPC 调用计数器
export const rpcCallsTotal = new Counter({
  name: 'web3_rpc_calls_total',
  help: 'Total RPC calls',
  labelNames: ['method', 'provider', 'status'],
  registers: [registry],
})

// 当前区块高度
export const currentBlock = new Gauge({
  name: 'web3_current_block_number',
  help: 'Current indexed block number',
  labelNames: ['chain'],
  registers: [registry],
})

// 链上 TVL（从合约读取）
export const tvl = new Gauge({
  name: 'web3_tvl_wei',
  help: 'Total Value Locked (in wei)',
  labelNames: ['contract', 'asset'],
  registers: [registry],
})

// API 请求延迟
export const httpRequestDuration = new Histogram({
  name: 'web3_http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5, 10],
  registers: [registry],
})
```

### 2. 中间件集成

```typescript
// middleware/metrics.ts — Express HTTP 指标中间件
import { Request, Response, NextFunction } from 'express'
import { httpRequestDuration } from '../metrics'

export function metricsMiddleware(req: Request, res: Response, next: NextFunction) {
  const start = Date.now()

  // 记录响应完成后的指标
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000
    httpRequestDuration
      .labels(req.method, req.route?.path || 'unknown', String(res.statusCode))
      .observe(duration)
  })

  next()
}
```

```typescript
// middleware/rpc-metrics.ts — RPC 调用包装
import { rpcCallsTotal } from '../metrics'

export async function withRPCMetrics<T>(
  provider: string,
  method: string,
  fn: () => Promise<T>
): Promise<T> {
  const start = Date.now()

  try {
    const result = await fn()
    rpcCallsTotal.labels(method, provider, 'success').inc()
    return result
  } catch (error) {
    rpcCallsTotal.labels(method, provider, 'error').inc()
    throw error
  }
}

// 使用
const balance = await withRPCMetrics('infura', 'eth_getBalance', () =>
  client.getBalance({ address: '0x...' })
)
```

### 3. Prometheus 配置

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    environment: 'production'
    region: 'us-east-1'

# Alertmanager
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']

# 规则文件
rule_files:
  - 'rules/*.yml'

# 抓取目标
scrape_configs:
  # Web3 API 服务
  - job_name: 'web3-api'
    static_configs:
      - targets: ['api-1:3000', 'api-2:3000']
    metrics_path: '/metrics'

  # 索引器
  - job_name: 'web3-indexer'
    static_configs:
      - targets: ['indexer-1:3001', 'indexer-2:3001']
    metrics_path: '/metrics'

  # 数据库
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  # Redis
  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

  # Node Exporter (系统指标)
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
```

```yaml
# rules/alerts.yml
groups:
  - name: web3
    interval: 30s
    rules:
      # 索引器落后
      - alert: IndexerLagging
        expr: web3_indexer_lag_blocks > 50
        for: 5m
        labels:
          severity: high
          category: data
        annotations:
          summary: "Indexer is {{ $value }} blocks behind"
          runbook: "https://wiki.mydapp.io/runbooks/indexer-lag"

      # RPC 延迟过高
      - alert: RPCHighLatency
        expr: histogram_quantile(0.95, rate(web3_rpc_duration_seconds_bucket[5m])) > 2
        for: 10m
        labels:
          severity: medium
        annotations:
          summary: "P95 RPC latency > 2s for {{ $labels.method }}"

      # 事件处理积压
      - alert: EventQueueBacklog
        expr: web3_event_queue_size > 10000
        for: 15m
        labels:
          severity: high
        annotations:
          summary: "Event queue has {{ $value }} pending events"

      # 服务不可用
      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} is down"

      # API 错误率
      - alert: HighErrorRate
        expr: rate(web3_http_request_duration_seconds_count{status=~"5.."}[5m]) / rate(web3_http_request_duration_seconds_count[5m]) > 0.05
        for: 5m
        labels:
          severity: high
        annotations:
          summary: "API 5xx error rate > 5%"
```

### 4. Grafana Dashboard JSON

```json
{
  "dashboard": {
    "title": "Web3 Indexer Performance",
    "panels": [
      {
        "title": "Blocks Indexed / min",
        "targets": [
          {
            "expr": "rate(web3_blocks_indexed_per_minute[5m])",
            "legendFormat": "{{chain}}"
          }
        ]
      },
      {
        "title": "P95 RPC Latency",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(web3_rpc_duration_seconds_bucket[5m]))",
            "legendFormat": "{{method}} ({{provider}})"
          }
        ]
      },
      {
        "title": "Indexer Lag",
        "targets": [
          {
            "expr": "web3_indexer_lag_blocks",
            "legendFormat": "{{chain}}"
          }
        ]
      },
      {
        "title": "Event Queue Size",
        "targets": [
          {
            "expr": "web3_event_queue_size",
            "legendFormat": "{{queue}}"
          }
        ]
      },
      {
        "title": "DB Query P50/P95",
        "targets": [
          {
            "expr": "histogram_quantile(0.50, rate(web3_db_query_duration_seconds_bucket[5m]))",
            "legendFormat": "P50 {{query_type}}"
          },
          {
            "expr": "histogram_quantile(0.95, rate(web3_db_query_duration_seconds_bucket[5m]))",
            "legendFormat": "P95 {{query_type}}"
          }
        ]
      },
      {
        "title": "API Request Rate",
        "targets": [
          {
            "expr": "rate(web3_http_request_duration_seconds_count[5m])",
            "legendFormat": "{{route}} ({{status}})"
          }
        ]
      }
    ]
  }
}
```

### 5. 性能优化工作流

```typescript
// profiling/tracer.ts — 自定义性能追踪
class PerformanceTracer {
  private spans: Map<string, { start: number; tags: Record<string, string> }>

  constructor() {
    this.spans = new Map()
  }

  startSpan(name: string, tags: Record<string, string> = {}) {
    this.spans.set(name, {
      start: performance.now(),
      tags,
    })
  }

  endSpan(name: string) {
    const span = this.spans.get(name)
    if (!span) return

    const duration = (performance.now() - span.start) / 1000

    // 记录到 Prometheus histogram
    // 和一个全局的 traces collector
    console.log(`[TRACE] ${name}: ${duration.toFixed(3)}s`, span.tags)

    this.spans.delete(name)
    return duration
  }
}

// 使用
const tracer = new PerformanceTracer()

async function indexBlock(blockNumber: bigint) {
  tracer.startSpan('fetch-block', { block: blockNumber.toString() })
  const block = await fetchBlock(blockNumber)
  tracer.endSpan('fetch-block')

  tracer.startSpan('process-transactions', { count: block.transactions.length.toString() })
  await processTransactions(block.transactions)
  tracer.endSpan('process-transactions')

  tracer.startSpan('save-to-db')
  await saveToDatabase(block)
  tracer.endSpan('save-to-db')
}
```

## 核心原理

### Prometheus 的指标模型

Prometheus 采用 **pull 模型 + 时间序列数据库（TSDB）**，四种核心指标类型：

| 类型 | 用途 | 示例 |
|------|------|------|
| Counter | 只增不减的计数 | `tx_processed_total` |
| Gauge | 可增可减的瞬时值 | `current_gas_price` |
| Histogram | 分布统计（分桶） | `rpc_response_time_seconds` |
| Summary | 分位数（客户端计算） | `tx_confirmation_time_quantile` |

```mermaid
graph TD
    subgraph "指标采集"
        APP[索引器 :9090/metrics] --> PROM[Prometheus<br/>每 15s pull]
        NODE[RPC 节点 :9090/metrics] --> PROM
        DB[Postgres Exporter] --> PROM
    end
    
    subgraph "存储与计算"
        PROM --> TSDB[TSDB 时间序列存储]
        TSDB --> PROMQL[PromQL 查询引擎]
    end
    
    subgraph "可视化与告警"
        PROMQL --> GRAFANA[Grafana Dashboard]
        PROMQL --> ALERTMGR[Alertmanager]
    end

    style APP fill:#60a5fa,color:#000
    style PROM fill:#fbbf24,color:#000
    style GRAFANA fill:#4ade80,color:#000
```

### Pull vs Push 模型

Prometheus 选择 pull 而非 push 的原因：
1. **健康检查天然内置**：pull 失败意味着 target down，无需额外心跳
2. **统一控制**：抓取间隔、超时、重试由 Prometheus 统一管理
3. **避免背压**：不存在 push 模型下被监控端向监控系统发送过多数据的风险

但这对 Web3 有特殊影响：如果抓取间隔过短（< 15s），高频 RPC 调用会消耗大量配额。

## 面试核心

### Q1: Prometheus 的四种指标类型及其用途？
| 类型 | 用途 | 示例 |
|------|------|------|
| **Counter** | 只增不减的计数 | `web3_rpc_calls_total` |
| **Gauge** | 可增可减的值 | `web3_indexer_lag_blocks`, `web3_tvl_wei` |
| **Histogram** | 观测值的分布 | `web3_rpc_duration_seconds` |
| **Summary** | 客户端分位数 | (一般用 Histogram 替代) |

### Q2: 如何监控链上合约状态（如 TVL）？
定期的 Prometheus scrape 触发合约读取：
```typescript
// 在 /metrics endpoint 中动态读取合约
app.get('/metrics', async (req, res) => {
  // 读取 TVL（注意：这会增加延迟，考虑缓存）
  const value = await client.readContract({...})
  tvl.labels('Vault', 'ETH').set(Number(value))

  res.set('Content-Type', registry.contentType)
  res.end(await registry.metrics())
})
```

**注意**：不要在每个 scrape 中直接 RPC 调用（会增加 scrape 时间并消耗 RPC 配额）。使用后台 goroutine/interval 定期更新 Gauge。

### Q3: Grafana Dashboard 设计的最佳实践？
1. **从全局到细节**：第一行放关键 KPI（TPS、TVL、Lag），下面是细分
2. **使用合适的颜色**：
   - Green: 正常
   - Yellow: 需要注意（如 P95 latency > 2s）
   - Red: 异常（如 Service Down）
3. **标注部署时间**：Grafana Annotations 在 deploy 时间打点
4. **使用变量**：`$chain`, `$provider` 等变量让 dashboard 可复用
5. **设置阈值**：在 graph 上可视化告警阈值线

### Q4: Prometheus 的 pull 模型对 Web3 有什么影响？
Prometheus 主动 pull 指标（而非应用 push），这意味着：
- 应用必须暴露 `/metrics` endpoint
- 索引器的 scrape 间隔如果过快（< 15s），RPC 调用会过多
- 建议：将高频更新的链上指标（如当前区块号）缓存在内存中，后台 goroutine 每 5 秒更新一次，`/metrics` 返回缓存值

## 参考资料

- [Grafana k6 文档](https://k6.io/docs/) — 开源负载测试工具
- [Artillery.io 文档](https://www.artillery.io/docs) — Node.js 负载测试和性能基准
- [Apache JMeter](https://jmeter.apache.org/usermanual/index.html) — Java 性能测试工具
- [wrk2: HTTP 基准测试](https://github.com/giltene/wrk2) — 恒定吞吐量的 HTTP 基准测试工具
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci) — Web 性能持续监控
- [Sentry Performance](https://docs.sentry.io/product/performance/) — 应用性能监控和追踪
