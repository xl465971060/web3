# 微服务架构设计（DDD / CQRS / 服务拆分）

## 背景与痛点

将 Web3 后端从单体拆分为微服务，面临的核心问题不是技术选型，而是**边界定义**。拆得太大等于没拆，拆得太碎变成分布式单体。典型痛点：

1. **数据库耦合**：多个"微服务"共享同一数据库，表面上是微服务，实则是分布式单体——一个表结构变更导致所有服务重启。
2. **服务粒度过细**：每个 API 端点一个微服务，导致网络调用链路过深（A→B→C→D→E），单个请求延迟爆炸。
3. **分布式事务噩梦**：链上交易确认 + DB 写入 + 消息发送，三步跨三个服务，如何保证最终一致性？
4. **领域知识散落**：业务逻辑散落在多个服务中，新人无法端到端理解"一笔 Swap 交易从提交到链上确认"的完整链路。
5. **基础设施成本**：K8s + 服务网格 + 可观测性套件的运维成本远超单体，小团队难以承受。

## 核心模块（含Demo代码）

### DDD 领域驱动设计 — 战略设计

```text
Web3 知识库上下文映射：

┌─────────────────────────────────────────────────────┐
│  限界上下文 (Bounded Context)                         │
├─────────────────────────────────────────────────────┤
│  Contract Context     │  Event Context              │
│  - 合约 ABI 管理       │  - 事件监听与解析             │
│  - 合约部署与验证       │  - 事件持久化                │
│  - 源码验证           │  - 事件查询 API              │
├─────────────────────────────────────────────────────┤
│  Indexer Context      │  Analytics Context          │
│  - 区块同步           │  - Dune 查询引擎             │
│  - 交易索引           │  - 自定义看板                │
│  - 余额追踪           │  - 数据导出                  │
└─────────────────────────────────────────────────────┘
```

**DDD 战术设计在代码中的体现**：

```typescript
// contract-context/domain/Contract.ts — 聚合根
export class Contract {
  private _events: ContractEvent[] = [];

  constructor(
    public readonly id: string,
    public readonly address: string,
    public readonly chainId: number,
    private _abi: string,
    private _verified: boolean = false,
  ) {}

  // 聚合根内的业务逻辑，而非贫血模型
  verifySource(compiledBytecode: string): void {
    // 验证链上 bytecode 与源码编译产物一致
    if (this.matchBytecode(compiledBytecode)) {
      this._verified = true;
      this._events.push(new ContractVerified(this.id));
    }
  }

  // 只暴露必要的访问器
  get abi(): string { return this._abi; }
  get isVerified(): boolean { return this._verified; }
  get events(): ReadonlyArray<ContractEvent> { return this._events; }
}

// Value Object: 不可变的地址值对象
export class EthereumAddress {
  constructor(private readonly value: string) {
    if (!/^0x[a-fA-F0-9]{40}$/.test(value)) {
      throw new Error('Invalid Ethereum address');
    }
    this.value = ethers.getAddress(value); // checksum
  }

  toString(): string { return this.value; }
  equals(other: EthereumAddress): boolean {
    return this.value.toLowerCase() === other.value.toLowerCase();
  }
}
```

### 服务拆分策略 — 按业务能力而非技术层

```text
❌ 错误拆分（按技术层）：
  - controller-service
  - service-service
  - dao-service
  → 任何业务变更都需协调三个服务

✅ 正确拆分（按业务能力）：
  - event-indexer-service (Events Bounded Context)
    - 包含自己的 Controller/Service/Repository
    - 独立的 PostgreSQL + Redis
  - analytics-service (Analytics Bounded Context)
    - 独立的 ClickHouse 集群
    - 通过 Kafka 消费 indexer 产生的事件
```

### CQRS — 命令查询职责分离

```typescript
// 命令模型 (Command) — 处理写入
interface IndexBlockCommand {
  chainId: number;
  blockNumber: number;
  force?: boolean; // 强制重新索引
}

class IndexBlockCommandHandler {
  constructor(
    private provider: ethers.Provider,
    private eventStore: EventStore,
    private eventBus: EventBus,
  ) {}

  async handle(cmd: IndexBlockCommand): Promise<void> {
    const block = await this.provider.getBlock(cmd.blockNumber);
    const events = await this.parseEvents(block);

    // 写入事件存储 (Write Model)
    await this.eventStore.append(events);

    // 发布领域事件
    for (const event of events) {
      this.eventBus.publish(event);
    }
  }
}

// 查询模型 (Query) — 处理读取（可能使用不同的数据视图）
interface GetEventsQuery {
  contractAddress: string;
  fromBlock: number;
  toBlock: number;
  pageSize: number;
  cursor?: string;
}

class GetEventsQueryHandler {
  constructor(private readDb: Pool) {} // 读库（可能是只读副本）

  async handle(query: GetEventsQuery): Promise<PaginatedResult<EventDTO>> {
    // 直接查询预构建的物化视图
    // SELECT * FROM event_summary_view WHERE ...
    return { items: [], nextCursor: null };
  }
}
```

**CQRS 在 Web3 场景的优势**：
- 事件写入吞吐极高（百万级/天），用 EventStore（如 EventStoreDB）优化写入
- 查询模式多变（Dune 用户可能写任意 SQL），用列式存储（ClickHouse）优化读取
- 写入和读取可独立扩缩容

### API 组合层 — BFF (Backend for Frontend)

```typescript
// bff/nft-detail.ts — 为 NFT 详情页聚合多个微服务
export async function getNftDetailPage(
  contractAddress: string,
  tokenId: string,
): Promise<NftDetailDTO> {
  // 并发调用多个微服务，而非链式调用
  const [metadata, price, history, owner] = await Promise.all([
    metadataService.getMetadata(contractAddress, tokenId),   // Metadata Service
    marketplaceService.getPrice(contractAddress, tokenId),   // Marketplace Service
    historyService.getTransferHistory(contractAddress, tokenId), // Indexer Service
    ownershipService.getOwner(contractAddress, tokenId),     // Ownership Service
  ]);

  // BFF 层组装响应，不包含业务逻辑
  return {
    ...metadata,
    currentPrice: price,
    transferHistory: history,
    currentOwner: owner,
  };
}
```

## 核心原理

### DDD 聚合根：一致性边界的设计原理

微服务的核心难题不是"怎么拆分"，而是**一致性边界在哪里**。DDD（领域驱动设计）的聚合根回答了这个问题。

**第 1 层：聚合的核心约束**

一个聚合（Aggregate）内，**任何时间只能通过聚合根访问内部实体**。这意味着：
- 外部不能直接修改 `ContractEvent`——必须通过 `Contract` 聚合根
- 一个事务只能修改一个聚合根（跨聚合的一致性由 Saga 保证）
- 聚合通过**领域事件**通知其他聚合变更

**第 2 层：事件驱动的一致性**

当 `Contract` 的 `Transfer` 事件触发时，`NFT` 聚合和 `AccountBalance` 聚合各自通过事件处理器异步更新自己的状态。这是**最终一致性**——不同聚合的数据在短时间可能不一致，但最终会收敛。

**第 3 层：微服务通信拓扑**

```mermaid
graph TD
    subgraph 同步通信
    GW[API Gateway] -->|REST/gRPC| A[Contract Service]
    GW -->|REST/gRPC| B[NFT Service]
    GW -->|REST/gRPC| C[Account Service]
    end
    
    subgraph 异步通信 - Kafka
    A -->|ContractEvent| K[Kafka]
    B -->|NFTMinted| K
    K -->|subscribe| B
    K -->|subscribe| C
    end
    
    subgraph 数据层 - DB per Service
    A --- DBA[(PostgreSQL<br/>contracts)]
    B --- DBB[(PostgreSQL<br/>nfts)]
    C --- DBC[(PostgreSQL<br/>accounts)]
    end
    
    style K fill:#facc15,color:#000
    style GW fill:#60a5fa,color:#fff
    
    DBA -.->|"对账<br/>Reconciliation"| DBB
    DBB -.->|"对账"| DBC
```

> 核心模式：**Database per Service + Event-Driven**。每个服务有自己的数据库，这消除了数据库层面的耦合，但带来了分布式一致性问题——定时对账（reconciliation）是最后一道防线。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 如何确定服务拆分粒度？ | 遵循"两个披萨团队"原则（每个服务由一个 6-8 人团队维护）和"独立部署"原则（一个服务的变更不影响其他服务上线） |
| 微服务间通信方式？ | 同步：gRPC（高性能、强类型）、REST（通用性）；异步：Kafka（事件驱动）、RabbitMQ（任务驱动）。优先异步——解耦更好 |
| DDD 的聚合根怎么设计？ | 聚合根是一致性边界——一次事务只能修改一个聚合根。Contract 是聚合根，ContractEvent 是它的子实体，外部不能直接修改 ContractEvent |
| 分布式事务怎么处理？ | Saga 模式（协调式/编排式）+ Outbox 模式保证至少一次投递 + 消费者幂等 + 定时对账修复 |
| 如何发现跨服务的数据不一致？ | 每小时对账任务：对比 source of truth（链上数据）与各服务数据库的差异，生成 reconciliation report |
| 微服务过多导致延迟高怎么办？ | 并行调用（Promise.all/CompletableFuture）、BFF 层聚合、必要时对高频调用做数据冗余（将必要字段冗余到多个服务中） |

## 参考资料

- [Martin Fowler: 微服务架构](https://martinfowler.com/articles/microservices.html) — 微服务定义、特征与决策权衡
- [Microservices Patterns](https://microservices.io/patterns/) — Chris Richardson 微服务模式目录
- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/) — Eric Evans DDD 核心概念参考
- [12 Factor App](https://12factor.net/) — 云原生应用设计方法论
- [The Reactive Manifesto](https://www.reactivemanifesto.org/) — 响应式系统设计原则
