# Go 后端开发（Gin/Fiber + GORM）

## 背景与痛点

Go 语言在 Web3 后端领域占据核心地位——以太坊客户端（Geth）、Filecoin（Lotus）、绝大多数链下索引器均使用 Go 编写。但 Go 后端开发在实际工程中面临以下痛点：

1. **路由框架选型困惑**：`net/http` 过于底层，Gin/Fiber/Echo 各自哲学不同，选错后迁移成本极高。
2. **数据库操作重复**：裸用 `database/sql` 每张表都要手写 CRUD 和 Scan 映射，字段多了极易出现空指针和类型不匹配。
3. **并发滥用**：Goroutine 极其轻量，开发者容易无节制地 `go func()`，缺乏超时控制和取消传播，导致 Goroutine 泄漏。
4. **链上交互的上下文管理**：每个 RPC 调用都依赖 `context.Context`，一旦遗漏超时设置，一个慢节点就能拖垮整个服务。
5. **错误处理疲劳**：`if err != nil` 遍布代码，缺乏统一错误码和结构化日志。

## 核心模块（含Demo代码）

### Gin 路由与中间件链

```go
// main.go — Gin HTTP 服务启动
package main

import (
    "net/http"
    "time"
    "github.com/gin-gonic/gin"
    "github.com/gin-contrib/cors"
)

func main() {
    r := gin.Default()
    r.Use(cors.Default())
    r.Use(RateLimitMiddleware(100, time.Second)) // 自定义限流

    api := r.Group("/api/v1")
    {
        api.GET("/block/:number", GetBlockByNumber)
        api.POST("/tx", SendTransaction)
    }
    r.Run(":8080")
}
```

Gin 的中间件采用洋葱模型，`c.Next()` 前为前置逻辑，后为后置逻辑（计算耗时、写访问日志）。

### Fiber — 高性能 HTTP 服务

```go
// fiber_server.go
package main

import (
    "github.com/gofiber/fiber/v2"
)

func main() {
    app := fiber.New(fiber.Config{
        Prefork:       true,  // 多进程（利用多核）
        CaseSensitive: true,
        StrictRouting: true,
    })

    app.Get("/pool/:address", func(c *fiber.Ctx) error {
        address := c.Params("address")
        // 查询流动性池
        pool, err := getLiquidityPool(address)
        if err != nil {
            return c.Status(500).JSON(fiber.Map{"error": err.Error()})
        }
        return c.JSON(pool)
    })
    app.Listen(":3000")
}
```

Fiber 基于 fasthttp，零内存分配设计，在 QPS 敏感的场景（如 DEX 价格接口）比 Gin 快约 20-30%。

### GORM — ORM 与链上数据模型

```go
// models/event.go
package models

import (
    "time"
    "gorm.io/gorm"
    "gorm.io/datatypes"
)

type ChainEvent struct {
    ID          uint           `gorm:"primaryKey"`
    BlockNumber uint64         `gorm:"index:idx_block_tx"`
    TxHash      string         `gorm:"index:idx_block_tx;size:66"`
    Address     string         `gorm:"index;size:42"`
    Topic0      string         `gorm:"size:66"`
    Data        datatypes.JSON // JSONB 存储事件参数
    CreatedAt   time.Time
}

func (e *ChainEvent) BeforeCreate(tx *gorm.DB) error {
    if e.Address == "" {
        return fmt.Errorf("contract address required")
    }
    return nil
}
```

关键技巧：
- **联合索引** `idx_block_tx`：按区块号 + 交易哈希查询是最高频场景
- **`datatypes.JSON`**：利用 PostgreSQL JSONB 存储可变事件参数，避免宽表设计
- **`BeforeCreate` Hook**：在插入前做地址格式校验，不依赖上层调用方

### 并发 — Goroutine 与 Context 超时

```go
// rpc_fetcher.go
package fetcher

import (
    "context"
    "sync"
    "time"
    "github.com/ethereum/go-ethereum/ethclient"
)

func FetchMultiChainData(rpcs []string, blockNum uint64) ([]BlockInfo, error) {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel() // 防止 goroutine 泄漏

    var (
        wg      sync.WaitGroup
        mu      sync.Mutex
        results []BlockInfo
        errs    []error
    )

    for _, rpcURL := range rpcs {
        wg.Add(1)
        go func(url string) {
            defer wg.Done()
            client, err := ethclient.DialContext(ctx, url)
            if err != nil {
                mu.Lock()
                errs = append(errs, err)
                mu.Unlock()
                return
            }
            defer client.Close()

            block, err := client.BlockByNumber(ctx, big.NewInt(int64(blockNum)))
            mu.Lock()
            if err != nil {
                errs = append(errs, err)
            } else {
                results = append(results, BlockInfo{URL: url, Data: block})
            }
            mu.Unlock()
        }(rpcURL)
    }
    wg.Wait()
    return results, nil
}
```

**并发安全要点**：
- `context.WithTimeout` 硬死线避免慢节点阻塞
- `defer cancel()` 防止 Context 泄漏
- `sync.Mutex` 保护共享切片并发写入
- `WaitGroup` 确保所有 Goroutine 完成后才返回

## 核心原理

### GMP 调度模型：Go 高并发的基石

Go 的并发能力不是靠"轻量级线程"这一句话能概括的。其内核是 **GMP 调度模型**：

**第 1 层：GMP 三元组**

- **G (Goroutine)**：用户态的轻量级执行单元，初始栈仅 2KB（OS 线程固定 2MB），按需增长
- **M (Machine)**：操作系统线程，Go runtime 最多创建 10000 个 M，但同一时刻只有 `GOMAXPROCS` 个 M 在执行
- **P (Processor)**：逻辑处理器，数量 = `GOMAXPROCS`（默认 CPU 核数）。每个 P 维护一个本地 G 队列（长度 256）

**第 2 层：Work-Stealing 负载均衡**

当某个 P 的本地队列为空，它会从全局队列或**随机选中**另一个 P 的本地队列偷取一半 G。这是 Go 能在线程数远小于 Goroutine 数时保持高效的核心——无需内核态线程切换，几乎零系统调用。

**第 3 层：网络轮询器 (Netpoller)**

```mermaid
graph TD
    subgraph 调度循环
    M1[M: OS Thread 1] --- P1[P: Processor 1]
    M2[M: OS Thread 2] --- P2[P: Processor 2]
    end
    
    P1 --> G1[G1: Running]
    P1 --> G2[G2: Local Queue]
    P2 --> G3[G3: Running]
    
    G1 -->|"I/O 阻塞 (net.Conn.Read)"| NP[Netpoller<br/>epoll/kqueue]
    NP -->|"fd ready"| GQ[Global G Queue]
    GQ -->|"steal"| P1
    GQ -->|"steal"| P2
    
    G2 -.->|"syscall 阻塞"| M3[M: New Thread<br/>接管 P1]
    
    style NP fill:#4ade80,color:#000
    style GQ fill:#facc15,color:#000
```

> 关键：**同步阻塞 I/O 不占用 M** —— `net.Conn.Read()` 内部将 fd 注册到 epoll，G 被 park 到 Netpoller，M 立即取下一个 G 执行。这是 Go 的 "同步写法、异步执行" 魔法。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Gin vs Fiber 怎么选？ | Gin 生态成熟、文档丰富，适合团队协作；Fiber 性能更高但不兼容 `net/http` 中间件，适合延迟敏感型场景（高频交易接口） |
| GORM 的 N+1 问题如何避免？ | 使用 `Preload("Orders")` 或 `Joins("JOIN orders ON ...")`，提前加载关联数据；生产环境建议用 DataLoader 模式批量查询后内存组装 |
| Goroutine 泄漏如何排查？ | `runtime.NumGoroutine()` 监控协程数，`pprof` 分析 goroutine profile；常见原因：channel 无人读、context 未 cancel、锁未释放 |
| GORM 事务如何处理？ | `db.Transaction(func(tx *gorm.DB) error { ... })` 自动回滚；手动模式用 `tx := db.Begin()` + `tx.Rollback()`/`tx.Commit()`；跨 RPC + DB 的分布式事务需用 Saga 模式 |
| Go 的零值陷阱在 Web3 场景？ | `big.Int` 的零值是可用的（0），但 `*big.Int` 的零值是 nil——用 `new(big.Int)` 或 `big.NewInt(0)` 初始化 |
| 如何实现优雅关闭？ | `signal.Notify` 监听 SIGTERM → `http.Server.Shutdown(ctx)` 排空现有请求 → 关闭 DB/RPC 连接池 |

## 参考资料

- [Go 官方文档](https://go.dev/doc/) — Go 语言标准库与工具链完整参考
- [Effective Go](https://go.dev/doc/effective_go) — Go 语言惯用法与最佳实践
- [Gin Web Framework](https://gin-gonic.com/docs/) — 高性能 HTTP Web 框架
- [GORM 文档](https://gorm.io/docs/) — Go 语言 ORM，支持 PostgreSQL/MySQL
- [go-ethereum (geth)](https://pkg.go.dev/github.com/ethereum/go-ethereum) — 以太坊 Go 客户端，ethclient RPC 交互
- [Go 调度器源码](https://go.dev/src/runtime/proc.go) — GMP 调度模型源码级参考
