# 消息队列（RabbitMQ / Redis Queue / 任务调度）

## 背景与痛点

Web3 后端中大量操作不适合同步处理：链上事件入库、NFT 元数据爬取、批量转账 Gas 估算、区块数据归档。消息队列解耦生产者和消费者，提供异步、削峰、重试的能力。常见痛点：

1. **消息可靠性**：消费者崩溃后消息是否丢失？RabbitMQ 的 ACK 机制与 Redis 的 `BRPOPLPUSH` 可靠性完全不同。
2. **消息顺序**：同一合约的事件必须按 logIndex 顺序消费，但多消费者并行会打乱顺序——需要分区顺序保证。
3. **幂等消费**：网络抖动导致 ACK 超时，消息被重新投递——消费者必须幂等。
4. **死信处理**：消息处理连续失败后不能无限重试，需要死信队列（DLQ）+ 告警机制。
5. **监控缺失**：队列积压、消费延迟、失败率——没有监控就不知道系统是否健康。

## 核心模块（含Demo代码）

### RabbitMQ — AMQP 协议与可靠投递

```typescript
// rabbitmq-producer.ts
import amqp from 'amqplib';

async function setupRabbitMQ() {
  const conn = await amqp.connect(process.env.RABBITMQ_URL!);
  const channel = await conn.createChannel();

  // 声明 Exchange
  await channel.assertExchange('web3.events', 'topic', {
    durable: true, // 持久化：重启不丢失
  });

  // 声明死信队列
  await channel.assertQueue('web3.events.dlq', { durable: true });

  return channel;
}

// 生产者：发布链上事件
async function publishChainEvent(
  channel: amqp.Channel,
  event: { name: string; data: any }
) {
  const routingKey = `event.${event.name}`; // event.Transfer, event.Approval

  channel.publish(
    'web3.events',
    routingKey,
    Buffer.from(JSON.stringify(event.data)),
    {
      persistent: true, // 消息持久化到磁盘
      messageId: `${event.data.txHash}-${event.data.logIndex}`,
      timestamp: Date.now(),
    }
  );
}

// 消费者：按事件类型路由
async function startEventConsumer() {
  const conn = await amqp.connect(process.env.RABBITMQ_URL!);
  const channel = await conn.createChannel();

  const queue = await channel.assertQueue('event.transfer', {
    durable: true,
    deadLetterExchange: '', // 使用默认 exchange
    deadLetterRoutingKey: 'web3.events.dlq', // 死信投递目标
    messageTtl: 60000, // 消息 TTL（60s 后转入 DLQ）
  });

  await channel.bindQueue(queue.queue, 'web3.events', 'event.Transfer');

  channel.prefetch(10); // 每个消费者最多 10 条未 ACK 消息

  channel.consume(queue.queue, async (msg) => {
    if (!msg) return;

    try {
      const event = JSON.parse(msg.content.toString());
      await processTransfer(event);

      // 处理成功后 ACK
      channel.ack(msg);
    } catch (err) {
      console.error(`Failed to process: ${msg.properties.messageId}`);

      // 重试逻辑：检查重试次数
      const retryCount = (msg.properties.headers?.['x-retry-count'] || 0) + 1;
      if (retryCount <= 3) {
        // 延迟重试：重新发布到延迟队列
        channel.publish('web3.events', 'event.Transfer.retry', msg.content, {
          persistent: true,
          headers: { 'x-retry-count': retryCount },
          expiration: String(10000 * retryCount), // 指数退避 10s/20s/30s
        });
        channel.ack(msg); // ACK 原消息（已转发到重试队列）
      } else {
        // 超过重试次数：NACK 不重新入队 → 进入 DLQ
        channel.nack(msg, false, false);
      }
    }
  });
}
```

**RabbitMQ 可靠性保证链**：`persistent exchange + persistent queue + persistent message + publisher confirm + consumer manual ACK`

### Redis Queue — 轻量级任务队列

```typescript
// redis-queue.ts — 基于 BRPOPLPUSH 的可靠队列
import Redis from 'ioredis';

const QUEUE = 'task:chain-sync';
const PROCESSING = 'task:chain-sync:processing'; // 备份队列

async function enqueueTask(task: SyncTask) {
  await redis.lpush(QUEUE, JSON.stringify(task));
}

async function processTasks() {
  while (true) {
    // BRPOPLPUSH：原子地将消息从源队列移到备份队列
    // 消费者崩溃后可从备份队列恢复消息
    const task = await redis.brpoplpush(QUEUE, PROCESSING, 5);
    if (!task) continue; // 超时，无新任务

    try {
      const parsed: SyncTask = JSON.parse(task);
      await executeSyncTask(parsed);
      // 成功后从备份队列删除
      await redis.lrem(PROCESSING, 1, task);
    } catch (err) {
      console.error('Task failed, stays in processing queue for retry', err);
      // 失败的消息留在 PROCESSING 队列
      // 定时任务扫描 PROCESSING 队列，超时消息重新入队
    }
  }
}

// 定时扫描超时消息（独立进程）
setInterval(async () => {
  const stuckTasks = await redis.lrange(PROCESSING, 0, -1);
  for (const task of stuckTasks) {
    const parsed = JSON.parse(task);
    if (Date.now() - parsed.startedAt > 300000) { // 5 分钟超时
      await redis.lpush(QUEUE, task); // 重新入队
      await redis.lrem(PROCESSING, 1, task);
    }
  }
}, 60000);
```

**Redis Queue vs RabbitMQ**：
| 维度 | Redis Queue | RabbitMQ |
|------|------------|----------|
| 可靠性 | 弱（需自建备份队列） | 强（持久化 + ACK） |
| 性能 | 极高（内存操作） | 中等（磁盘 I/O） |
| 路由 | 简单（单队列） | 复杂（Exchange + Binding） |
| 运维 | 简单（已有 Redis） | 需额外部署 |
| 适用场景 | 轻量任务、已有 Redis | 核心业务、金融级可靠性 |

### 任务调度 — Bull (Redis-based)

```typescript
// bull-queue.ts — 定时 + 延迟 + 优先级任务
import Bull from 'bull';
import Redis from 'ioredis';

const eventQueue = new Bull('chain-events', {
  redis: { host: 'localhost', port: 6379 },
  defaultJobOptions: {
    attempts: 3, // 最多重试 3 次
    backoff: {
      type: 'exponential', // 指数退避
      delay: 2000, // 初始延迟 2s
    },
    removeOnComplete: 100, // 保留最近 100 条完成记录
    removeOnFail: 500, // 保留最近 500 条失败记录
  },
});

// 定义处理器
eventQueue.process('sync-blocks', 5, async (job) => { // 5 并发
  const { fromBlock, toBlock, chainId } = job.data;
  
  // 进度更新（WebSocket 推送给前端）
  for (let block = fromBlock; block <= toBlock; block++) {
    await syncBlock(chainId, block);
    const progress = ((block - fromBlock) / (toBlock - fromBlock)) * 100;
    job.progress(Math.round(progress));
  }
  
  return { synced: toBlock - fromBlock + 1 };
});

// 添加定时任务
await eventQueue.add('sync-blocks',
  { fromBlock: 19000000, toBlock: 19100000, chainId: 1 },
  {
    jobId: 'daily-sync', // 幂等：同一 jobId 不会重复添加
    repeat: { cron: '0 2 * * *' }, // 每天凌晨 2 点
  }
);

// 添加延迟任务
await eventQueue.add('sync-blocks',
  { fromBlock: current, toBlock: current + 1000 },
  { delay: 60000 } // 1 分钟后执行
);

// 事件监听
eventQueue.on('completed', (job, result) => {
  console.log(`Job ${job.id} completed:`, result);
});

eventQueue.on('failed', (job, err) => {
  console.error(`Job ${job.id} failed after ${job.attemptsMade} attempts:`, err.message);
});

// 获取队列统计
const counts = await eventQueue.getJobCounts();
// { waiting: 3, active: 5, completed: 142, failed: 2, delayed: 1 }
```

## 核心原理

### RabbitMQ 的消息可靠性链路：从 Producer 到 Consumer

消息队列的核心承诺是"不丢消息"，但这需要**生产端→Broker→消费端**三个环节的联合保证。任何一个环节的松懈都会导致消息丢失。

**第 1 层：三层可靠性保证**

| 环节 | 风险 | 保护机制 |
|------|------|----------|
| 生产端 → Broker | 网络丢包、Broker 宕机 | Publisher Confirm + 重试 |
| Broker 内部 | 进程崩溃、磁盘故障 | 消息持久化 + 镜像队列 |
| Broker → 消费端 | 消费者 crash 前未处理完 | 手动 ACK + prefetch=1 |

**第 2 层：Publisher Confirm 异步确认**

RabbitMQ 的 Publisher Confirm 是异步的——生产者发送消息后不阻塞等待，而是注册一个回调。Broker 在消息被所有镜像队列写入磁盘后异步发送 `basic.ack`。如果一定时间内未收到 ack（或收到 nack），生产者重发。

**第 3 层：镜像队列的 Quorum 机制**

经典镜像队列使用**主从复制**：所有写操作先到 Master，Master 同步给所有 Mirror，全部成功后才返回 confirm。这保证了数据的强一致性，但代价是写入延迟 = 最慢的 Mirror 节点延迟。RabbitMQ 3.8+ 引入 Quorum Queue（基于 Raft），过半节点确认即可——更低的延迟和更高的可用性。

```mermaid
sequenceDiagram
    participant P as Producer
    participant EX as Exchange
    participant Q as Queue (Master)
    participant QM1 as Mirror 1
    participant QM2 as Mirror 2
    participant C as Consumer
    participant DB as 业务 DB

    P->>EX: basicPublish(msg, routingKey)
    EX->>Q: 路由到目标 Queue
    
    Note over Q,QM2: 持久化阶段
    Q->>Q: 写入磁盘 (fsync)
    Q->>QM1: 同步消息
    Q->>QM2: 同步消息
    QM1-->>Q: ✓ 已持久化
    QM2-->>Q: ✓ 已持久化
    
    Q-->>P: basic.ack (Publisher Confirm)
    Note over P: 此时消息已安全落盘<br/>生产者可以放心删除本地缓存
    
    Q->>C: 推送消息 (prefetch=1)
    C->>C: 解析 + 验证
    C->>DB: 写入业务数据
    DB-->>C: ✓ 写入成功
    C-->>Q: basic.ack (手动确认)
    Note over Q: 收到 ACK 后才删除消息
    
    C->>C: 处理成功，继续取下一个
```

> 这条链路中，**Prefetch=1** 是关键设置——它确保消费者同一时间只处理一条消息，如果消费者在处理中崩溃，消息会自动回到队列（未被 ACK），由其他消费者拾取。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 消息丢失场景与防范？ | 生产者→MQ：publisher confirm；MQ 内部：持久化 exchange+queue+message + 镜像集群；MQ→消费者：手动 ACK |
| 如何保证消息顺序？ | 全局顺序用单队列单消费者；分区顺序：按 `contractAddress` hash 到固定队列，同一合约的事件永远被同一消费者处理 |
| 消息重复消费怎么处理？ | 消费者幂等：数据库唯一约束（txHash+logIndex）+ Redis SETNX 去重 + 业务状态机（已完成则跳过） |
| 死信队列的设计？ | DLQ 作为兜底：超过重试次数或 TTL 的消息转入 DLQ → 人工排查 → 修复后重新入队；DLQ 需独立监控告警 |
| RabbitMQ 的 exchange 类型？ | direct（精确路由 key 匹配）、topic（通配符匹配 `event.*.*`）、fanout（广播所有队列）、headers（按 header 匹配） |
| 消息积压怎么处理？ | 水平扩容消费者数量（需分区消息避免乱序）；临时提升 `prefetch` 值；检查是否是 DB 写入慢导致消费阻塞；极端情况跳过非核心消息优先处理核心 |

## 参考资料

- [RabbitMQ 官方文档](https://www.rabbitmq.com/docs) — Exchange / Queue / Binding 模型详解
- [RabbitMQ Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — 发布确认与消息可靠性
- [Redis Streams 文档](https://redis.io/docs/latest/develop/data-types/streams/) — 轻量消息队列与消费者组
- [Bull 任务队列](https://github.com/OptimalBits/bull) — Node.js 中基于 Redis 的任务队列
- [Debezium CDC](https://debezium.io/documentation/) — 数据库变更捕获，Outbox 模式消息发送
- [Apache Kafka 文档](https://kafka.apache.org/documentation/) — 分布式日志系统，对比参考
