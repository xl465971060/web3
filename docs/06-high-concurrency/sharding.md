# 分库分表（垂直分库 / 水平分表 / Sharding Key）

## 背景与痛点

区块链数据增长是指数级的——以太坊每天产生约 100 万条事件，一年就是 3.65 亿条。单表到达 5000 万行后，即使有索引，查询延迟也从毫秒级退化到秒级。常见痛点：

1. **分片键选错**：按 `tx_hash` 分片导致查询"某地址的所有交易"时需扫描全部分片（Cross-Shard Query）。
2. **跨分片查询爆炸**：分片后 JOIN 和聚合（COUNT、SUM）需要到每个分片执行后合并，查询延迟随分片数线性增长。
3. **分片路由逻辑散落**：应用层每个 SQL 都包含分片逻辑，代码侵入性强，新人容易忘记导致全表扫描。
4. **扩容再平衡**：从 4 分片扩到 8 分片，数据需重新分布——停机迁移 vs 在线迁移，两者都需要详细方案。
5. **全局唯一 ID 生成**：分片后自增主键冲突，需要 Snowflake 或 UUID v7 保证全局唯一且有序。

## 核心模块（含Demo代码）

### 垂直分库 — 按业务域拆分

```text
单体数据库 → 垂直分库

┌────────────────────┐     ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   web3_monolith    │     │  user_db     │  │  event_db    │  │  analytics_db│
│                    │     │              │  │              │  │              │
│  users             │───→ │  users       │  │              │  │              │
│  transactions      │     │  profiles    │  │              │  │              │
│  events            │     │              │  │  events      │  │              │
│  nft_metadata      │     │  nft_meta    │  │  index_log   │  │  aggregates  │
│  analytics_views   │     │              │  │              │  │  dashboards  │
└────────────────────┘     └──────────────┘  └──────────────┘  └──────────────┘
   单库 500G+               用户 5G           事件 400G          分析 50G
```

**垂直分库的优点**：每库独立扩缩容、独立备份策略（事件库每天全备，分析库每周全备）、故障隔离。

### 水平分表 — 按时间/哈希分片

```sql
-- PostgreSQL 原生分区表（PG 10+）
-- 按区块号范围分区（最常用的 Web3 分片策略）

-- 1. 创建父表
CREATE TABLE chain_events (
    id              BIGINT,
    block_number    BIGINT NOT NULL,
    tx_hash         CHAR(66) NOT NULL,
    contract_address CHAR(42) NOT NULL,
    event_name      VARCHAR(64),
    log_index       INTEGER,
    params          JSONB,
    block_timestamp TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
) PARTITION BY RANGE (block_number);

-- 2. 创建分区（每 100 万区块一个分区）
CREATE TABLE chain_events_p001 PARTITION OF chain_events
    FOR VALUES FROM (0) TO (1000000);
CREATE TABLE chain_events_p002 PARTITION OF chain_events
    FOR VALUES FROM (1000000) TO (2000000);
-- ... 以此类推

-- 3. 在各分区上建索引（分区独立维护）
CREATE INDEX ON chain_events_p001 (contract_address, block_timestamp DESC);
CREATE INDEX ON chain_events_p002 (contract_address, block_timestamp DESC);

-- 4. 自动创建未来分区（定时任务或 pg_partman 扩展）
-- SELECT partman.create_parent('public.chain_events', 'block_number', 'range', '1000000');

-- 5. 查询自动路由到正确的分区
SELECT * FROM chain_events
WHERE block_number BETWEEN 1500000 AND 1600000;
-- PostgreSQL 自动只扫描 p002 分区
```

### 应用层分片 — ShardingSphere-JDBC

```yaml
# sharding-config.yaml
dataSources:
  ds0:
    url: jdbc:postgresql://pg-shard0.internal:5432/web3
    username: app
  ds1:
    url: jdbc:postgresql://pg-shard1.internal:5432/web3
    username: app
  ds2:
    url: jdbc:postgresql://pg-shard2.internal:5432/web3
    username: app
  ds3:
    url: jdbc:postgresql://pg-shard3.internal:5432/web3
    username: app

rules:
  - !SHARDING
    tables:
      chain_events:
        # 分片策略
        actualDataNodes: ds$->{0..3}.chain_events
        databaseStrategy:
          standard:
            shardingColumn: contract_address
            shardingAlgorithmName: db-sharding
        tableStrategy:
          standard:
            shardingColumn: block_number
            shardingAlgorithmName: block-range-sharding

    shardingAlgorithms:
      db-sharding:
        type: HASH_MOD
        props:
          sharding-count: 4
      block-range-sharding:
        type: INTERVAL
        props:
          datetime-pattern: "yyyy-MM-dd HH:mm:ss"
          datetime-lower: "2015-07-30 00:00:00"
          sharding-suffix-pattern: "yyyyMM"
          datetime-interval-amount: 1
          datetime-interval-unit: "MONTHS"
```

### 分片键设计 — 查询模式分析

```text
查询模式 → 分片键选择

场景 1：事件查询
  高频查询：WHERE contract_address = ? AND block_number BETWEEN ? AND ?
  → 分片键：contract_address (Hash 分片到 N 个库)
  → 子分片：block_number (Range 分表)
  → 效果：所有单合约查询只需访问 1 个数据库

场景 2：交易查询
  高频查询：WHERE from_address = ? OR to_address = ?
  → 分片键：address 合适吗？
  → 问题：OR 条件导致跨库查询
  → 方案：数据冗余——同样的交易存两份（from 库 + to 库）

场景 3：余额查询
  高频查询：WHERE address = ? (单点查询)
  → 分片键：address (Hash 分片)
  → 完美匹配：所有余额查询只需 1 次路由
```

### 全局唯一 ID — Snowflake 实现

```go
// snowflake.go
package idgen

import (
    "sync"
    "time"
)

type Snowflake struct {
    mu        sync.Mutex
    epoch     int64 // 起始时间戳 (2020-01-01 00:00:00 UTC = 1577836800000)
    timestamp int64 // 上次生成的时间戳
    workerID  int64 // 工作节点 ID (0-1023)
    sequence  int64 // 序列号 (0-4095)
}

func NewSnowflake(workerID int64) *Snowflake {
    return &Snowflake{
        epoch:    1577836800000,
        workerID: workerID & 0x3FF, // 10 bits
    }
}

// 生成下一个 ID (63 bits)
// 1 bit (保留) | 41 bits (时间戳) | 10 bits (Worker ID) | 12 bits (序列号)
func (s *Snowflake) NextID() int64 {
    s.mu.Lock()
    defer s.mu.Unlock()

    now := time.Now().UnixMilli() - s.epoch

    if now == s.timestamp {
        s.sequence = (s.sequence + 1) & 0xFFF // 相同毫秒内递增
        if s.sequence == 0 {
            // 序列号耗尽，等待下一毫秒
            for now <= s.timestamp {
                now = time.Now().UnixMilli() - s.epoch
            }
        }
    } else {
        s.sequence = 0
    }

    s.timestamp = now

    return (now << 22) | (s.workerID << 12) | s.sequence
}

// 使用：每个分库部署一个 Snowflake 实例，workerID 唯一
// 生成的 ID 趋势递增，对 B-Tree 索引友好
```

### 跨分片查询策略

```java
// CrossShardQuery.java
@Service
public class CrossShardEventQuery {

    // 策略 1：精确路由（只要 sharding key）
    public List<Event> queryByContract(String contractAddress, long fromBlock, long toBlock) {
        // 唯一数据库路由：contractAddress hash → db2
        return eventRepo.findByContract(contractAddress, fromBlock, toBlock);
    }

    // 策略 2：全分片 scatter-gather（缺少 sharding key）
    public List<Event> queryAllEvents(long fromBlock, long toBlock) {
        // 并发查询所有分片
        List<CompletableFuture<List<Event>>> futures = shardIds.stream()
            .map(shardId -> CompletableFuture.supplyAsync(
                () -> eventRepo.findByBlockRange(shardId, fromBlock, toBlock),
                shardQueryExecutor
            ))
            .collect(Collectors.toList());

        // 合并结果（保持排序）
        return futures.stream()
            .map(CompletableFuture::join)
            .flatMap(List::stream)
            .sorted(Comparator.comparing(Event::getBlockNumber)
                .thenComparing(Event::getLogIndex))
            .collect(Collectors.toList());
    }

    // 策略 3：聚合查询（COUNT / SUM）
    public long countEvents(long fromBlock, long toBlock) {
        List<CompletableFuture<Long>> futures = shardIds.stream()
            .map(shardId -> CompletableFuture.supplyAsync(
                () -> eventRepo.countByBlockRange(shardId, fromBlock, toBlock),
                shardQueryExecutor
            ))
            .collect(Collectors.toList());

        return futures.stream()
            .map(CompletableFuture::join)
            .reduce(0L, Long::sum);
    }
}
```

## 核心原理

### 分库分表的根本矛盾：数据分布 vs 查询灵活性

分库分表的本质是用**查询灵活性换取水平扩展能力**。一旦数据分散，JOIN、事务、聚合等 SQL 特性将严重受限。

**第 1 层：分片键选择的数学约束**

好的分片键满足三个条件：
1. **高基数**：分片键值足够分散（如 `user_id`，而非 `country`——三个国家 = 数据严重倾斜）
2. **覆盖热查询**：80% 的查询 WHERE 条件包含分片键——只有不跨分片的查询才是高效的
3. **单调递增尽量避开**：递增的 `id` 作为分片键导致热点——最新数据全写入最后一个分片

**第 2 层：一致性哈希分片 vs 范围分片 vs 取模分片**

```mermaid
graph TD
    subgraph 取模分片 hash=id%4
    M0[Shard 0: id%4=0] 
    M1[Shard 1: id%4=1]
    M2[Shard 2: id%4=2]
    M3[Shard 3: id%4=3]
    end
    
    subgraph 范围分片
    R0[Shard 0: id 1-2500万]
    R1[Shard 1: id 2500-5000万]
    R2[Shard 2: id 5000万+]
    end
    
    subgraph 一致性哈希
    H0[Virtual Node 0-49 → Shard 0]
    H1[Virtual Node 50-99 → Shard 1]
    H2[Virtual Node 100-149 → Shard 2]
    end
    
    M0 ---|"扩容: 改为%8<br/>= 所有数据重分布"| M0A[❌ 全量迁移]
    R0 ---|"扩容: 拆分范围<br/>= 仅迁移部分数据"| R0A[✅ 局部迁移]
    H0 ---|"扩容: 新增虚拟节点<br/>= 仅迁移相邻数据"| H0A[✅ 最小迁移]
    
    style M0A fill:#f87171,color:#000
    style R0A fill:#4ade80,color:#000
    style H0A fill:#4ade80,color:#000
```

**第 3 层：跨分片查询的代价**

```sql
-- 不分片时：一个 SQL 搞定
SELECT * FROM transactions WHERE amount > 100 ORDER BY block_time DESC LIMIT 20;

-- 分片后：需查询所有分片
-- Shard 0: SELECT * FROM transactions WHERE amount > 100 ORDER BY block_time DESC LIMIT 20;
-- Shard 1: SELECT * FROM transactions WHERE amount > 100 ORDER BY block_time DESC LIMIT 20;
-- Shard 2: SELECT * FROM transactions WHERE amount > 100 ORDER BY block_time DESC LIMIT 20;
-- Shard 3: SELECT * FROM transactions WHERE amount > 100 ORDER BY block_time DESC LIMIT 20;
-- 应用层合并排序，取 Top 20
```

> 分片数量从 4 增到 16：查询延迟从 ~5ms 增到 ~40ms（网络往返 + 应用层合并）。这就是为什么"能不分就不分"——先优化索引、读写分离、归档冷数据，最后才考虑分片。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 何时开始分库分表？ | 单表 > 2000 万行 或 单库 > 100GB 或 写入 QPS > 1000；在此之前优先考虑：索引优化、读写分离、归档冷数据 |
| 分片键如何选择？ | 覆盖 80% 查询的 WHERE 条件列；尽量为单值（避免范围）；均匀分布（避免热点）；避免频繁更新的列（迁移代价大） |
| 跨分片 JOIN 怎么解决？ | 应用层 JOIN（代码中两次查询后关联）、数据冗余（宽表）、全局二级索引（TiDB）、禁止跨分片 JOIN（架构约束） |
| 在线扩容怎么做？ | 双写 + 异步迁移：新数据同时写旧分片和新分片，异步迁移历史数据，迁移完成后切换路由；ShardingSphere 的 Scaling 功能支持 |
| 分片后的 ORDER BY 分页？ | 每个分片返回 `LIMIT offset+limit`，应用层合并后取 `[offset, offset+limit]`；深分页性能差，改用游标分页 |
| Snowflake ID vs UUID？ | Snowflake：有序（对 B-Tree 友好）、64 位、包含时间信息；UUID v7：无序（碎片化）、128 位、不暴露时间戳和机器信息 |

## 参考资料

- [Apache ShardingSphere](https://shardingsphere.apache.org/document/current/en/overview/) — 数据库分片中间件，JDBC/Proxy 模式
- [PostgreSQL 表分区](https://www.postgresql.org/docs/current/ddl-partitioning.html) — 原生分区表 RANGE/LIST/HASH
- [TiDB 文档](https://docs.pingcap.com/tidb/stable) — 分布式 SQL 数据库，自动分片
- [Vitess 文档](https://vitess.io/docs/) — MySQL 集群分片方案（YouTube 使用）
- [Twitter Snowflake ID](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake) — 分布式唯一 ID 生成器原始文章
