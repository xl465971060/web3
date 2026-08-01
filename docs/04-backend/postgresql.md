# PostgreSQL 数据库设计

## 背景与痛点

PostgreSQL 是 Web3 后端的事实标准数据库——其 JSONB 类型完美适配链上事件的半结构化数据，ACID 事务保证资产记录的强一致性。但工程实践中常遇到以下痛点：

1. **范式 vs 反范式之争**：链上事件字段多变，严格 3NF 导致表数量爆炸；全部塞 JSONB 又丢失查询能力。
2. **索引选择困难**：B-Tree 适合等值和范围查询，GIN 适合 JSONB 和全文检索，BRIN 适合时序区块数据——选错索引类型导致查询慢 10-100 倍。
3. **连接池配置不当**：默认 `max_connections=100`，微服务集群直接撑爆；连接数过多导致上下文切换开销超过查询本身。
4. **大表分页性能崩溃**：`OFFSET 100000 LIMIT 20` 在千万级事件表上需要扫描前 10 万行，响应时间线性增长。
5. **事务与 RPC 的一致性**：写 DB 成功但链上交易失败（或反之），如何保证最终一致性？

## 核心模块（含Demo代码）

### 范式设计 — 事件表 Schema

```sql
-- 范式化设计：提取公共字段到主表，可变参数用 JSONB
CREATE TABLE chain_events (
    id              BIGSERIAL PRIMARY KEY,
    block_number    BIGINT NOT NULL,
    block_timestamp TIMESTAMPTZ NOT NULL,
    tx_hash         CHAR(66) NOT NULL,        -- 固定长度 hex
    contract_address CHAR(42) NOT NULL,       -- checksum 地址
    event_name      VARCHAR(64) NOT NULL,     -- 'Transfer', 'Approval'
    log_index       INTEGER NOT NULL,
    topic1          CHAR(66),                 -- indexed 参数
    topic2          CHAR(66),
    topic3          CHAR(66),
    params          JSONB NOT NULL,           -- 所有非 indexed 参数
    created_at      TIMESTAMPTZ DEFAULT NOW(),

    -- 联合唯一键：幂等处理
    CONSTRAINT uq_event UNIQUE (tx_hash, log_index)
);

-- B-Tree 索引：按时间范围查询事件
CREATE INDEX idx_events_contract_time
    ON chain_events(contract_address, block_timestamp DESC);

-- BRIN 索引：按区块号范围（适合顺序写入的时序数据）
CREATE INDEX idx_events_block_brin
    ON chain_events USING BRIN(block_number)
    WITH (pages_per_range = 32);

-- GIN 索引：JSONB 参数查询
CREATE INDEX idx_events_params
    ON chain_events USING GIN(params jsonb_path_ops);
```

**索引决策矩阵**：

| 查询模式 | 推荐索引 | 原因 |
|----------|----------|------|
| `WHERE contract = X AND block_timestamp > Y` | B-Tree 联合索引 | 等值 + 范围查询最优 |
| `WHERE params @> '{"to": "0x..."}' ` | GIN | JSONB 包含查询 |
| `WHERE block_number BETWEEN X AND Y` | BRIN | 物理相邻，索引极小 |
| `ORDER BY block_timestamp DESC LIMIT 100` | B-Tree on block_timestamp | 避免额外排序 |

### JSONB 查询 — 灵活与性能的平衡

```sql
-- 查询所有 Transfer 事件中 to 为某地址的记录
SELECT block_number, tx_hash, params->>'from' AS from_addr,
       (params->>'value')::NUMERIC / 1e18 AS value_eth
FROM chain_events
WHERE event_name = 'Transfer'
  AND params @> '{"to": "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"}'
  AND block_number BETWEEN 18000000 AND 19000000
ORDER BY block_number DESC
LIMIT 100;

-- JSONB 索引只有在查询条件使用了包含操作符 @> 时才生效
-- params ->> 'to' 的写法不走 GIN 索引，需要用表达式索引
CREATE INDEX idx_events_to_addr
    ON chain_events((params->>'to'))
    WHERE event_name = 'Transfer';  -- 部分索引，仅 Transfer 事件
```

### 连接池 — PgBouncer + 应用层配置

```text
# pgbouncer.ini
[databases]
mydb = host=localhost port=5432 dbname=web3

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
pool_mode = transaction      # 事务级连接复用
max_client_conn = 500        # 客户端最大连接数
default_pool_size = 25       # 每数据库连接数
reserve_pool_size = 5        # 预留连接
reserve_pool_timeout = 3
```

```typescript
// 应用层连接池 (node-postgres)
import { Pool } from 'pg';

const pool = new Pool({
  host: 'localhost',
  port: 6432,               // PgBouncer 端口
  database: 'mydb',
  max: 20,                  // 应用层最大连接，配合 PgBouncer
  idleTimeoutMillis: 30000, // 空闲连接回收时间
  connectionTimeoutMillis: 5000,
  // 重要：使用 PgBouncer 时必须禁用 prepared statements
  statement_timeout: 10000,
});
```

**连接数计算公式**：`connections = ((core_count * 2) + effective_spindle_count)`

### 游标分页 — 替代 OFFSET

```sql
-- ❌ 坏做法：OFFSET 性能随页数线性下降
SELECT * FROM chain_events
ORDER BY block_number DESC
OFFSET 100000 LIMIT 20;  -- 10万行后查询需 ~2s

-- ✅ 游标分页：用上一页最后一条的 block_number 作为锚点
SELECT * FROM chain_events
WHERE (block_number, log_index) < (18100000, 5)
ORDER BY block_number DESC, log_index DESC
LIMIT 20;
-- 查询时间恒定，因为索引直达锚点位置
```

### 事务隔离 — Read Committed vs Repeatable Read

```sql
-- 记账场景：确保查询和写入之间数据未被修改
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- 读取用户余额
SELECT balance FROM accounts WHERE address = '0x...';

-- 检查余额是否足够（应用层逻辑）
-- ...

-- 更新余额（如果余额已被其他事务修改，此行会失败）
UPDATE accounts SET balance = balance - 100
WHERE address = '0x...' AND balance >= 100;

COMMIT;
-- 如果 COMMIT 失败（serialization error），应用层重试整个事务
```

## 核心原理

### PostgreSQL MVCC：多版本并发控制的代价与收益

PostgreSQL 的 MVCC 是最核心的内部机制——它解释了为什么 UPDATE 会产生死元组、为什么需要 VACUUM、为什么 `SELECT` 不需要锁。

**第 1 层：行版本链（Tuple Version Chain）**

PostgreSQL 不原地更新行。每次 UPDATE 会：
1. 在旧版本上标记 `xmax`（删除事务 ID）
2. 插入一个全新版本（新物理位置），设置 `xmin`（创建事务 ID）
3. 旧版本保留直到没有任何事务需要看到它

这导致一个 100GB 的表，在频繁 UPDATE 后可能占用 200GB——其中一半是死元组。

**第 2 层：MVCC 可见性判断**

每条 SQL 执行时获得一个**快照（Snapshot）**，包含：
- `xmin`：最早仍活跃的事务 ID
- `xmax`：下一个未分配的事务 ID
- `xip_list`：当前所有活跃事务 ID 列表

元组的可见性规则：`xmin < snapshot.xmin` 且 `xmax` 不在快照活跃列表中 → 可见。这个判断是 O(1) 的，无需加锁。

**第 3 层：VACUUM 与事务 ID 回卷（Wraparound）**

```mermaid
graph TD
    subgraph 事务ID循环空间
    XID0[0 ──────────────────────────── 4B]
    end
    
    subgraph MVCC可见性
    PAST[过去<br/>对所有事务可见] --> CURRENT[当前<br/>快照区间] --> FUTURE[未来<br/>对所有事务不可见]
    end
    
    subgraph 死元组生命周期
    INSERT[INSERT: 创建元组<br/>xmin=100] --> UPDATE[UPDATE: 旧版 xmax=200<br/>新版 xmin=200]
    UPDATE --> DEAD[死元组: xmax=200]
    DEAD -->|"VACUUM"| FREE[空间回收<br/>可被新 INSERT 复用]
    DEAD -->|"无 VACUUM"| BLOAT[表膨胀<br/>+ 事务ID回卷风险]
    end
    
    style DEAD fill:#f87171,color:#000
    style FREE fill:#4ade80,color:#000
    style BLOAT fill:#ef4444,color:#fff
```

> 事务 ID 是 32 位（~40 亿），如果 `age(datfrozenxid)` 超过 20 亿，PostgreSQL 会拒绝新事务并强制进入单用户模式做 `VACUUM FULL`。这是运维最大的定时炸弹之一。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| JSONB vs 关系表怎么选？ | 查询条件固定的字段（address, event_name）用列；查询模式多变或字段会随着合约升级而增删的用 JSONB；核心思路是"查询中用作过滤条件的字段单独列 + GIN/表达式索引" |
| BRIN 索引什么时候用？ | 物理存储与索引键顺序一致的大表（10GB+），BRIN 索引仅占 B-Tree 的 1/1000，适合区块号/时间戳这种单调递增的列 |
| 连接池耗尽怎么排查？ | `SELECT * FROM pg_stat_activity WHERE state = 'idle in transaction'`：大量 idle in transaction 说明事务未提交/回滚；应用层检查是否有未关闭的长事务 |
| VACUUM 为什么重要？ | PostgreSQL 的 MVCC 通过多版本实现并发，UPDATE/DELETE 产生死元组；不及时 VACUUM 导致表膨胀、索引效率下降、事务 ID 回卷风险 |
| 大表分页最佳实践？ | 游标分页（Keyset Pagination），用 `WHERE id < last_id` 替代 `OFFSET`；前端用无限滚动，API 返回 `next_cursor` 而不是 `total_pages` |
| 如何设计链上数据归档？ | 按区块范围分区表 (`PARTITION BY RANGE(block_number)`)；冷数据（6个月以上）移入对象存储（Parquet 格式），热数据留在 PostgreSQL |

## 参考资料

- [PostgreSQL 官方文档](https://www.postgresql.org/docs/current/) — 完整 SQL 参考与运维指南
- [PostgreSQL 索引类型](https://www.postgresql.org/docs/current/indexes-types.html) — B-Tree / Hash / GIN / BRIN / GiST 索引详解
- [PostgreSQL VACUUM 指南](https://www.postgresql.org/docs/current/routine-vacuuming.html) — MVCC 死元组回收与事务 ID 回卷
- [PostgreSQL 表分区](https://www.postgresql.org/docs/current/ddl-partitioning.html) — RANGE / LIST / HASH 分区
- [PostgreSQL JSON 类型](https://www.postgresql.org/docs/current/datatype-json.html) — JSON vs JSONB，GIN 索引
- [pg_stat_activity 监控](https://www.postgresql.org/docs/current/monitoring-stats.html) — 连接状态、等待事件与查询性能分析
