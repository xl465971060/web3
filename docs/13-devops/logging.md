# 日志聚合 (ELK/Loki)

## 技术背景

Web3 后端系统日志比传统 Web 应用更复杂：链上事件监听日志、RPC 调用日志、索引器同步日志、交易广播日志。当系统出现问题时（如索引器漏掉事件、交易未被广播、RPC 返回错误数据），开发者需要在多个服务之间关联日志来定位根因。

早期的做法是 SSH 到每台服务器 `tail -f /var/log/app.log`，在多服务架构下完全不可行。**ELK Stack**（Elasticsearch + Logstash + Kibana）和 **Grafana Loki** 解决了日志的收集、聚合、搜索和可视化问题。

Loki 相比 ELK 更轻量、成本更低（不索引内容、只索引元数据），是现代 Web3 项目的首选。

## 解决的痛点

| 痛点 | 日志聚合方案 |
|------|------------|
| 无法跨服务关联日志 | Kibana/Grafana 统一查询 |
| 日志分散在多台机器 | 统一收集到 Loki/ES |
| 无法追溯历史 | 配置日志保留策略 |
| 问题排查耗时 | 全文搜索 + 时间范围过滤 |
| 无结构化日志 | JSON 结构化日志 + 标签索引 |

## 模块与 Demo

### 1. 结构化日志（JSON）

```typescript
// Node.js — 使用 pino 产生结构化日志
import pino from 'pino'

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: {
    target: 'pino/file',
    options: { destination: '/var/log/app.log' },
  },
  formatters: {
    level(label) {
      return { level: label }
    },
  },
  base: {
    service: 'web3-indexer',
    environment: process.env.ENV || 'development',
    hostname: require('os').hostname(),
  },
})

// 业务日志
logger.info({
  msg: 'Block indexed',
  blockNumber: 19234000,
  txCount: 150,
  duration: 1234, // ms
})

logger.warn({
  msg: 'RPC call retried',
  rpcUrl: 'https://...',
  attempt: 3,
  method: 'eth_getLogs',
})

logger.error({
  msg: 'Indexing failed',
  blockNumber: 19235000,
  error: err.message,
  stack: err.stack,
})
```

```go
// Go — 使用 zerolog 结构化日志
package main

import (
    "os"
    "github.com/rs/zerolog"
    "github.com/rs/zerolog/log"
)

func init() {
    zerolog.TimeFieldFormat = zerolog.TimeFormatUnixMs
    log.Logger = zerolog.New(os.Stdout).
        With().
        Str("service", "web3-indexer").
        Str("env", "production").
        Logger()
}

func indexBlock(blockNumber uint64) error {
    logger := log.With().Uint64("block", blockNumber).Logger()

    start := time.Now()
    txs, err := fetchTransactions(blockNumber)
    duration := time.Since(start)

    if err != nil {
        logger.Error().
            Err(err).
            Int64("duration_ms", duration.Milliseconds()).
            Msg("Block indexing failed")
        return err
    }

    logger.Info().
        Int("tx_count", len(txs)).
        Int64("duration_ms", duration.Milliseconds()).
        Msg("Block indexed")
    return nil
}
```

### 2. Loki + Promtail 部署

```yaml
# docker-compose.yml — 日志栈
services:
  # ============ Loki ============
  loki:
    image: grafana/loki:3.0
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - loki-data:/loki
    networks:
      - monitoring

  # ============ Promtail（日志收集器）============
  promtail:
    image: grafana/promtail:3.0
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml
    networks:
      - monitoring

  # ============ Grafana ============
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD}
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring

networks:
  monitoring:

volumes:
  loki-data:
  grafana-data:
```

```yaml
# promtail-config.yml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  # 收集 Docker 容器日志
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container'

  # 收集系统日志
  - job_name: system
    static_configs:
      - targets:
          - localhost
        labels:
          job: varlogs
          __path__: /var/log/*.log

  # 收集我们的应用日志（带自定义标签）
  - job_name: web3-app
    static_configs:
      - targets:
          - localhost
        labels:
          job: web3-indexer
          service: indexer
          __path__: /var/log/app.log
    pipeline_stages:
      - json:
          expressions:
            level: level
            msg: msg
            blockNumber: blockNumber
            service: service
      - labels:
          level:
          service:
```

### 3. LogQL 查询

```text
-- 查询索引器错误日志（最近 1 小时）
{service="indexer"} |= "error" | json | line_format "{{.msg}}"

-- 查询特定区块的处理日志
{service="indexer"} | json | blockNumber=19234000

-- 统计每分钟的错误数量
rate({service="indexer"} |= "error" [5m])

-- 查询慢查询（> 5 秒）
{service="indexer"} | json | duration_ms > 5000

-- 跨服务关联：查询与 indexer 同一时间段 API 的错误
{service=~"indexer|api"} |= "error"
  | json
  | line_format "{{.service}} {{.level}} {{.msg}}"
```

### 4. Grafana Dashboard 中的 Loki

```json
// Loki Panel 配置示例（Grafana Dashboard JSON）
{
  "datasource": {
    "type": "loki",
    "uid": "loki"
  },
  "targets": [
    {
      "expr": "sum(rate({service=\"indexer\"} | json | level=\"error\" [5m]))",
      "legendFormat": "Errors"
    },
    {
      "expr": "sum(rate({service=\"indexer\"} | json | msg=\"Block indexed\" [5m]))",
      "legendFormat": "Blocks Indexed"
    }
  ],
  "title": "Indexer Activity"
}
```

### 5. 生产级配置

```yaml
# loki-config.yaml（生产环境）
auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  lifecycler:
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
  chunk_idle_period: 5m
  chunk_retain_period: 30s
  max_transfer_retries: 0

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h

storage_config:
  tsdb_shipper:
    active_index_directory: /loki/index
    cache_location: /loki/index_cache
  aws:
    s3: s3://${AWS_REGION}/${LOKI_BUCKET}
    s3forcepathstyle: false

limits_config:
  retention_period: 744h         # 31 天
  max_entries_limit_per_query: 5000
  reject_old_samples: true
  reject_old_samples_max_age: 168h
  ingestion_rate_mb: 10
  ingestion_burst_size_mb: 20
```

## 核心原理

### 日志系统架构：从产生到查询

日志系统的核心是一个**写入优化 + 查询分离**的管道：

```mermaid
graph LR
    APP[应用 Pod<br/>stdout/stderr] --> AGENT[采集 Agent<br/>Promtail / Fluentd]
    AGENT --> LOKI[Loki<br/>日志存储 + 索引]
    LOKI --> GRAFANA[Grafana<br/>日志查询 + 可视化]
    
    LOKI --> ALERT[Alertmanager<br/>错误率告警]

    subgraph "Loki 存储"
        IDX["索引: labels<br/>(app=indexer, env=prod)"]
        CHUNK["数据块: 压缩日志<br/>(gzip/snappy)"]
    end

    style APP fill:#60a5fa,color:#000
    style LOKI fill:#fbbf24,color:#000
    style GRAFANA fill:#4ade80,color:#000
```

### Loki vs Elasticsearch：为什么 Web3 推荐 Loki？

**Loki 的设计哲学**：只索引元数据（labels），不索引日志正文。

| 维度 | Elasticsearch | Loki |
|------|--------------|------|
| 索引方式 | 全文倒排索引 | 仅 label 索引 |
| 存储成本 | 高（日志 × 3） | 低（日志 × 1.2） |
| 查询方式 | 全文搜索 | label 过滤 + grep |
| 运维复杂度 | 高（集群管理） | 低（单二进制） |

对 Web3 场景，Loki 适合的原因：
- 链上事件有确定性 txHash/blockNumber，天然适合 label 索引
- RPC 日志量大但查询模式简单（按 txHash 找），不需要全文索引
- 节省的成本可用于 RPC 节点费用

## 面试核心

### Q1: Loki 和 Elasticsearch 的区别？为什么 Web3 项目更推荐 Loki？
| 维度 | Loki | Elasticsearch |
|------|------|---------------|
| 索引策略 | 只索引元数据（标签） | 索引全部内容 |
| 资源消耗 | 低（内存/CPU/存储） | 高 |
| 查询语法 | LogQL（PromQL 风格） | Lucene/DSL |
| 成本 | 低（特别是 S3 存储） | 高（ES 数据节点昂贵） |
| 适用场景 | 日志分析 | 全文搜索 + 日志 + 指标 |

Loki 成本更低、运维更简单、与 Grafana 完美集成，是中小到中型 Web3 项目的首选。

### Q2: 结构化日志为什么重要？
1. **可查询**：`| json | level="error"` 而非正则匹配
2. **可聚合**：`sum(count_over_time({...}[5m]))` 按标签分组
3. **自动生成指标**：`metric` pipeline stage 从日志提取指标
4. **减少噪音**：固定字段结构，避免日志格式不统一

### Q3: 链上事件日志应该记录什么？
```json
{
  "msg": "Event processed",
  "event": "Transfer",
  "contract": "0xUSDC",
  "txHash": "0x...",
  "blockNumber": 19234000,
  "logIndex": 5,
  "from": "0x...",
  "to": "0x...",
  "value": "1000000",  // 最小单位
  "processed_at": 1699200000,
  "duration_ms": 15
}
```

### Q4: 日志保留策略如何设计？
- **热数据**（最近 3 天）：高速 SSD，即时查询
- **温数据**（3-30 天）：标准存储，偶尔查询
- **冷数据**（30-90 天）：S3 对象存储，按需恢复
- **归档**（90 天+）：S3 Glacier，合规需求
- 高价值事件的日志（合约交互）保留更长时间

## 参考资料

- [ELK Stack (Elasticsearch/Logstash/Kibana)](https://www.elastic.co/guide/index.html) — 开源日志分析平台
- [Grafana Loki 文档](https://grafana.com/docs/loki/latest/) — 水平可扩展的日志聚合系统
- [Winston: Node.js 日志库](https://github.com/winstonjs/winston) — Node.js 最流行的日志库
- [Pino: 高性能 Node.js 日志](https://github.com/pinojs/pino) — 极低开销的 Node.js 日志库
- [OpenTelemetry Logging](https://opentelemetry.io/docs/concepts/signals/logs/) — 可观测性标准日志规范
- [Datadog Log Management](https://docs.datadoghq.com/logs/) — 商业日志管理平台
