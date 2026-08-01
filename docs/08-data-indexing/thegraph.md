# The Graph（Subgraph 开发 / Hosted → Decentralized）

## 背景与痛点

直接从 RPC 查询链上数据是一场噩梦：`eth_getLogs` 一次最多查询 2000 个区块，查一个 DeFi 协议一年的交易事件需要 200+ 次 RPC 调用、几分钟处理时间。The Graph 通过预定义数据模型 + 自动索引解决了这个问题。常见痛点：

1. **Subgraph 同步失败**：合约升级后 ABI 变更→ mapping 中调用的函数签名失效→同步停滞，错误信息晦涩难懂。
2. **索引延迟**：Hosted Service 上的同步延迟 5-30 分钟是常态，高频交易 dApp 无法容忍。
3. **Entity 查询效率低**：GraphQL 中嵌套关联查询在 AssemblyScript mapping 中表现为多次 store 操作，未优化导致索引吞吐下降。
4. **IPFS 部署不稳定**：`graph deploy` 依赖 IPFS 上传 subgraph 文件，IPFS 网关宕机导致部署失败。
5. **Hosted → Decentralized Network 迁移**：需要重新部署、质押 GRT、索引奖励机制变化——迁移成本不低。

## 核心模块（含Demo代码）

### subgraph.yaml — 数据源定义

```yaml
# subgraph.yaml
specVersion: 0.0.5
description: USDT Transfer Event Indexer
repository: https://github.com/web3-kb/usdt-subgraph

schema:
  file: ./schema.graphql

dataSources:
  - kind: ethereum/contract
    name: USDT
    network: mainnet
    source:
      address: "0xdAC17F958D2ee523a2206206994597C13D831ec7"
      abi: USDT
      startBlock: 4634748  # 合约部署区块

    mapping:
      kind: ethereum/events
      apiVersion: 0.0.7
      language: wasm/assemblyscript
      entities:
        - Transfer
        - Account
        - DailyVolume
      abis:
        - name: USDT
          file: ./abis/USDT.json
      eventHandlers:
        - event: Transfer(indexed address,indexed address,uint256)
          handler: handleTransfer
      file: ./src/usdt-mapping.ts
```

### schema.graphql — 数据模型

```graphql
# schema.graphql
type Transfer @entity {
  id: ID!                       # txHash-logIndex
  from: Account!
  to: Account!
  value: BigInt!
  blockNumber: BigInt!
  blockTimestamp: BigInt!
  transactionHash: Bytes!
}

type Account @entity {
  id: ID!                       # address
  address: Bytes!
  totalSent: BigInt!
  totalReceived: BigInt!
  balance: BigInt!
  transfersFrom: [Transfer!]! @derivedFrom(field: "from")
  transfersTo: [Transfer!]!   @derivedFrom(field: "to")
  lastActiveBlock: BigInt!
}

# 聚合实体：按日统计交易量
type DailyVolume @entity {
  id: ID!                       # YYYY-MM-DD
  date: String!
  totalTransfers: BigInt!
  totalValue: BigInt!
  uniqueSenders: Int!
  uniqueReceivers: Int!
}
```

**关键设计原则**：
- `@entity` 声明为可存储实体
- `@derivedFrom` 定义反向关联（Graph Node 自动管理）
- 聚合实体（DailyVolume）按业务维度预聚合，避免查询时实时计算

### mapping.ts — 事件处理器

```typescript
// src/usdt-mapping.ts
import { BigInt, Bytes, store, log } from '@graphprotocol/graph-ts';
import {
  Transfer as TransferEvent,
} from '../generated/USDT/USDT';
import {
  Transfer,
  Account,
  DailyVolume,
} from '../generated/schema';

export function handleTransfer(event: TransferEvent): void {
  // ========== 1. 创建 Transfer 实体 ==========
  let transferId = event.transaction.hash.toHexString()
    .concat('-')
    .concat(event.logIndex.toString());

  let transfer = new Transfer(transferId);
  transfer.from = event.params.from.toHexString();
  transfer.to = event.params.to.toHexString();
  transfer.value = event.params.value;
  transfer.blockNumber = event.block.number;
  transfer.blockTimestamp = event.block.timestamp;
  transfer.transactionHash = event.transaction.hash;

  // ========== 2. 更新发送方账户 ==========
  let fromAccount = Account.load(event.params.from.toHexString());
  if (fromAccount == null) {
    fromAccount = new Account(event.params.from.toHexString());
    fromAccount.address = event.params.from;
    fromAccount.totalSent = BigInt.zero();
    fromAccount.totalReceived = BigInt.zero();
    fromAccount.balance = BigInt.zero();
  }
  fromAccount.totalSent = fromAccount.totalSent.plus(event.params.value);
  fromAccount.balance = fromAccount.balance.minus(event.params.value);
  fromAccount.lastActiveBlock = event.block.number;

  // ========== 3. 更新接收方账户 ==========
  let toAccount = Account.load(event.params.to.toHexString());
  if (toAccount == null) {
    toAccount = new Account(event.params.to.toHexString());
    toAccount.address = event.params.to;
    toAccount.totalSent = BigInt.zero();
    toAccount.totalReceived = BigInt.zero();
    toAccount.balance = BigInt.zero();
  }
  toAccount.totalReceived = toAccount.totalReceived.plus(event.params.value);
  toAccount.balance = toAccount.balance.plus(event.params.value);
  toAccount.lastActiveBlock = event.block.number;

  // ========== 4. 更新每日聚合 ==========
  let date = new Date(
    event.block.timestamp.toI64() * 1000
  ).toISOString().slice(0, 10); // YYYY-MM-DD

  let daily = DailyVolume.load(date);
  if (daily == null) {
    daily = new DailyVolume(date);
    daily.date = date;
    daily.totalTransfers = BigInt.zero();
    daily.totalValue = BigInt.zero();
    daily.uniqueSenders = 0;
    daily.uniqueReceivers = 0;
  }
  daily.totalTransfers = daily.totalTransfers.plus(BigInt.fromI32(1));
  daily.totalValue = daily.totalValue.plus(event.params.value);

  // ========== 5. 批量保存 (减少 store 操作) ==========
  transfer.save();
  fromAccount.save();
  toAccount.save();
  daily.save();

  log.info('Transfer processed: {} → {} : {}', [
    event.params.from.toHexString(),
    event.params.to.toHexString(),
    event.params.value.toString(),
  ]);
}
```

**性能要点**：
- `null` 数据时初始化默认值
- 批量 `save()` 减少数据库往返
- 聚合实体避免查询时 JOIN 计算

### 部署与查询

```bash
# 1. 安装 Graph CLI
npm install -g @graphprotocol/graph-cli

# 2. 代码生成
graph codegen

# 3. 构建（编译 AssemblyScript → WASM）
graph build

# 4. 部署到 Subgraph Studio (Decentralized Network)
graph deploy --studio usdt-transfers

# 或部署到 Hosted Service (旧版)
graph deploy --product hosted-service web3-kb/usdt-transfers

# 5. 查询
curl -X POST https://api.studio.thegraph.com/query/12345/usdt-transfers/v0.0.1 \
  -H "Content-Type: application/json" \
  -d '{
    "query": "{
      transfers(first: 5, orderBy: blockNumber, orderDirection: desc) {
        from { address }
        to { address }
        value
        blockNumber
        transactionHash
      }
      dailyVolumes(
        first: 7,
        orderBy: date,
        orderDirection: desc
      ) {
        date
        totalTransfers
        totalValue
      }
    }"
  }'
```

### 高级特性

```yaml
# subgraph.yaml — 高级配置
# 1. 合约模板（动态数据源）
templates:
  - kind: ethereum/contract
    name: ERC20
    network: mainnet
    source:
      abi: ERC20
    mapping:
      kind: ethereum/events
      apiVersion: 0.0.7
      language: wasm/assemblyscript
      eventHandlers:
        - event: Transfer(indexed address,indexed address,uint256)
          handler: handleTransfer
      file: ./src/erc20-mapping.ts

# 2. IPFS 数据源（链下数据）
  - kind: file/ipfs
    name: TokenMetadata
    mapping:
      apiVersion: 0.0.7
      language: wasm/assemblyscript
      handler: handleMetadata
      file: ./src/metadata.ts
```

```typescript
// 合约模板使用（动态创建数据源）
import { ERC20 } from '../generated/templates';
import { Factory } from '../generated/Factory/Factory';

export function handleNewToken(event: TokenCreated): void {
  // 动态为每个新代币创建数据源
  ERC20.create(event.params.tokenAddress);
}

// IPFS 数据处理
export function handleMetadata(content: Bytes): void {
  let json = json.try_fromBytes(content);
  if (json.isOk) {
    let obj = json.value.toObject();
    let name = obj.get('name')!.toString();
    // ...
  }
}
```

## 核心原理

### The Graph 的确定性索引：Firehose + Subgraph 架构

The Graph 的索引原理是**确定性重放（Deterministic Replay）**——相同的输入（区块链事件）经过相同的 mapping 逻辑，始终产生相同的输出（GraphQL 实体）。

**第 1 层：Graph Node 的数据管道**

```
区块链 → Firehose / eth_getLogs → Graph Node → Subgraph Mapping (WASM) → PostgreSQL → GraphQL
```

Graph Node 监听每个区块，提取合约事件，加载到 **WASM 运行时**中执行 AssemblyScript mapping。WASM 保证了跨平台的确定性执行——所有 Indexer 对同一区块的执行结果完全一致。

**第 2 层：@derivedFrom 的反向指针魔法**

`@derivedFrom` 不是真实存储的字段，而是 Graph Node 在查询时自动生成的 JOIN。当你在 `Account` 上定义 `transfersFrom: [Transfer!]! @derivedFrom(field: "from")` 时，Graph Node 自动生成反向查询：

```graphql
query {
  account(id: "0x...") {
    transfersFrom { id amount }  # 自动 JOIN Transfer 表
  }
}
```

代价：大量关联实体时，这个隐式 JOIN 可能扫描数万行。生产环境常在 `Account` 上维护 `transferCount` 计数来替代。

**第 3 层：Subgraph 索引声明周期**

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant Studio as Subgraph Studio
    participant Network as Graph Network
    participant Indexer as Indexer
    participant GraphNode as Graph Node

    Dev->>Studio: graph deploy subgraph.yaml
    Note over Studio: 上传 WASM mapping + schema
    Studio-->>Dev: Deployment ID (Qm...)

    Dev->>Network: publish + 质押 GRT
    Network->>Network: Curator 用 GRT 信号<br/>发现 subgraph
    
    Indexer->>Network: 发现高信号 subgraph
    Indexer->>GraphNode: 分配资源开始索引
    GraphNode->>GraphNode: 从创世区块开始重放
    
    loop 每个新区块
        GraphNode->>GraphNode: eth_getLogs
        GraphNode->>GraphNode: WASM 执行 mapping
        GraphNode->>GraphNode: upsert 实体到 PG
    end
    
    Indexer-->>Network: 提交索引证明 (POI)
    Network->>Indexer: 分配 GRT 奖励
```

> POI (Proof of Indexing) 是零知识证明的简化版——Indexer 对索引结果生成哈希承诺，Fishermen 抽查验证。如果 Indexer 作恶（修改 mapping 逻辑），POI 不匹配，质押的 GRT 被罚没。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| The Graph 的索引原理？ | 监听每个区块的事件（eth_getLogs）→ 按 mapping 逻辑处理 → 存入 PostgreSQL（Graph Node）→ 暴露 GraphQL API；确定性执行保证了同区块的重放结果一致 |
| AssemblyScript mapping 的限制？ | 没有闭包（无 lambda）、无 async/await、无正则表达式、有限的数学函数（BigInt 运算而非浮点）、不能调用外部 API——只有纯数据处理逻辑 |
| @derivedFrom 的原理？ | Graph Node 自动维护反向指针：Transfer.from = Account.address → Account.transfersFrom 自动填充。查询时自动 JOIN ⚠️ 注意：大量关联实体查询会变慢 |
| Hosted → Decentralized 迁移步骤？ | 代码审计（符合去中心化网络标准）→ 部署到 Subgraph Studio → 在 Explorer 上发布 + 质押 GRT → Curator 用 GRT 信号发现你的 subgraph → Indexer 开始索引 |
| Subgraph 同步失败如何排查？ | `graph logs --studio <deploy-id>` 查看日志；常见原因：ABI 不匹配（合约升级）、RPC 速率限制、实体冲突（ID 重复 save）、内存溢出（mapping 逻辑过于复杂） |
| 何时不用 The Graph？ | 需要实时数据（< 1 分钟延迟）→ 直接用 WebSocket 监听；需要复杂聚合（SUM/AVG/窗口函数）→ Dune Analytics；数据量极大（> 10 亿事件）→ 自建索引器 |

## 参考资料

- [The Graph 官方文档](https://thegraph.com/docs/en/) — 去中心化索引协议完整指南
- [创建 Subgraph 指南](https://thegraph.com/docs/en/developing/creating-a-subgraph/) — Schema、Mapping 与 Manifest 编写
- [The Graph 协议 GitHub](https://github.com/graphprotocol) — Graph Node、CLI 与合约源码
- [The Graph 网络文档](https://thegraph.com/docs/en/network/indexing/) — Indexer / Curator / Delegator 角色
- [GraphQL 规范](https://spec.graphql.org/) — GraphQL 查询语言标准
