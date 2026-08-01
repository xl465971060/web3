# Saga 分布式事务

## 背景与痛点

Web3 场景中，"一笔链上交易确认"后面往往跟着一串跨服务的操作：索引器写事件、钱包服务更新余额、通知服务推送给用户。这些操作分散在 3-4 个微服务中，每个都有自己独立的数据库。常见痛点：

1. **跨服务数据不一致**：链上交易已确认（不可逆），但索引器的数据库写入失败——用户看到链上有记录但前端查不到。
2. **补偿逻辑复杂**：6 步 Saga 中第 4 步失败，需要逆序执行前 3 步的补偿操作——每个补偿本身也可能失败。
3. **并发隔离缺失**：Saga 缺乏传统 ACID 事务的隔离性，一个 Saga 写入的数据可能被另一个 Saga 中途读取（脏读）。
4. **超时处理**：某个步骤调用远程服务超时，不确定是执行成功还是失败——需要查询重试还是触发补偿？
5. **幂等补偿**：补偿操作可能被执行多次（网络重试），必须保证补偿幂等。

## 核心模块（含Demo代码）

### 编排式 Saga (Orchestration)

```typescript
// saga-orchestrator.ts — 中心编排器
interface SagaStep<T> {
  name: string;
  execute: (data: T) => Promise<Partial<T>>;
  compensate: (data: T) => Promise<void>;
}

class SagaOrchestrator<T> {
  async execute(steps: SagaStep<T>[], initialData: T): Promise<T> {
    const executedSteps: SagaStep<T>[] = [];
    let data = { ...initialData };

    for (const step of steps) {
      try {
        console.log(`[Saga] Executing: ${step.name}`);
        const result = await step.execute(data);
        data = { ...data, ...result };
        executedSteps.push(step);
      } catch (error) {
        console.error(`[Saga] Failed at step: ${step.name}`, error);
        // 逆序补偿已执行的步骤
        await this.compensate([...executedSteps].reverse(), data);
        throw new SagaFailedError(step.name, error);
      }
    }
    return data;
  }

  private async compensate(steps: SagaStep<T>[], data: T) {
    for (const step of steps) {
      try {
        console.log(`[Saga] Compensating: ${step.name}`);
        await step.compensate(data);
      } catch (error) {
        console.error(`[Saga] Compensation failed for ${step.name}`, error);
        // 补偿失败 → 记录到"待人工处理"表，告警
        await savePendingCompensation(step.name, data, error);
      }
    }
  }
}
```

### Web3 用例：链上交易确认 + 多服务协调

```typescript
// onchain-tx-saga.ts
interface TxSagaData {
  txHash: string;
  chainId: number;
  from: string;
  to: string;
  value: string;
  blockNumber?: number;
}

// 步骤 1：等待链上确认
const awaitConfirmation: SagaStep<TxSagaData> = {
  name: 'awaitBlockConfirmation',
  async execute(data) {
    const receipt = await provider.waitForTransaction(data.txHash, 2); // 2 个确认
    return { blockNumber: receipt.blockNumber };
  },
  async compensate(data) {
    // 链上交易已确认，不可逆转
    // 补偿方式是：记录异常 → 人工处理 → 业务层标记为"需退款"
    console.warn(`Cannot revert on-chain tx ${data.txHash}, manual intervention needed`);
  },
};

// 步骤 2：更新索引器数据库
const indexEvent: SagaStep<TxSagaData> = {
  name: 'indexTransferEvent',
  async execute(data) {
    await db.transfer.create({
      data: {
        txHash: data.txHash,
        blockNumber: data.blockNumber!,
        from: data.from,
        to: data.to,
        value: data.value,
      },
    });
    return {};
  },
  async compensate(data) {
    // 补偿：删除已写入的记录
    await db.transfer.delete({ where: { txHash: data.txHash } });
  },
};

// 步骤 3：更新用户余额
const updateBalance: SagaStep<TxSagaData> = {
  name: 'updateBalance',
  async execute(data) {
    await db.$transaction([
      db.balance.upsert({
        where: { address: data.from },
        update: { amount: { decrement: BigInt(data.value) } },
        create: { address: data.from, amount: BigInt(data.value) },
      }),
      db.balance.upsert({
        where: { address: data.to },
        update: { amount: { increment: BigInt(data.value) } },
        create: { address: data.to, amount: BigInt(data.value) },
      }),
    ]);
    return {};
  },
  async compensate(data) {
    // 补偿：反向调整余额
    await db.$transaction([
      db.balance.update({
        where: { address: data.from },
        data: { amount: { decrement: BigInt(data.value) } },
      }),
      db.balance.update({
        where: { address: data.to },
        data: { amount: { increment: BigInt(data.value) } },
      }),
    ]);
  },
};

// 步骤 4：发送通知
const sendNotification: SagaStep<TxSagaData> = {
  name: 'pushNotification',
  async execute(data) {
    await notificationService.send(data.to, {
      title: 'Transfer Received',
      body: `You received ${data.value} from ${data.from}`,
    });
    return {};
  },
  async compensate(data) {
    // 补偿：发送错误通知（而非撤回已发通知）
    await notificationService.send(data.to, {
      title: 'Transfer Processing Error',
      body: `Transfer ${data.txHash} may not have completed. Check your balance.`,
    });
  },
};

// 执行 Saga
const saga = new SagaOrchestrator<TxSagaData>();
await saga.execute(
  [awaitConfirmation, indexEvent, updateBalance, sendNotification],
  { txHash, chainId, from, to, value }
);
```

### 协调式 Saga (Choreography) — 事件驱动

```typescript
// 协调式 Saga：各服务通过事件总线协作，无中心编排器

// 索引器服务：监听到交易确认事件后写入
@EventPattern('tx.confirmed')
async handleTxConfirmed(event: TxConfirmedEvent) {
  await db.transfer.create({ data: event });
  // 发布"已索引"事件
  await eventBus.publish('transfer.indexed', { txHash: event.txHash });
}

// 余额服务：监听到已索引事件后更新余额
@EventPattern('transfer.indexed')
async handleTransferIndexed(event: TransferIndexedEvent) {
  await updateBalances(event);
  // 发布"余额已更新"事件
  await eventBus.publish('balance.updated', { txHash: event.txHash });
}

// 通知服务：监听到余额更新后推送
@EventPattern('balance.updated')
async handleBalanceUpdated(event: BalanceUpdatedEvent) {
  await sendNotification(event);
}

// 如果 balance.updated 失败，余额服务需要补偿（逆序发布补偿事件）
@EventPattern('balance.updated.failed')
async handleBalanceUpdateFailed(event: FailedEvent) {
  // 回滚余额
  await revertBalances(event.txHash);
  // 发布补偿事件给索引器
  await eventBus.publish('transfer.rollback', { txHash: event.txHash });
}
```

### Outbox 模式 — 保证事件可靠发布

```typescript
// outbox.ts — 解决"数据库写入 + 事件发布"的原子性问题
async function indexAndPublishEvent(event: ChainEvent) {
  // 使用数据库事务保证原子性
  await db.$transaction(async (tx) => {
    // 1. 写入业务数据
    await tx.transfer.create({ data: event });

    // 2. 写入 outbox 表（同一事务）
    await tx.outbox.create({
      data: {
        aggregateType: 'Transfer',
        aggregateId: event.txHash,
        eventType: 'transfer.indexed',
        payload: JSON.stringify(event),
        createdAt: new Date(),
      },
    });
  });

  // 事务提交后，异步发送（独立的发件箱轮询器）
  // 如果发送失败，发件箱轮询器会重试
}

// Outbox 轮询器：独立进程，扫描待发送事件
setInterval(async () => {
  const messages = await db.outbox.findMany({
    where: { sentAt: null },
    orderBy: { createdAt: 'asc' },
    take: 100,
  });

  for (const msg of messages) {
    try {
      await kafka.send('transfer.indexed', msg.payload);
      await db.outbox.update({
        where: { id: msg.id },
        data: { sentAt: new Date() },
      });
    } catch (err) {
      // 保留在 outbox，下次重试
      console.error(`Failed to send outbox message ${msg.id}`);
    }
  }
}, 1000);
```

## 核心原理

### Saga 的补偿事务：逆向操作的数学基础

Saga 的本质是**长事务拆分为一系列本地事务，每个本地事务有对应的补偿事务**。这不是 ACID 的替代品，而是**最终一致性**的实现模式。

**第 1 层：补偿事务的幂等性要求**

补偿事务必须满足：`Compensate(T) ∘ T = Identity`（补偿执行后，系统回到与 T 执行前一致的状态）。关键约束：
- 补偿可能被多次调用（重试机制），必须幂等
- 补偿是**语义补偿**（如"退款 100 元"），而非技术回滚（数据库 UNDO）
- 补偿失败需要人工介入——没有自动回滚机制

**第 2 层：编排式 vs 协调式的本质区别**

| 维度 | 编排式 (Orchestration) | 协调式 (Choreography) |
|------|----------------------|---------------------|
| 控制流 | 中心编排器显式调用 | 事件驱动，服务自主响应 |
| 可见性 | 编排器能看到全流程 | 流程分散，需事件追踪 |
| 耦合度 | 编排器耦合所有服务 | 服务仅耦合事件 |
| 故障处理 | 编排器统一处理 | 各服务独立处理 |

**第 3 层：Saga + Outbox 的原子性保证**

```mermaid
sequenceDiagram
    participant S as Saga Orchestrator
    participant DB as 本地数据库
    participant Outbox as Outbox 表
    participant Poller as Outbox Poller
    participant MQ as Kafka / RabbitMQ

    S->>DB: BEGIN TRANSACTION
    S->>DB: UPDATE orders SET status='pending_payment' WHERE id=123
    S->>Outbox: INSERT INTO outbox (topic, payload) VALUES ('payment.requested', {...})
    S->>DB: COMMIT
    Note over DB,Outbox: 业务写入 + Outbox 写入<br/>在同一事务中原子完成

    Poller->>Outbox: SELECT * FROM outbox WHERE sent_at IS NULL LIMIT 100
    Poller->>MQ: 发送消息
    MQ-->>Poller: ack ✓
    Poller->>Outbox: UPDATE outbox SET sent_at=NOW() WHERE id=...
    
    MQ->>S: PaymentService 消费 → 处理完成
    S->>DB: UPDATE orders SET status='paid' WHERE id=123
```

> Outbox 模式的精髓：**业务写入和消息发送在同一数据库事务中原子完成**——要么都成功要么都失败。Outbox Poller 是独立的轮询进程，将未发送的消息投递到消息队列。这解决了"分布式事务中，数据库写入成功但消息发送失败"的经典问题。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 编排式 vs 协调式 Saga？ | 编排式：中心编排器控制流程，清晰可追踪，但编排器是单点；协调式：事件驱动，松耦合，但流程分散难以追踪。中型项目用编排式，大型微服务用协调式 |
| Saga 的隔离性问题？ | 缺乏传统 ACID 的 I（隔离性），需要应用层处理：Semantic Lock（业务状态机标记"处理中"）、Commutative Updates（操作可交换顺序）、Pessimistic View（重读验证） |
| 补偿失败怎么办？ | 补偿必须幂等（可多次执行）；补偿失败记录到"pending_compensation"表 + PagerDuty 告警；运营后台提供手动重试/强制完成 |
| Saga 与 2PC 的区别？ | 2PC 是同步强一致的阻塞协议（Prepare → Commit/Abort），单点故障导致整个系统阻塞；Saga 是异步最终一致的，各步骤独立提交，失败后补偿 |
| Outbox 模式如何保证不丢消息？ | 业务写入 + Outbox 写入在同一数据库事务中原子完成；独立轮询器从 Outbox 表读取并发送；CDC（Change Data Capture）方式用 Debezium 监听 binlog 发送更实时 |
| 如何处理 Saga 超时？ | 每个步骤设超时时间；超时后查询步骤状态（幂等查询）决定是重试还是补偿；使用"超时管理器"定时扫描长时间未完成的 Saga |

## 参考资料

- [Saga 模式 (Microservices.io)](https://microservices.io/patterns/data/saga.html) — Chris Richardson 编排式/协调式 Saga 详解
- [Microsoft Azure: Saga 分布式事务](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/saga/saga) — 补偿事务与故障恢复模式
- [Transactional Outbox 模式](https://microservices.io/patterns/data/transactional-outbox.html) — 保证数据库写入与消息发送的原子性
- [Debezium 文档](https://debezium.io/documentation/) — 基于 CDC 的 Outbox 模式实现
- [Axon Framework](https://docs.axoniq.io/reference-guide/) — CQRS + Event Sourcing + Saga 实现
