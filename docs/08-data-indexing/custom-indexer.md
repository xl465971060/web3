# 自建索引器（事件扫描 / 去重 / 断点续扫）

## 背景与痛点

当前端需要"某地址 3 年内所有 DEX 交易"或"某 NFT 集合的历史持有者"时，The Graph 的 GraphQL 和 Dune 的 SQL 可能无法满足实时性或灵活性的要求。自建索引器是最底层、最灵活但也最"重"的方案。常见痛点：

1. **RPC 速率限制**：Infura 免费档限制 eth_getLogs 每次最多 2000 个区块——扫 100 万个区块需要 500 次请求，会被限流。
2. **断点恢复的原子性**：扫到区块 10000 时服务崩溃，重启后从哪个区块开始？block_number 保存时机不当会导致漏扫或重复扫。
3. **事件去重**：reorg 导致同一事件被扫描两次，或分批次扫描的边界区块被两次包含。
4. **内存溢出**：扫到一个"NFT 项目方给 50000 个地址空投"的区块时，事件量暴增，索引器内存溢出。
5. **数据回填的策略**：新需求要索引已存在的几百个合约，如何高效并行扫描？

## 核心模块（含Demo代码）

### 基础扫描器 — 分批 + 断点续扫

```typescript
// block-scanner.ts
import { ethers } from 'ethers';
import { prisma } from './db';
import { redis } from './redis';

const BATCH_SIZE = 1000; // 每批扫描 1000 个区块
const MAX_RETRIES = 3;

async function scanBlocks(
  contract: ethers.Contract,
  filter: ethers.EventFilter,
  fromBlock: number,
  toBlock: number,
  checkpointKey: string,
) {
  let currentFrom = fromBlock;

  while (currentFrom <= toBlock) {
    const currentTo = Math.min(currentFrom + BATCH_SIZE - 1, toBlock);

    let events: ethers.EventLog[] = [];
    let retries = 0;

    while (retries < MAX_RETRIES) {
      try {
        events = (await contract.queryFilter(
          filter,
          currentFrom,
          currentTo,
        )) as ethers.EventLog[];
        break; // 成功，跳出重试循环
      } catch (err: any) {
        retries++;
        if (err.code === 429 || err.code === 'SERVER_ERROR') {
          const backoff = Math.pow(2, retries) * 1000;
          console.log(
            `Rate limited at ${currentFrom}-${currentTo}, waiting ${backoff}ms (retry ${retries})`
          );
          await new Promise(r => setTimeout(r, backoff));
        } else {
          throw err; // 非限流错误，直接抛出
        }
      }
    }

    if (retries >= MAX_RETRIES) {
      console.error(`Failed to scan ${currentFrom}-${currentTo} after ${MAX_RETRIES} retries`);
      // 记录失败区间供后续人工修复
      await saveFailedRange(checkpointKey, currentFrom, currentTo);
      currentFrom = currentTo + 1;
      continue;
    }

    // 处理事件
    await processEventsBatch(events);

    // 断点持久化（用 Redis 保证原子性）
    await redis.set(checkpointKey, currentTo.toString());
    console.log(`Scanned ${currentFrom}-${currentTo}, got ${events.length} events`);
    currentFrom = currentTo + 1;
  }

  console.log(`Scan complete: ${fromBlock}-${toBlock}`);
}
```

### 去重机制 — 复合唯一键

```typescript
// dedup.ts
import { prisma } from './db';

async function upsertEvent(event: ethers.EventLog): Promise<void> {
  const { blockNumber, transactionHash, logIndex, removed } = event;

  // 唯一键：(transactionHash, logIndex, contractAddress)
  const key = {
    transactionHash_logIndex_contractAddress: {
      transactionHash,
      logIndex,
      contractAddress: event.address.toLowerCase(),
    },
  };

  if (removed) {
    // reorg 移除
    await prisma.chainEvent.deleteMany({
      where: {
        transactionHash,
        logIndex,
        contractAddress: event.address.toLowerCase(),
      },
    });
    console.warn(`Reorg removed: ${transactionHash}-${logIndex}`);
    return;
  }

  // 幂等 upsert
  await prisma.chainEvent.upsert({
    where: key,
    create: {
      blockNumber,
      transactionHash,
      logIndex,
      contractAddress: event.address.toLowerCase(),
      eventName: event.fragment?.name || 'Unknown',
      topic0: event.topics[0],
      topic1: event.topics[1] || null,
      topic2: event.topics[2] || null,
      topic3: event.topics[3] || null,
      data: event.data,
      params: parseEventArgs(event),
      blockTimestamp: new Date(), // 从 block 获取实际时间戳
    },
    update: {}, // 已存在时不更新
  });
}
```

### 并行扫描 — 分批并发

```typescript
// parallel-scanner.ts
import PQueue from 'p-queue';

async function parallelScan(
  contract: ethers.Contract,
  fromBlock: number,
  toBlock: number,
  parallelism: number = 5,
) {
  const queue = new PQueue({ concurrency: parallelism });
  const BATCH = 2000;

  // 将大范围切分为多个小任务
  const tasks: { from: number; to: number }[] = [];
  for (let i = fromBlock; i <= toBlock; i += BATCH) {
    tasks.push({ from: i, to: Math.min(i + BATCH - 1, toBlock) });
  }

  console.log(`Scanning ${fromBlock}-${toBlock} in ${tasks.length} tasks, ${parallelism} parallel`);

  // 按 block range 排序（确保数据库写入有序，避免主键冲突）
  tasks.sort((a, b) => a.from - b.from);

  // 并行执行但保序处理结果
  const results = await Promise.all(
    tasks.map(async (task, index) => {
      // 通过队列控制并发
      return queue.add(async () => {
        console.log(`Worker processing ${task.from}-${task.to}`);
        const events = await contract.queryFilter(
          contract.filters.Transfer(),
          task.from,
          task.to,
        );
        return { taskIndex: index, events };
      });
    })
  );

  // 按 taskIndex 排序后顺序写入（避免数据库死锁）
  results.sort((a, b) => a.taskIndex - b.taskIndex);
  for (const { events } of results) {
    for (const event of events) {
      await upsertEvent(event as ethers.EventLog);
    }
  }
}
```

### 重扫与数据修复

```typescript
// re-scan.ts
interface ReorgInfo {
  blockNumber: number;
  expectedHash: string;
  actualHash: string;
}

async function detectAndFixReorgs(
  provider: ethers.Provider,
  fromBlock: number,
  toBlock: number,
) {
  // 1. 从数据库获取已索引的区块哈希
  const indexedBlocks = await prisma.$queryRaw<Array<{
    block_number: number;
    indexed_hash: string;
  }>>`
    SELECT DISTINCT block_number, MIN(tx_hash) as indexed_hash
    FROM chain_events
    WHERE block_number BETWEEN ${fromBlock} AND ${toBlock}
    GROUP BY block_number
    ORDER BY block_number
  `;

  let reorgDetected = false;

  for (const row of indexedBlocks) {
    // 2. 查询链上最新区块哈希
    const block = await provider.getBlock(row.block_number);

    if (!block) {
      console.warn(`Block ${row.block_number} no longer exists`);
      reorgDetected = true;
      await handleReorg(row.block_number);
      continue;
    }

    if (block.hash?.toLowerCase() !== row.indexed_hash?.toLowerCase()) {
      console.warn(
        `Reorg at block ${row.block_number}: expected ${row.indexed_hash}, got ${block.hash}`
      );
      reorgDetected = true;
      await handleReorg(row.block_number);
    }
  }

  if (reorgDetected) {
    console.log('Reorg detected and handled');
  }
}

async function handleReorg(blockNumber: number) {
  // 1. 删除该区块的所有已索引事件
  const deleted = await prisma.chainEvent.deleteMany({
    where: { blockNumber },
  });
  console.log(`Deleted ${deleted.count} events from reorged block ${blockNumber}`);

  // 2. 重置断点到此区块，下次扫描会重新处理
  await redis.set('scanner:checkpoint', (blockNumber - 1).toString());

  // 3. 发送告警
  await sendAlert({
    type: 'REORG_DETECTED',
    blockNumber,
    deletedCount: deleted.count,
  });
}
```

### Go 版本索引器（高性能）

```go
// indexer.go — Go 实现百万级吞吐
package indexer

import (
    "context"
    "sync"
    "time"
    "github.com/ethereum/go-ethereum/ethclient"
    "github.com/jackc/pgx/v5/pgxpool"
)

type Indexer struct {
    client   *ethclient.Client
    db       *pgxpool.Pool
    contracts []ContractConfig
}

func (idx *Indexer) ScanRange(ctx context.Context, from, to uint64) error {
    const batchSize = 2000
    const workers = 4

    batches := make(chan [2]uint64, workers*2)
    var wg sync.WaitGroup

    // Worker pool
    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for batch := range batches {
                idx.processBatch(ctx, batch[0], batch[1])
            }
        }()
    }

    // 投喂批次
    for start := from; start <= to; start += batchSize {
        end := start + batchSize - 1
        if end > to {
            end = to
        }
        batches <- [2]uint64{start, end}
    }
    close(batches)
    wg.Wait()
    return nil
}

func (idx *Indexer) processBatch(ctx context.Context, from, to uint64) {
    // 构建 filter query
    query := ethereum.FilterQuery{
        FromBlock: new(big.Int).SetUint64(from),
        ToBlock:   new(big.Int).SetUint64(to),
    }

    logs, err := idx.client.FilterLogs(ctx, query)
    if err != nil {
        log.Printf("FilterLogs failed: %v", err)
        return
    }

    // 批量写入数据库 (COPY 协议，比 INSERT 快 10x)
    if len(logs) > 0 {
        idx.bulkInsert(ctx, logs)
    }
}

func (idx *Indexer) bulkInsert(ctx context.Context, logs []types.Log) {
    // 使用 pgx COPY 协议批量写入
    copyFrom := make([][]interface{}, len(logs))
    for i, l := range logs {
        copyFrom[i] = []interface{}{
            l.BlockNumber, l.TxHash.Hex(), l.Address.Hex(),
            l.Topics[0].Hex(), l.Data,
        }
    }

    _, err := idx.db.CopyFrom(
        ctx,
        pgx.Identifier{"chain_events"},
        []string{"block_number", "tx_hash", "contract_address", "topic0", "data"},
        pgx.CopyFromRows(copyFrom),
    )
    if err != nil {
        log.Printf("CopyFrom failed: %v", err)
    }
}
```

## 核心原理

### 自建索引器的并行扫描架构：平衡吞吐与一致性

自建索引器的核心难题不是"扫区块"，而是**在数百万区块中高效地提取、转换、存储事件，同时处理 reorg 和 RPC 限流**。

**第 1 层：分段并行扫描策略**

将区块范围切分为多个 Segment，每个 Worker 独占一段：

```
Worker 0: Block 1,000,000 - 1,500,000
Worker 1: Block 1,500,001 - 2,000,000
Worker 2: Block 2,000,001 - 2,500,000
Worker 3: Block 2,500,001 - 3,000,000
```

关键约束：**数据库写入必须按区块号有序** （小→大），因为下游消费者依赖顺序。可以使用 PostgreSQL 的 `advisory lock` 或排队写入。

**第 2 层：批量写入优化**

单条 INSERT 的延迟主要来自网络往返 + 事务开销。使用 PostgreSQL 的 **COPY 协议**可将 10000 条记录的写入从 5 秒降至 200ms：

| 写入方式 | 1000 条 | 10000 条 | 100000 条 |
|----------|---------|----------|-----------|
| 单条 INSERT | 500ms | 5000ms | 50000ms |
| 批量 INSERT (事务) | 200ms | 500ms | 3000ms |
| COPY 协议 | 30ms | 200ms | 1500ms |

**第 3 层：全链路错误处理**

```mermaid
sequenceDiagram
    participant Scheduler as 调度器
    participant Worker as Worker (Go)
    participant RPC as RPC Provider
    participant Retry as 重试队列
    participant DB as PostgreSQL
    participant Redis as Redis

    Scheduler->>Worker: 分配 Segment (1M-2M)
    
    loop 每批次 1000 块
        Worker->>RPC: eth_getLogs(from=1M, to=1M+1000)
        
        alt RPC 返回成功
            RPC-->>Worker: 500 条日志
            Worker->>Worker: 解析 + ABIDecode
            Worker->>DB: COPY 批量写入
            Worker->>Redis: SET checkpoint:1.01M
        else RPC 限流 (429)
            RPC-->>Worker: 429 Too Many Requests
            Worker->>Retry: 指数退避 2s/4s/8s/16s
            Note over Retry: 最多重试 5 次
            Retry->>Worker: 重试同一批
        else RPC 超时
            RPC--xWorker: timeout
            Worker->>Worker: 减小批次 (1000→500)
            Worker->>Retry: 重试
        end
    end
    
    Note over Worker: 扫完整个 Segment
    Worker->>Scheduler: 报告完成
    Scheduler->>Scheduler: 分配下一个 Segment
```

> 三个关键设计：(1) **Checkpoint 在写入 DB 之后更新**——如果 DB 写入成功但 Checkpoint 没更新，重启后最多重复 scan 一批；(2) **指数退避 + 多 RPC 轮转**处理限流；(3) **upsert 而非 insert**——同一 (txHash, logIndex) 幂等，天然处理 reorg。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 如何保证索引器不丢事件？ | 三层保证：(1) 断点持久化在事件写入之后（Redis/DB 原子更新）；(2) 每批次去重 upsert（txHash + logIndex 唯一键）；(3) 定期 reconciliation 对比链上最新区块与 lastScanned 差距 |
| 并行扫描如何避免数据库死锁？ | 按区块号排序写入（小→大）；使用 Postgres 的 SKIP LOCKED 或 advisory lock；减小批次大小降低事务持续时间 |
| RPC 限流如何优雅降级？ | 指数退避（1s/2s/4s/8s）；多 RPC 轮转（至少 3 个 provider）；backfill 用历史节点（Archive Node），实时监听用轻节点 |
| reorg 处理的最佳实践？ | N 区块延迟确认（ETH 12 块，Polygon 64 块）+ 定期 reconciliation + WebSocket removed 事件；不要相信单区块确认 |
| 数据库写入优化的技巧？ | 批量 upsert（100-500 条/事务）、使用 COPY 协议而非单条 INSERT、分区表按 block_number 范围、定期 VACUUM |
| 自建索引器 vs The Graph？ | 自建：完全可控、无限灵活、延迟 < 1 分钟、但需维护基础设施；The Graph：0 运维、标准 API、但灵活性和延迟受限 |

## 参考资料

- [ethers.js Provider API](https://docs.ethers.org/v6/api/providers/) — `getLogs` / `on` 事件订阅
- [Geth eth_getLogs 文档](https://geth.ethereum.org/docs/interacting-with-geth/rpc/ns-eth) — 以太坊事件日志查询 RPC
- [Ethereum JSON-RPC 规范](https://ethereum.org/en/developers/docs/apis/json-rpc/) — 标准 RPC 接口
- [PostgreSQL COPY 协议](https://www.postgresql.org/docs/current/sql-copy.html) — 批量数据导入优化
- [Envio HyperIndex](https://github.com/enviodev/hyperindex) — 新型链上数据索引框架
- [Subsquid 文档](https://docs.subsquid.io/) — 高性能批量链上数据处理框架
