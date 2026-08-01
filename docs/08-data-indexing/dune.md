# Dune Analytics（SQL 查询 / Spellbook / Dashboard）

## 背景与痛点

Dune 是 Web3 数据分析的事实标准平台——将原始链上数据解析为结构化 SQL 表，让分析师无需运行节点就能查询。但"上手容易精通难"：

1. **表结构黑盒**：Dune 的 `ethereum.transactions`、`ethereum.logs` 等表是 Dune 团队解析链上数据后暴露的，表结构文档不全，字段含义需要试错。
2. **查询超时**：免费账户单次查询 40 秒超时，付费 60 秒——复杂聚合查询（如计算 Uniswap 全年交易量）极易超时。
3. **Spellbook 贡献门槛**：Spellbook 是 Dune 的数据转换层（dbt 项目），提交 PR 需要熟悉 dbt + Jinja + SQL 工程化——传统分析师不习惯。
4. **数据延迟**：基础表（raw）延迟约 30 分钟，Spellbook 表可能延迟 2-4 小时——不适合实时分析。
5. **表版本变更**：Dune 升级表结构（如 `ethereum.transactions` V1 → V2）时不向下兼容，存量查询批量报错。

## 核心模块（含Demo代码）

### 基础查询 — 链上数据探查

```sql
-- 1. 查询最新区块
SELECT number, timestamp, gas_used, gas_limit, tx_count
FROM ethereum.blocks
ORDER BY number DESC
LIMIT 10;

-- 2. 查询某地址的交易历史
SELECT
    block_time,
    hash,
    "from" AS sender,
    "to" AS receiver,
    value / 1e18 AS value_eth,
    gas_price / 1e9 AS gas_price_gwei,
    (gas_used * gas_price) / 1e18 AS gas_fee_eth
FROM ethereum.transactions
WHERE "from" = 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045
   OR "to" = 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045
ORDER BY block_time DESC
LIMIT 100;

-- 3. 查询事件日志（解析后的）
SELECT
    evt_block_time,
    evt_tx_hash,
    contract_address,
    "from",
    "to",
    value / 1e18 AS value
FROM erc20_ethereum.evt_Transfer
WHERE contract_address = 0xdAC17F958D2ee523a2206206994597C13D831ec7  -- USDT
  AND evt_block_time > NOW() - INTERVAL '7' DAY
ORDER BY evt_block_time DESC
LIMIT 100;
```

### 高级分析 — DEX 交易聚合

```sql
-- 计算 Uniswap V3 上 ETH/USDC 池的每日交易量
WITH pool_swaps AS (
    SELECT
        DATE_TRUNC('day', evt_block_time) AS day,
        -- 根据 token0/token1 是否正确来规范金额
        CASE
            WHEN token0 = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 -- WETH
            THEN amount0 / 1e18
            ELSE amount1 / 1e18
        END AS eth_amount,
        CASE
            WHEN token0 = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 -- USDC
            THEN amount0 / 1e6
            ELSE amount1 / 1e6
        END AS usdc_amount
    FROM uniswap_v3_ethereum.Pair_evt_Swap
    WHERE contract_address = 0x88e6A0c2dDD26FEEb64F039a2c41296FcB3f5640  -- ETH/USDC 0.05%
      AND evt_block_time > NOW() - INTERVAL '30' DAY
)
SELECT
    day,
    COUNT(*) AS swap_count,
    SUM(eth_amount) AS total_eth_volume,
    SUM(usdc_amount) AS total_usdc_volume,
    -- 预估价格
    SUM(usdc_amount) / NULLIF(SUM(eth_amount), 0) AS avg_eth_price,
    -- 独立交易者
    COUNT(DISTINCT tx_from) AS unique_traders
FROM pool_swaps
GROUP BY 1
ORDER BY day DESC;
```

### 窗口函数分析 — 链上行为画像

```sql
-- 分析"聪明钱"地址：在底部买入、顶部卖出的地址
WITH address_pnl AS (
    SELECT
        trader,
        SUM(
            CASE WHEN action = 'sell' THEN usd_value ELSE -usd_value END
        ) AS total_pnl,
        COUNT(*) AS trade_count,
        -- 胜率
        SUM(CASE WHEN action = 'sell' AND usd_value > buy_value THEN 1 ELSE 0 END) * 1.0
        / NULLIF(SUM(CASE WHEN action = 'sell' THEN 1 ELSE 0 END), 0) AS win_rate
    FROM dex.trades
    WHERE blockchain = 'ethereum'
      AND block_time > NOW() - INTERVAL '90' DAY
      AND usd_value > 1000  -- 过滤粉尘交易
    GROUP BY 1
),
ranked AS (
    SELECT
        *,
        -- 综合评分：利润 * 胜率
        total_pnl * win_rate AS composite_score,
        ROW_NUMBER() OVER (ORDER BY total_pnl * win_rate DESC) AS rank
    FROM address_pnl
    WHERE trade_count >= 20  -- 至少 20 笔交易
)
SELECT
    trader,
    total_pnl,
    trade_count,
    ROUND(win_rate * 100, 2) AS win_rate_pct,
    composite_score
FROM ranked
WHERE rank <= 50
ORDER BY rank;
```

### Spellbook — 数据转换层

```yaml
# dbt_project.yml — Spellbook 模型定义
models:
  spellbook:
    web3_kb:
      +schema: web3_kb
      +materialized: table
      ethereum:
        +schema: web3_kb_ethereum
```

```sql
-- models/web3_kb/ethereum/usdt_daily_stats.sql
-- Spellbook 每日构建的聚合表
{{ config(
    materialized='incremental',
    unique_key='day',
    partition_by={'field': 'day', 'data_type': 'date'}
) }}

WITH transfers AS (
    SELECT
        DATE_TRUNC('day', evt_block_time) AS day,
        "from" AS sender,
        "to" AS receiver,
        value / 1e6 AS value_usdt  -- USDT 6 decimals
    FROM {{ source('erc20_ethereum', 'evt_Transfer') }}
    WHERE contract_address = 0xdAC17F958D2ee523a2206206994597C13D831ec7
      {% if is_incremental() %}
      AND evt_block_time > (SELECT MAX(day) FROM {{ this }})
      {% endif %}
)

SELECT
    day,
    COUNT(*) AS total_transfers,
    SUM(value_usdt) AS total_volume_usdt,
    COUNT(DISTINCT sender) AS unique_senders,
    COUNT(DISTINCT receiver) AS unique_receivers,
    -- 大额转账（> 100万 USDT）
    COUNT(CASE WHEN value_usdt > 1000000 THEN 1 END) AS whale_transfers,
    SUM(CASE WHEN value_usdt > 1000000 THEN value_usdt ELSE 0 END) AS whale_volume
FROM transfers
GROUP BY 1
```

### Dashboard 构建

```sql
-- Dashboard Query 1：关键指标卡片
SELECT
    COUNT(DISTINCT "from") + COUNT(DISTINCT "to") AS total_addresses,
    COUNT(*) AS total_transactions,
    SUM(value) / 1e18 AS total_volume_eth
FROM ethereum.transactions
WHERE block_time > NOW() - INTERVAL '24' HOUR;

-- Dashboard Query 2：每小时 Gas 价格趋势
SELECT
    DATE_TRUNC('hour', block_time) AS hour,
    AVG(gas_price) / 1e9 AS avg_gas_gwei,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY gas_price) / 1e9 AS median_gas_gwei,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY gas_price) / 1e9 AS p95_gas_gwei
FROM ethereum.transactions
WHERE block_time > NOW() - INTERVAL '7' DAY
GROUP BY 1
ORDER BY 1 DESC;

-- Dashboard Query 3：热门合约交互 Top 10
SELECT
    "to" AS contract_address,
    get_labels("to") AS contract_name,  -- Dune Labels 函数
    COUNT(*) AS interaction_count,
    COUNT(DISTINCT "from") AS unique_users
FROM ethereum.transactions
WHERE block_time > NOW() - INTERVAL '7' DAY
GROUP BY 1
ORDER BY interaction_count DESC
LIMIT 10;
```

## 核心原理

### Dune 的 ELT 数据管道：从原始区块到分析就绪

Dune Analytics 的核心理念是 **ELT (Extract-Load-Transform)** 而非传统的 ETL——先将原始区块链数据加载到数据库，再用 SQL/Spellbook 做转换。

**第 1 层：数据管道架构**

```
区块链节点 → Decoder (解析) → Raw Tables → Spellbook (dbt) → Spell Tables
                                    ↓
                            Dune SQL 引擎 (Trino/ClickHouse)
                                    ↓
                            用户查询 + 仪表盘
```

Raw Tables 分为三层：
- `ethereum.blocks` / `ethereum.transactions` / `ethereum.logs`：最底层，每个区块一行
- `ethereum.traces`：内部调用跟踪（需要 Archive Node）
- 合约解码表：`erc20_ethereum.evt_Transfer`、`uniswap_v3_ethereum.PoolCreated_evt_*` 等

**第 2 层：Spellbook 的 dbt 转换层**

Spellbook 是开源项目，用 **dbt (data build tool)** 将 Raw Tables 转换为分析友好的宽表：

```sql
-- spellbook/models/dex/ethereum/dex_trades.sql
SELECT
    block_time,
    token_a_symbol,
    token_b_symbol,
    token_a_amount_raw / POWER(10, token_a_decimals) AS token_a_amount,
    ...
FROM uniswap_v3_ethereum.Swap_evt_Swap  -- 聚合 20+ DEX
UNION ALL
SELECT ... FROM sushiswap_ethereum.Pair_evt_Swap
```

关键原则：**spell 表聚合了同类协议（所有 DEX/Swap）的数据**，用户不需要知道底层哪个合约触发了事件。

**第 3 层：查询引擎与数据新鲜度**

```mermaid
graph TD
    subgraph 原始区块链
    BLOCK[新区块] --> NODE[全节点]
    end
    
    subgraph Dune 管道
    NODE -->|解码| RAW[Raw Tables<br/>延迟 ~30min]
    RAW -->|dbt 每日运行| SPELL[Spell Tables<br/>延迟 2-8h]
    end
    
    subgraph 查询层
    RAW -->|实时查询| SQL1[用户 SQL 查询<br/>Trino 引擎]
    SPELL -->|预聚合查询| SQL2[用户 SQL 查询<br/>更快]
    SPELL --> DASHBOARD[仪表盘<br/>每 15min 刷新]
    end
    
    SPELL -->|每日更新| SPELL_SCHEDULE[UTC 00:00, UTC 12:00]
    
    style RAW fill:#facc15,color:#000
    style SPELL fill:#4ade80,color:#000
```

> Dune 的查询引擎已从 PostgreSQL 迁移到 **Trino（Presto 的 fork）**，支持跨集群的分布式 SQL 查询。这是它能处理以太坊 PB 级数据的核心——单个查询可能扫描 TB 级压缩数据。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Dune 的表从哪里来？ | Dune 运行全节点 → 解析区块数据 → 存入内部数据库（ClickHouse/PostgreSQL） → 通过 SQL 接口暴露。v2 使用 Trino 做查询引擎 |
| Spellbook 的作用？ | ELT 的 T（Transform）层：将原始数据（raw tables）通过 dbt 转换为分析友好的宽表（spell tables），如 dex.trades 表聚合了所有 DEX 的交易格式 |
| 查询优化技巧？ | 过滤时间范围（分区裁剪）、限制合约地址、使用 Spellbook 表而非 raw 表、避免 SELECT *、使用 CTE 而非子查询、利用 APPROX_DISTINCT |
| Dune 的数据延迟？ | Raw 表：区块确认后 ~30 分钟；Spellbook 表：每日 1-2 次更新（UTC 00:00 和 UTC 12:00），延迟 2-8 小时；适合历史分析不适合实时 |
| Dune vs The Graph？ | The Graph：实时性更好（~5 分钟），自定义 schema，适合 dApp 后端；Dune：SQL 查询更灵活、无需部署、可视化强，适合数据分析和仪表盘 |
| 如何贡献 Spellbook？ | Fork spellbook repo → 编写 dbt 模型（含 schema.yml + SQL） → `dbt compile` + `dbt test` → 提交 PR → Dune 团队 Review → 合并后每日自动运行 |

## 参考资料

- [Dune 文档](https://docs.dune.com/) — 链上数据分析平台完整指南
- [Dune SQL 查询引擎](https://dune.com/docs/query/dune-sql-query-engine) — Trino 查询引擎与性能优化
- [Dune Spellbook (dbt 模型)](https://github.com/duneanalytics/spellbook) — 社区贡献的标准化分析表
- [dbt 文档](https://docs.getdbt.com/docs/introduction) — 数据转换工具，ELT 的 T 层
- [Trino (Presto SQL) 文档](https://trino.io/docs/current/) — Dune v2 查询引擎，分布式 SQL
