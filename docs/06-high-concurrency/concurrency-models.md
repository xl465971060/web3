# 并发模型对比（Goroutine / Tokio / EventLoop）

## 背景与痛点

Web3 后端天生的 I/O 密集型特征（N 个 RPC 调用、M 个数据库查询）使并发模型的选择直接影响吞吐和延迟。常见痛点：

1. **线程模型混用**：在 Node.js 单线程中放 CPU 密集任务（如 secp256k1 签名验证），阻塞整个 Event Loop。
2. **Goroutine 泄漏**：Go 的 Goroutine 太轻量，开发者随意 `go func()` 而不关心退出条件，生产环境内存持续增长。
3. **Rust async 地狱**：`Pin<Box<dyn Future>>`、Send + 'static 约束、`async fn` 中无法使用 trait object——编译错误比业务逻辑还多。
4. **公平调度缺失**：单线程 Event Loop 中一个长任务阻塞键盘敲击 3 秒，Node.js 的 `setImmediate` 和 Go 的抢占式调度差异巨大。
5. **跨语言选型困难**：Go 简单但 GC 暂停抖，Rust 性能极致但门槛高，Node.js 生态丰富但单线程受限。

## 核心模块（含Demo代码）

### Node.js Event Loop — 单线程 + 异步非阻塞

```javascript
// event-loop.js — Node.js 并发模型演示
const { execSync } = require('child_process');

// ❌ 错误：CPU 密集任务阻塞 Event Loop
function verifySignaturesSync(signatures) {
  return signatures.map(sig => {
    // secp256k1 签名恢复是 CPU 密集操作
    return ethers.utils.recoverAddress(sig.message, sig.signature);
  });
}

// ✅ 正确：用 Worker Threads 分流
const { Worker } = require('worker_threads');

function verifySignaturesAsync(signatures) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(`
      const { parentPort } = require('worker_threads');
      const { ethers } = require('ethers');

      parentPort.on('message', (sigs) => {
        const results = sigs.map(s => ({
          id: s.id,
          address: ethers.utils.recoverAddress(s.message, s.signature)
        }));
        parentPort.postMessage(results);
      });
    `, { eval: true });

    worker.on('message', resolve);
    worker.on('error', reject);
    worker.postMessage(signatures);
  });
}

// ✅ I/O 操作使用原生的 Promise 并发
async function fetchMultiChainData(rpcUrls, blockNum) {
  const results = await Promise.allSettled(
    rpcUrls.map(url =>
      fetch(`${url}`, {
        method: 'POST',
        body: JSON.stringify({
          jsonrpc: '2.0',
          method: 'eth_getBlockByNumber',
          params: ['0x' + blockNum.toString(16), false],
          id: 1,
        }),
        signal: AbortSignal.timeout(3000), // 3 秒超时
      })
    )
  );
  return results
    .filter(r => r.status === 'fulfilled')
    .map(r => r.value);
}

// Node.js Event Loop 阶段顺序：
// timers → pending callbacks → idle/prepare → poll → check → close callbacks
// setImmediate (check 阶段) vs setTimeout(fn, 0) (timers 阶段)
// process.nextTick() 在每个阶段之间执行，优先于所有微任务
```

### Go Goroutine — M:N 调度器

```go
// goroutine-pool.go
package main

import (
    "context"
    "sync"
    "time"
    "golang.org/x/sync/semaphore"
)

// ❌ 错误：无限制创建 Goroutine
func badFetch(rpcUrls []string) {
    for _, url := range rpcUrls {
        go func(u string) { // 可能创建 10000+ goroutine
            fetchBlock(u)
        }(url)
    }
}

// ✅ 正确：信号量控制并发数
func goodFetch(rpcUrls []string) []Block {
    sem := semaphore.NewWeighted(20) // 最多 20 个并发
    ctx := context.Background()
    var (
        wg      sync.WaitGroup
        mu      sync.Mutex
        results []Block
    )

    for _, url := range rpcUrls {
        wg.Add(1)
        go func(u string) {
            defer wg.Done()

            // 获取信号量（阻塞直到有槽位）
            if err := sem.Acquire(ctx, 1); err != nil {
                return
            }
            defer sem.Release(1)

            block, err := fetchBlock(u)
            if err == nil {
                mu.Lock()
                results = append(results, block)
                mu.Unlock()
            }
        }(url)
    }
    wg.Wait()
    return results
}

// ✅ 使用 channel 控制并发（适合流式处理）
func workerPool(rpcUrls []string, concurrency int) []Block {
    urlChan := make(chan string, len(rpcUrls))
    resultChan := make(chan Block, len(rpcUrls))

    // 启动固定数量 worker
    for i := 0; i < concurrency; i++ {
        go func() {
            for url := range urlChan {
                block, err := fetchBlock(url)
                if err == nil {
                    resultChan <- block
                }
            }
        }()
    }

    // 投喂任务
    for _, url := range rpcUrls {
        urlChan <- url
    }
    close(urlChan)

    // 收集结果
    var results []Block
    for i := 0; i < len(rpcUrls); i++ {
        select {
        case block := <-resultChan:
            results = append(results, block)
        case <-time.After(3 * time.Second):
            continue // 超时跳过
        }
    }
    return results
}

// ✅ Go 1.22+ runtime：支持抢占式调度
// 之前是协作式调度（函数调用边界），1.22 后基于信号的抢占
// 循环中不再阻塞 GC 和调度器
```

### Rust Tokio — 异步运行时

```rust
// tokio-concurrent.rs
use tokio::sync::Semaphore;
use std::sync::Arc;
use futures::future::join_all;

// ✅ Tokio 信号量控制并发
async fn fetch_blocks_limited(
    rpc_urls: &[String],
    max_concurrent: usize,
) -> Vec<Result<Block, Error>> {
    let semaphore = Arc::new(Semaphore::new(max_concurrent));
    let client = Arc::new(reqwest::Client::new());

    let futures: Vec<_> = rpc_urls.iter().map(|url| {
        let permit = semaphore.clone().acquire_owned();
        let client = client.clone();
        let url = url.clone();

        async move {
            let _permit = permit.await.unwrap(); // 获取槽位
            fetch_block(&client, &url).await
        }
    }).collect();

    join_all(futures).await
}

// ✅ tokio::spawn 要求 Future: Send + 'static
// 跨线程传递数据需用 Arc，而非普通引用
async fn spawn_tasks(data: Arc<Vec<String>>) {
    let mut handles = vec![];

    for chunk in data.chunks(10) {
        let chunk = chunk.to_vec();
        let handle = tokio::spawn(async move {
            // chunk 通过 move 获取所有权，满足 'static
            process_chunk(chunk).await
        });
        handles.push(handle);
    }

    for handle in handles {
        let _ = handle.await;
    }
}

// ✅ Stream 流式处理：控制背压
use tokio_stream::StreamExt;

async fn stream_blocks(rpc_url: &str, from: u64, to: u64) {
    let stream = async_stream::stream! {
        for block_num in from..=to {
            let block = fetch_block(rpc_url, block_num).await;
            yield block;
        }
    };

    // buffer_unordered：并发处理但保序输出
    tokio::pin!(stream);
    while let Some(block) = stream
        .buffer_unordered(5) // 最多 5 个并发
        .next()
        .await
    {
        if let Ok(block) = block {
            process_block(block).await;
        }
    }
}
```

### Benchmark 对比 — 三者在同一场景下的表现

```go
// benchmark_test.go
func BenchmarkGoroutineRPC(b *testing.B) {
    urls := generateRPCUrls(100) // 100 个 RPC 端点
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        fetchBlocksConcurrent(urls)
    }
}
```

```rust
// benchmark.rs
#[tokio::test]
async fn bench_tokio_rpc() {
    let urls = generate_rpc_urls(100);
    let start = Instant::now();
    let results = fetch_blocks_limited(&urls, 20).await;
    let duration = start.elapsed();
    println!("Tokio: {:?} for {} blocks", duration, results.len());
}
```

```javascript
// benchmark.mjs
async function benchmarkNode() {
    const urls = generateRPCUrls(100);
    console.time('Node.js');
    const results = await fetchAll(urls, 20);
    console.timeEnd('Node.js');
    console.log(`${results.length} blocks fetched`);
}
```

**典型性能对比（100 个 RPC 请求，并发度 20）**：

| 指标 | Go (goroutine) | Rust (tokio) | Node.js (Promise.all) |
|------|---------------|-------------|----------------------|
| 内存占用 | ~10MB | ~8MB | ~45MB |
| P50 延迟 | 120ms | 110ms | 130ms |
| P99 延迟 | 280ms | 250ms | 320ms |
| GC 暂停 | ~1ms avg | 0 (无 GC) | ~2ms avg |
| 代码量 | 少 | 多 | 少 |
| 学习曲线 | 2 周 | 6 周 | 2 周 |

## 核心原理

### Node.js Event Loop：单线程异步的核心机制

Node.js 的"单线程高并发"不是魔法，其核心是 **libuv 事件循环 + 操作系统级异步 I/O**。

**第 1 层：事件循环六阶段**

libuv 的事件循环有 6 个阶段，每个阶段有一个 FIFO 回调队列：

1. **timers**：执行 `setTimeout` / `setInterval` 的回调
2. **pending callbacks**：执行延迟到下一轮的 I/O 回调（如 TCP 错误）
3. **idle, prepare**：内部使用
4. **poll**：检索新的 I/O 事件，执行 I/O 回调（除了 close/定时器/setImmediate）。如果 poll 队列为空且没有 `setImmediate`，会在此阻塞等待
5. **check**：执行 `setImmediate` 回调
6. **close callbacks**：执行 close 事件回调（如 `socket.on('close')`）

关键点：`process.nextTick` 和 `Promise` 的 microtask 在**每个阶段之间**执行，优先级高于 macrotask。

**第 2 层：Worker Threads 与主线程的关系**

```mermaid
sequenceDiagram
    participant Main as 主线程 (Event Loop)
    participant WT as Worker Thread
    participant CPU as CPU 密集任务

    Main->>WT: new Worker('parse-large-abi.js')
    Note over WT: 独立的 V8 隔离实例<br/>独立的 Event Loop
    
    WT->>CPU: 解析 50MB ABI JSON
    Note over CPU: 此操作不阻塞主线程
    
    Main->>Main: 继续处理 HTTP 请求
    
    CPU-->>WT: 解析完成
    WT->>WT: postMessage(result)
    WT-->>Main: 'message' 事件触发
    Note over Main: message 回调在 poll 阶段执行
    
    Main->>Main: 返回结果给客户端
```

> Worker Thread 是独立的 V8 隔离实例，有自己的堆和 Event Loop。与主线程通过 `postMessage` + `SharedArrayBuffer` 通信——不是数据拷贝，而是所有权转移。

**第 3 层：异步并发模型对比**

```
Node.js:  [Main Thread (Event Loop)] + [Worker Threads (CPU heavy)]
Go:       [M P G 调度] 自动多核利用
Rust:     [tokio 协作调度] 多线程 work-stealing
```

> Node.js 的 `crypto.pbkdf2` 内部使用 libuv 线程池（默认 4 线程）执行 CPU 密集型操作——主线程完全不参与计算，这是"异步"的真正含义。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Go 的 GMP 调度模型？ | G (Goroutine)、M (Machine/OS Thread)、P (Processor/逻辑处理器)；P 的数量 = GOMAXPROCS；每个 P 有一个本地 G 队列，M 绑定 P 执行 G，work-stealing 平衡负载 |
| Node.js Event Loop 阻塞如何排查？ | `process.hrtime()` 测量同步耗时；`clinic doctor` 生成火焰图；`--prof` + `--trace-event-categories` 追查 CPU profile |
| Rust 的 async 为什么需要 Pin？ | `async fn` 生成的 Future 可能自引用（self-referential），编译器生成的匿名结构体包含指向自身字段的指针；`Pin` 保证内存地址不变，防止 move 后指针悬垂 |
| 如何选择并发模型？ | I/O 密集型用 async（Go/Node.js/Rust tokio），CPU 密集型用 OS 线程池（Rust rayon/Go Worker Pool）；混合场景用混合模型（Node.js Worker Threads、Go 的 runtime 抢占） |
| 为什么 Rust 的 async trait 很难？ | `async fn` 在 trait 中返回 `impl Future` 是未定大小类型，需要 `async_trait` 宏做 Boxing 或等待 TAIT（Type Alias Impl Trait）稳定 |
| 信号量 vs Channel 控制并发？ | 信号量适合"限制并发数"（固定容量池），Channel 适合"生产者-消费者"流式处理；需要顺序保证时 Channel > 信号量 |

## 参考资料

- [Go 调度器源码 — proc.go](https://go.dev/src/runtime/proc.go) — GMP 调度模型源码级参考
- [Node.js Event Loop 指南](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) — Event Loop 各阶段详解
- [Tokio 异步教程](https://tokio.rs/tokio/tutorial) — Rust 异步运行时核心概念
- [Go Concurrency Patterns](https://go.dev/blog/pipelines) — Go 并发模式：Pipeline 与 Context
- [Rayon 并行计算](https://docs.rs/rayon/latest/rayon/) — Rust 数据并行库，工作窃取调度
- [Node.js Worker Threads](https://nodejs.org/api/worker_threads.html) — Node.js 多线程并行处理
