# 数据仓库（ClickHouse / BigQuery 链上分析）

## 背景与痛点

自建索引器将链上数据存入 PostgreSQL 后，业务查询（如"某地址的所有交易"）表现良好，但分析查询（如"所有 DEX 过去一年的总交易量"）直接拖垮数据库。数据仓库解决了 OLAP 场景的查询需求。常见痛点：

1. **ROLAP vs MOLAP 选型**：列式存储（ClickHouse）在写入时不做预聚合，查询时实时扫描——适合灵活查询但大扫描慢；预聚合引擎（Druid/Kylin）查询快但灵活性差。
2. **数据同步的实时性**：从区块链到数据仓库的延迟链：区块确认（12s）→ 索引器解析（1s）→ Kafka（<100ms）→ 数据仓库写入（1-5s）——总延迟 ~15-20s，接近实时但非实时。
3. **Schema 演进**：合约升级后新增事件类型，数据仓库的宽表需要新增列——ClickHouse 的 ALTER TABLE ADD COLUMN 是元数据操作（秒级），但 BigQuery 是列式不可变。
4. **查询成本不可控**：BigQuery 按扫描数据量计费（$5/TB），一个没有 WHERE 过滤的 SELECT * 在 PB 级表上可能烧掉 $5000。
5. **物化视图的维护**：物化视图加速查询但有刷新延迟，与基表的数据一致性需要保证——ClickHouse 的增量物化视图天然解决。

## 核心模块（含Demo代码）

### ClickHouse — 列式 OLAP

```sql
-- 1. 创建分布式表
CREATE TABLE chain_events ON CLUSTER 'web3_cluster' (
    block_number        UInt64,
    block_timestamp     DateTime64(3, 'UTC'),
    tx_hash             FixedString(66),
    contract_address    FixedString(42),
    event_signature     String,
    topic1              FixedString(66),
    topic2              FixedString(66),
    topic3              FixedString(66),
    -- JSON 字段用 Map 或单独列
    -- 高频查询参数提取为列
    param_from          FixedString(42),  -- Transfer.from
    param_to            FixedString(42),  -- Transfer.to
    param_value         UInt256,          -- Transfer.value
    log_index           UInt32,
    insert_time         DateTime DEFAULT now()
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/chain_events', '{replica}')
PARTITION BY toYYYYMM(block_timestamp)  -- 按月分区
ORDER BY (contract_address, block_number, log_index)  -- 排序键 = 主查询模式
TTL block_timestamp + INTERVAL 12 MONTH  -- 12 个月后自动归档
SETTINGS
    index_granularity = 8192,
    storage_policy = 'hot_and_cold';  -- SSD (hot) + HDD (cold)
```

```sql
-- 2. 物化视图：实时聚合（增量更新）
CREATE MATERIALIZED VIEW event_daily_stats
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(day)
ORDER BY (contract_address, event_signature, day)
AS SELECT
    toDate(block_timestamp) AS day,
    contract_address,
    event_signature,
    count() AS event_count,
    count(DISTINCT tx_hash) AS tx_count,
    -- Transfer 事件专用聚合
    sumIf(param_value, event_signature = 'Transfer') AS total_value,
    uniqIf(param_from, event_signature = 'Transfer') AS unique_senders,
    uniqIf(param_to, event_signature = 'Transfer') AS unique_receivers
FROM chain_events
GROUP BY day, contract_address, event_signature;
```

```sql
-- 3. 查询示例：找出过去 1 小时交易量最高的合约
SELECT
    contract_address,
    sum(total_value) / 1e18 AS volume_eth,
    sum(event_count) AS total_events,
    sum(unique_senders) AS total_users
FROM event_daily_stats
WHERE day >= today() - INTERVAL 1 DAY
  AND event_signature = 'Transfer'
GROUP BY contract_address
ORDER BY volume_eth DESC
LIMIT 20;
```

### BigQuery — Google 托管数据仓库

```sql
-- BigQuery 公共数据集：bigquery-public-data.crypto_ethereum

-- 1. 查询每日活跃地址
SELECT
    DATE(block_timestamp) AS date,
    COUNT(DISTINCT from_address) AS active_senders,
    COUNT(DISTINCT to_address) AS active_receivers,
    COUNT(DISTINCT from_address) + COUNT(DISTINCT to_address) AS total_active
FROM `bigquery-public-data.crypto_ethereum.transactions`
WHERE DATE(block_timestamp) >= '2024-01-01'
GROUP BY date
ORDER BY date DESC;

-- 2. 分析 Gas 价格趋势（使用窗口函数）
WITH hourly_gas AS (
    SELECT
        TIMESTAMP_TRUNC(block_timestamp, HOUR) AS hour,
        APPROX_QUANTILES(gas_price, 100)[OFFSET(50)] AS median_gas,
        APPROX_QUANTILES(gas_price, 100)[OFFSET(90)] AS p90_gas,
        AVG(gas_price) AS avg_gas,
        COUNT(*) AS tx_count
    FROM `bigquery-public-data.crypto_ethereum.transactions`
    WHERE DATE(block_timestamp) >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
    GROUP BY hour
)
SELECT *
FROM hourly_gas
ORDER BY hour DESC;

-- 3. 统计 MEV 活动（使用 Flashbots 公开数据）
SELECT
    DATE(block_timestamp) AS date,
    COUNT(*) AS bundles,
    SUM(coinbase_transfer / 1e18) AS total_revenue_eth,
    AVG(coinbase_transfer / 1e18) AS avg_revenue_eth
FROM `flashbots.winning_bids`
WHERE DATE(block_timestamp) >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
GROUP BY date
ORDER BY date DESC;
```

### 数据管道架构

```text
区块链数据 → 数据仓库管道

┌─────────┐     ┌─────────┐     ┌─────────┐     ┌──────────────┐
│  Geth   │────→│  Kafka  │────→│  Flink  │────→│  ClickHouse  │
│  Node   │     │  Queue  │     │  (ETL)  │     │  (OLAP)      │
└─────────┘     └─────────┘     └─────────┘     └──────────────┘
     │               │               │                  │
     │               │               │                  │
     ▼               ▼               ▼                  ▼
  原始区块        解耦缓冲        实时转换         聚合查询
  (WS订阅)     (削峰填谷)       (清洗+归一化)    (仪表盘/API)
```

### Flink 实时 ETL

```java
// FlinkJob.java — 实时区块数据 ETL
public class BlockETLJob {

    public static void main(String[] args) throws Exception {
        StreamExecutionEnvironment env = StreamExecutionEnvironment
            .getExecutionEnvironment();

        // 1. Kafka Source
        KafkaSource<Block> blockSource = KafkaSource.<Block>builder()
            .setBootstrapServers("kafka:9092")
            .setTopics("chain-blocks")
            .setGroupId("flink-etl")
            .setDeserializer(new BlockDeserializer())
            .build();

        DataStream<Block> blockStream = env.fromSource(
            blockSource, WatermarkStrategy.noWatermarks(), "block-source"
        );

        // 2. 解析交易和事件
        DataStream<ChainEvent> eventStream = blockStream
            .flatMap(new BlockToEventsFunction())
            .name("block-to-events");

        // 3. 数据清洗：过滤失败交易、规范化地址
        DataStream<ChainEvent> cleaned = eventStream
            .filter(e -> e.getStatus() == 1)  // 只要成功交易
            .map(new NormalizeAddressFunction())
            .name("clean-and-normalize");

        // 4. 写入 ClickHouse（批量）
        cleaned.addSink(new ClickHouseSink<>(
            "jdbc:clickhouse://clickhouse:8123/web3",
            "chain_events",
            1000,  // 每 1000 条批量提交
            5000   // 或每 5 秒提交
        )).name("clickhouse-sink");

        env.execute("Block ETL Pipeline");
    }
}
```

### 查询优化

```sql
-- ClickHouse 查询优化技巧

-- ❌ 全表扫描（慢）
SELECT count(*) FROM chain_events
WHERE block_timestamp > '2024-01-01';

-- ✅ 利用分区裁剪
SELECT count(*) FROM chain_events
WHERE block_timestamp > '2024-01-01'
  AND block_timestamp < '2024-12-31';  -- 显式上限

-- ❌ 高基数列在前（排序键未命中）
SELECT * FROM chain_events
WHERE param_to = '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045';

-- ✅ 利用排序键 contract_address 缩小范围
SELECT * FROM chain_events
WHERE contract_address = '0xdAC17F958D2ee523a2206206994597C13D831ec7'
  AND param_to = '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045'
  AND block_number > 18000000;

-- ✅ 使用物化视图替代实时聚合
SELECT day, contract_address, event_count
FROM event_daily_stats  -- 预聚合，毫秒级
WHERE day >= '2024-01-01';
```

### 方案对比

| 维度 | ClickHouse | BigQuery | Apache Druid |
|------|-----------|----------|-------------|
| 部署模式 | 自建（K8s/裸机） | 托管（GCP） | 自建 + 托管 |
| 查询延迟 | 毫秒-秒级 | 秒级 | 毫秒级 |
| 写入吞吐 | 极高（百万行/秒） | 高（流式插入） | 极高（实时摄入） |
| 成本 | 硬件 + 运维 | 按扫描量计费 | 硬件 + 运维 |
| 适合场景 | 灵活分析 + 低延迟 | 纯托管 + 无运维 | 实时 OLAP + 低延迟 |
| 物化视图 | 增量更新 | 需手动刷新 | 自动聚合 |
| 成熟度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

## 核心原理

### Lambda vs Kappa 架构：批处理与流处理的哲学分歧

数据仓库的核心架构选择从不是 ClickHouse vs BigQuery，而是 **Lambda 架构 vs Kappa 架构**——两种根本不同的数据处理哲学。

**第 1 层：Lambda 架构 = 批处理层 + 实时层**

```
┌─────────────────────────────────────────┐
│              Lambda 架构                 │
│                                         │
│  原始数据 ──→ 批处理层 (Batch Layer)      │
│  (Kafka)     ├─ Spark/Databricks        │
│              ├─ 每日 T+1 ETL             │
│              └─ 准确性保证                │
│                                         │
│  原始数据 ──→ 实时层 (Speed Layer)        │
│  (Kafka)     ├─ Flink/Spark Streaming   │
│              ├─ 秒级延迟                  │
│              └─ 近似结果 (可能不精确)      │
│                                         │
│  Serving: Batch View ∪ Real-time View   │
└─────────────────────────────────────────┘
```

优势：批处理保证准确性（全量重算），实时层保证及时性。缺点：**两套代码逻辑**必须保持一致——批处理和流处理的聚合逻辑如果不同，数据会对不齐。

**第 2 层：Kappa 架构 = 全流处理**

```
┌─────────────────────────────────────────┐
│               Kappa 架构                 │
│                                         │
│  原始数据 → Kafka (长期保留)              │
│              │                          │
│              ├─→ Flink 流处理 (实时)      │
│              │                          │
│              └─→ 重算时：从 Kafka 起点    │
│                   重新消费全量数据          │
│                                         │
│  逻辑变更：停止旧 Job → 启动新 Job        │
│            从 Kafka 最早 offset 开始       │
└─────────────────────────────────────────┘
```

优势：**一套代码**处理所有——维护成本低。缺点：Kafka 需保留 TB 级历史数据；全量重算耗时（需优化并行度）。

**第 3 层：链上数据仓库的 Lambda 实践**

```mermaid
graph TD
    subgraph 数据源
    NODE[以太坊全节点] --> RAW[Raw Events Kafka Topic<br/>保留 30 天]
    end
    
    subgraph Batch Layer - 每天 T+1
    RAW --> BATCH[Spark Batch Job<br/>每天凌晨 2:00]
    BATCH --> CLICKHOUSE[ClickHouse<br/>准确聚合表]
    BATCH --> PARQUET[S3 / Parquet 归档<br/>永久存储]
    end
    
    subgraph Speed Layer - 实时
    RAW --> FLINK[Flink Streaming Job<br/>持续运行]
    FLINK --> REDIS[Redis<br/>实时计数器]
    FLINK --> CLICKHOUSE_SPEED[ClickHouse<br/>实时表 (TTL=7d)]
    end
    
    subgraph Serving Layer
    CLICKHOUSE --> DASH[Dashboard]
    REDIS --> ALERTS[实时告警]
    end
    
    style RAW fill:#facc15,color:#000
    style CLICKHOUSE fill:#60a5fa,color:#fff
    style REDIS fill:#f87171,color:#000
```

> 实践建议：小规模（< 1TB）直接用 ClickHouse 单机 + 物化视图；中规模（1-50TB）加 Flink 实时层；大规模（> 50TB）引入分层存储 + 冷热分离。Lambda 架构虽维护复杂，但在链上数据场景中因历史重算需求（如协议升级导致事件变化）而不可替代。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| OLTP vs OLAP 的核心区别？ | OLTP（PostgreSQL）：行式存储、事务、点查询、高并发小查询；OLAP（ClickHouse）：列式存储、聚合、扫描查询、低并发大查询 |
| ClickHouse 为什么快？ | 列式存储（扫描时只读需要的列）+ 向量化执行（SIMD）+ 数据压缩（10x 压缩比）+ 排序键索引（稀疏索引）+ 增量物化视图 |
| BigQuery 的成本控制？ | 设置查询配额（max_bytes_billed）、使用分区表 + 聚簇键减少扫描量、使用 BI Engine 缓存、监控 billing export |
| 数据仓库的数据新鲜度？ | Lambda 架构：批处理层（T+1，保证准确性）+ 实时层（秒级，保证及时性）；Kappa 架构：全用流处理，数据回溯靠 Kafka 保留 |
| 物化视图 vs 实时查询？ | 物化视图适合固定维度的聚合（日活地址数、合约交易量），牺牲灵活性换性能；实时查询适合探索性分析，牺牲性能换灵活性 |
| 链上数据仓库的架构选择？ | 小规模（< 1TB）：ClickHouse 单机足够；中规模（1-50TB）：ClickHouse 集群；大规模（> 50TB）：ClickHouse 集群 + 分层存储 + 冷热分离 |

## 参考资料

- [ClickHouse 文档](https://clickhouse.com/docs) — 列式 OLAP 数据库，向量化执行引擎
- [Google BigQuery 文档](https://cloud.google.com/bigquery/docs) — 无服务器数据仓库，PB 级查询
- [Apache Flink 文档](https://nightlies.apache.org/flink/flink-docs-stable/) — 实时流处理引擎
- [Kafka Streams 文档](https://kafka.apache.org/documentation/streams/) — 流处理库（Kappa 架构基础）
- [Lambda 架构论文](https://www.databricks.com/glossary/lambda-architecture) — 批处理 + 流处理双层架构
- [dbt 数据转换](https://docs.getdbt.com/docs/introduction) — 数据仓库 ELT 的 Transform 层
