# 链上事件监听

## 背景与痛点

链上事件监听是 Web3 后端最核心的基础设施——DEX 成交记录、NFT Mint 通知、跨链桥存款确认、治理投票统计，全部依赖"监听合约 emit 的事件"。但实际工程中面临以下痛点：

1. **reorg 处理**：新区块可能从主链删除。如果监听器在区块确认前就处理了事件并更新了数据库，reorg 后数据库状态与链上不一致。
2. **RPC 限流**：Infura/Alchemy 免费档每秒仅 10-25 次请求，用 `contract.queryFilter` 拉取历史事件极易触发 429。
3. **断点续扫**：服务重启后需要从上次停止的区块继续扫描，不能漏也不能重复。
4. **事件顺序**：同一区块内的多个事件声明顺序由 logIndex 保证，但跨区块的顺序需要自行维护。
5. **失败重试与幂等**：处理事件后写 DB 失败时，重试可能导致重复写入。

## 核心模块（含Demo代码）

### 基础监听 — ethers.js contract.on

```typescript
// event-listener.ts
import { ethers } from 'ethers';
import { prisma } from './db';

const ABI = [
  "event Transfer(address indexed from, address indexed to, uint256 value)"
];
const CONTRACT = "0xdAC17F958D2ee523a2206206994597C13D831ec7"; // USDT

async function watchTransfer() {
  const provider = new ethers.WebSocketProvider(process.env.WS_RPC_URL!);
  const contract = new ethers.Contract(CONTRACT, ABI, provider);

  contract.on("Transfer", async (from, to, value, event) => {
    // 关键：从 event.log 获取区块和交易元数据
    const { blockNumber, transactionHash, logIndex, removed } = event.log;

    // reorg 检查：removed=true 表示该事件已被回滚
    if (removed) {
      await prisma.transfer.deleteMany({
        where: { txHash: transactionHash, logIndex }
      });
      console.warn(`Reorg detected: tx ${transactionHash}`);
      return;
    }

    // 幂等写入：用 txHash + logIndex 联合唯一键
    await prisma.transfer.upsert({
      where: { txHash_logIndex: { txHash: transactionHash, logIndex } },
      create: { from, to, value: value.toString(), blockNumber, transactionHash, logIndex },
      update: {}, // 已有则不更新
    });
  });

  console.log("Listening for USDT Transfer events...");
}
```

**WebSocket 断线重连**：`WebSocketProvider` 默认不自动重连，需包装：

```typescript
async function createRobustProvider(url: string, retries = 5) {
  for (let i = 0; i < retries; i++) {
    try {
      const provider = new ethers.WebSocketProvider(url);
      await provider.getBlockNumber(); // 验证连接
      return provider;
    } catch {
      await new Promise(r => setTimeout(r, 2000 * Math.pow(2, i)));
    }
  }
  throw new Error("Failed to connect after retries");
}
```

### 历史事件扫描 — 分批 + 断点续扫

```typescript
// historical-scanner.ts
async function scanHistoricalEvents(
  contract: ethers.Contract,
  fromBlock: number,
  toBlock: number,
  batchSize = 2000 // Infura 限制单次查询最大 2000 个区块
) {
  for (let start = fromBlock; start <= toBlock; start += batchSize) {
    const end = Math.min(start + batchSize - 1, toBlock);

    let events;
    try {
      events = await contract.queryFilter(
        contract.filters.Transfer(),
        start,
        end
      );
    } catch (err: any) {
      if (err.code === 429) {
        console.log(`Rate limited at block ${start}, waiting 5s...`);
        await new Promise(r => setTimeout(r, 5000));
        start -= batchSize; // 退回到当前批次重新拉取
        continue;
      }
      throw err;
    }

    for (const event of events) {
      await processEvent(event);
    }

    // 断点持久化：记录已扫描到的最大区块
    await redis.set('scanner:transfer:lastBlock', end.toString());
    console.log(`Scanned ${start}-${end}, ${events.length} events`);
  }
}
```

### Reorg 安全策略 — 延迟确认

```typescript
// reorg-safe-listener.ts
const CONFIRMATION_BLOCKS = 12; // 12 个区块确认（~2.5 分钟在以太坊）

interface PendingEvent {
  event: ethers.EventLog;
  seenAtBlock: number;
  retryCount: number;
}

const pendingQueue: Map<string, PendingEvent> = new Map();

contract.on("Transfer", async (...args) => {
  const event: ethers.EventLog = args[args.length - 1];
  const key = `${event.transactionHash}-${event.logIndex}`;
  pendingQueue.set(key, {
    event,
    seenAtBlock: event.blockNumber,
    retryCount: 0,
  });
});

// 每 15 秒检查队列，确认达到 12 个区块后才写入
setInterval(async () => {
  const currentBlock = await provider.getBlockNumber();
  const confirmedKeys: string[] = [];

  for (const [key, pending] of pendingQueue) {
    if (currentBlock - pending.seenAtBlock >= CONFIRMATION_BLOCKS) {
      await processEventSafely(pending.event);
      confirmedKeys.push(key);
    }
  }

  confirmedKeys.forEach(k => pendingQueue.delete(k));
}, 15000);
```

### Webhook 接收 — 使用 Alchemy/QuickNode 推送

```typescript
// webhook-handler.ts (Express/NestJS)
import express from 'express';
import { createHmac } from 'crypto';

const app = express();
app.use(express.json());

app.post('/webhook/alchemy', (req, res) => {
  const signature = req.headers['x-alchemy-signature'] as string;
  const body = JSON.stringify(req.body);

  // HMAC 验证请求来源
  const hmac = createHmac('sha256', process.env.WEBHOOK_SIGNING_KEY!);
  hmac.update(body);
  const digest = hmac.digest('hex');
  if (signature !== digest) {
    return res.status(401).send('Invalid signature');
  }

  // 快速 ACK，异步处理
  res.status(200).send('ok');

  for (const event of req.body.event.data.block.logs) {
    enqueueEvent(event); // 投递到消息队列异步处理
  }
});
```

## 核心原理

### 区块链事件监听的核心矛盾：最终性 vs 实时性

事件监听器面临的根本矛盾是：**链上数据的最终性（finality）需要时间，而业务方期望秒级响应**。PoW 链（以太坊 PoS 前）只有概率最终性——6 个区块确认提供了 ~99.9% 的确定性，但仍有微小概率被重组（reorg）。

**第 1 层：确认深度与重组概率**

以太坊 PoS 后，两个 epoch（~12.8 分钟）达到经济最终性，但 Polygon/BSC 等侧链的最终性差异巨大（Polygon 推荐 64 块，BSC 推荐 20 块）。监听器必须在"等待确认"和"尽早通知"之间权衡——DeFi 协议通常用 12 块确认（约 2 分钟），NFT mint 可以容忍 1-2 块。

**第 2 层：事件订阅的三种模式**

| 模式 | 延迟 | 可靠性 | 适用场景 |
|------|------|--------|----------|
| WebSocket (`eth_subscribe`) | 秒级 | 低（连接断线丢事件） | 非关键通知 |
| HTTP Polling (`eth_getLogs`) | 分钟级 | 中（依赖 RPC 质量） | 批量索引 |
| Webhook (Alchemy Notify) | 秒级 | 高（托管重试+去重） | 生产关键路径 |

**第 3 层：Checkpoint 与断点续扫**

```mermaid
sequenceDiagram
    participant Chain as 区块链
    participant Listener as 事件监听器
    participant MQ as 消息队列
    participant DB as 业务数据库
    participant Redis as Redis (Checkpoint)

    Chain->>Listener: eth_getLogs(block 1000-2000)
    Listener->>Listener: 解析 500 条事件
    Listener->>MQ: 批量投递事件
    Listener->>Redis: SET scan:lastBlock 2000
    Note over Listener: 先写 Checkpoint 再写 MQ?<br/>不——MQ 投递失败则 Checkpoint<br/>前移导致事件丢失
    
    Chain->>Listener: eth_getLogs(block 2000-3000)
    Note over Listener: 若此时 crash，重启后从 2000 恢复
    
    MQ->>DB: 消费者写入 (upsert by txHash+logIndex)
    Note over DB: 幂等：UNIQUE(txHash, logIndex)
```

> 核心规则：**Checkpoint 记录的是"已投递（但未必已处理）"的区块号，而非"已确认无误"的区块号**。最终的幂等性交由消费者通过唯一键保证——数据完整性不能仅靠 Checkpoint。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| reorg 怎么处理？ | 三层策略：(1) WebSocket `event.log.removed` 字段实时感知回滚；(2) N 区块延迟确认（以太坊 12 块，Polygon 64 块）；(3) 定时任务对比最新确认区块与 DB 记录做 reconciliation |
| queryFilter 被限流怎么办？ | 减小 batchSize（500-2000），指数退避重试（2s/4s/8s），多 RPC 轮转（round-robin），使用付费 RPC 专有端点 |
| 事件丢失怎么发现和修复？ | Sentry 告警 + 定时对账任务：每小时对比 `provider.getBlockNumber()` 与 `scanner:lastBlock`，差距 > 100 块触发告警并自动补扫 |
| WebSocket vs HTTP 订阅？ | WebSocket 延迟低（秒级），但连接不稳定需自建重连；HTTP Polling 简单可靠，适合非实时场景；生产环境使用 Webhook（Alchemy Notify）最省心 |
| 如何处理事件处理的幂等？ | (txHash, logIndex) 联合唯一键 upsert；或使用 Redis SETNX 去重，处理前 SET，TTL 24h |
| Go 语言中 ethclient 的实现区别？ | geth `ethclient.SubscribeFilterLogs` 用 WebSocket 订阅，`FilterLogs` 用 HTTP eth_getLogs；v1.11+ 的 ethclient 不自动处理 reorg remove |

## 参考资料

- [ethers.js Provider API](https://docs.ethers.org/v6/api/providers/) — 事件订阅 `on()`、历史查询 `queryFilter()`
- [Geth JSON-RPC 文档](https://geth.ethereum.org/docs/interacting-with-geth/rpc) — `eth_getLogs` / `eth_subscribe` 参数详解
- [Ethereum JSON-RPC 规范](https://ethereum.org/en/developers/docs/apis/json-rpc/) — 以太坊 RPC 接口标准
- [Alchemy API 参考](https://docs.alchemy.com/reference/api-overview) — 付费 RPC 增强 API（Webhook、WebSocket）
- [Infura 文档](https://docs.infura.io/api) — 托管以太坊节点与事件订阅
