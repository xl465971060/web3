# Rust 后端（Actix-web / Axum + SQLx）

## 背景与痛点

Rust 在 Web3 基础设施层占据不可替代的位置：以太坊 Reth 客户端、Sui 节点、Solana 验证者均用 Rust 编写。将 Rust 用于 Web3 后端面临以下痛点：

1. **学习曲线陡峭**：所有权、生命周期、async/await 模型与 GC 语言完全不同，新人上手至少需要 4-6 周。
2. **异步运行时选择**：tokio vs async-std vs smol，生态绑定后难以切换；actix-web 自建运行时，与 tokio 生态库的兼容需要适配层。
3. **数据库操作繁琐**：裸写 SQL 容易拼接错误；Diesel ORM 编译慢、错误信息难以理解；sqlx 需要编译期连接数据库做查询校验。
4. **错误类型爆炸**：每个库定义自己的 Error 类型，不统一处理会变成 `Box<dyn Error>` 一把梭，失去类型安全。
5. **编译时间**：中型项目 clean build 需要 3-10 分钟，迭代效率低于 Go/TS。

## 核心模块（含Demo代码）

### Actix-web — 基于 Actor 模型的 HTTP 框架

```rust
// main.rs
use actix_web::{web, App, HttpServer, HttpResponse, middleware};
use sqlx::PgPool;
use std::sync::Arc;

struct AppState {
    db: PgPool,
    rpc_client: Arc<ethers::providers::Provider<ethers::providers::Http>>,
}

#[actix_web::get("/block/{number}")]
async fn get_block(
    path: web::Path<u64>,
    state: web::Data<AppState>,
) -> HttpResponse {
    let block_num = path.into_inner();
    match state.rpc_client
        .get_block(block_num.into())
        .await
    {
        Ok(Some(block)) => HttpResponse::Ok().json(block),
        Ok(None) => HttpResponse::NotFound().body("Block not found"),
        Err(e) => HttpResponse::InternalServerError().body(e.to_string()),
    }
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    let pool = PgPool::connect(&std::env::var("DATABASE_URL").unwrap()).await.unwrap();
    let state = web::Data::new(AppState {
        db: pool.clone(),
        rpc_client: Arc::new(ethers::providers::Provider::try_from(
            std::env::var("RPC_URL").unwrap()
        ).unwrap()),
    });

    HttpServer::new(move || {
        App::new()
            .app_data(state.clone())
            .service(get_block)
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

`web::Data<AppState>` 是 Arc 的包装，actix 保证线程安全的共享状态访问，无需手动管理锁。

### Axum — 基于 Tower 的现代框架

```rust
// axum_server.rs
use axum::{
    Router,
    extract::{Path, State, Query},
    routing::get,
    http::StatusCode,
    Json,
};
use serde::Deserialize;
use std::sync::Arc;

#[derive(Clone)]
struct AppState {
    db: sqlx::PgPool,
}

#[derive(Deserialize)]
struct BlockQuery {
    chain_id: Option<u64>,
}

async fn get_tx_by_hash(
    State(state): State<Arc<AppState>>,
    Path(tx_hash): Path<String>,
    Query(params): Query<BlockQuery>,
) -> Result<Json<Transaction>, StatusCode> {
    let tx = sqlx::query_as!(
        Transaction,
        "SELECT hash, from_addr, to_addr, value, block_number FROM transactions WHERE hash = $1",
        tx_hash,
    )
    .fetch_optional(&state.db)
    .await
    .map_err(|_| StatusCode::INTERNAL_SERVER_ERROR)?
    .ok_or(StatusCode::NOT_FOUND)?;

    Ok(Json(tx))
}

#[tokio::main]
async fn main() {
    let pool = PgPool::connect(&std::env::var("DATABASE_URL").unwrap()).await.unwrap();
    let state = Arc::new(AppState { db: pool });

    let app = Router::new()
        .route("/tx/:hash", get(get_tx_by_hash))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

Axum 的优势：完全融入 tokio 生态，Tower 中间件（限流、超时、重试）可直接复用，类型安全的 Extractors。

### SQLx — 编译期 SQL 校验

```rust
// sqlx 的 query! 宏在编译期连接数据库校验 SQL
// 如果 EVENTS 表不存在或列名拼错，编译直接报错
#[derive(sqlx::FromRow, Debug, serde::Serialize)]
struct ChainEvent {
    block_number: i64,
    tx_hash: String,
    contract_address: String,
    event_name: String,
    log_index: i32,
}

async fn fetch_events(
    pool: &PgPool,
    contract: &str,
    from_block: i64,
) -> Result<Vec<ChainEvent>, sqlx::Error> {
    sqlx::query_as!(
        ChainEvent,
        r#"
        SELECT block_number, tx_hash, contract_address, event_name, log_index
        FROM events
        WHERE contract_address = $1 AND block_number >= $2
        ORDER BY block_number ASC
        LIMIT 1000
        "#,
        contract,
        from_block,
    )
    .fetch_all(pool)
    .await
}
```

**SQLx 的零成本抽象**：编译期校验 SQL 语法和列类型，运行时只做参数绑定，性能接近裸 `libpq`。

### 异步并发 — tokio::join! 与 try_join!

```rust
use tokio::time::{timeout, Duration};
use futures::future::try_join_all;

async fn batch_fetch(rpc_urls: &[String], block_num: u64) -> Vec<Result<Block, String>> {
    let fetches: Vec<_> = rpc_urls.iter().map(|url| {
        let url = url.clone();
        async move {
            timeout(
                Duration::from_secs(3),
                fetch_block_from_rpc(&url, block_num),
            )
            .await
            .map_err(|_| format!("timeout: {}", url))?
            .map_err(|e| format!("rpc error: {}", e))
        }
    }).collect();

    try_join_all(fetches).await.into_iter().collect()
}
```

`try_join_all` 并发执行所有 future，任何一个失败不会中断其他（外层 map_err 先吞掉错误），3 秒硬超时防止慢节点拖慢整体。

### 错误处理 — thiserror + 统一错误类型

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("RPC error: {0}")]
    Rpc(String),
    #[error("Database error: {0}")]
    Db(#[from] sqlx::Error),
    #[error("Invalid address: {0}")]
    InvalidAddress(String),
    #[error("Not found: {0}")]
    NotFound(String),
}

impl actix_web::ResponseError for AppError {
    fn status_code(&self) -> StatusCode {
        match self {
            AppError::NotFound(_) => StatusCode::NOT_FOUND,
            AppError::InvalidAddress(_) => StatusCode::BAD_REQUEST,
            _ => StatusCode::INTERNAL_SERVER_ERROR,
        }
    }
}
```

`#[from]` 宏自动实现 `From<sqlx::Error>`，用 `?` 直接传播，actix 的 `ResponseError` trait 映射 HTTP 状态码。

## 核心原理

### Rust 所有权系统：零成本抽象的基石

Rust 在 Web3 后端（如 Reth）中比 Go 快 10x 的同步速度，核心来自**所有权系统 + 零拷贝解析**：

**第 1 层：所有权三法则**

1. Rust 中每个值有且只有一个所有者（owner）
2. 同一时刻只能有一个可变引用（`&mut`）或任意多个不可变引用（`&`）
3. 引用必须始终有效（生命周期检查）

这些法则在**编译期**由 Borrow Checker 强制执行，运行时零开销。这意味着 Rust 程序不需要 GC 暂停，也不需要开发者手动 `free`。

**第 2 层：tokio 异步运行时**

Rust 没有内置的异步运行时。tokio 提供了与 Go 类似的 M:N 调度——少量 OS 线程驱动大量异步任务。但有本质区别：Go 的 Goroutine 是抢占式调度（基于信号的抢占），tokio 的 task 是**协作式调度**——必须在 `.await` 点让出执行权，一个不 yield 的 CPU 密集 task 会饿死同一线程上的其他 task。

**第 3 层：零拷贝与生命周期**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Server as actix-web / axum
    participant Parser as serde / 自定义 parser
    participant DB as sqlx / Postgres

    Client->>Server: HTTP JSON Request
    Note over Server: &[u8] 指向原始字节缓冲区
    Server->>Parser: 零拷贝反序列化 (borrow from &[u8])
    Note over Parser: 不分配新 String/新的 Vec<br/>直接引用原始数据
    Parser-->>Server: Deserialized<'de> struct
    Server->>DB: sqlx::query_as!() 编译期校验 SQL
    Note over DB: query_as! 在编译时连接数据库<br/>验证 SQL 语法和返回列
    DB-->>Server: 类型安全的 Row
    Server-->>Client: JSON Response
```

> 核心：`serde` 的 `Deserialize<'de>` 生命周期参数允许反序列化结果借用输入缓冲区的数据，避免额外分配。这在解析大型 ABI JSON 时效果显著——Go 的 GC 需要追踪大量逃逸到堆上的临时对象，Rust 则全部在栈上或直接引用原始 buffer。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| actix-web vs axum 如何选择？ | actix-web 单进程性能极限更高（自建 Actor 运行时），但生态割裂；axum 融入 tokio 生态，适合需要集成 Redis/gRPC/ethers 的项目 |
| Rust async 的生命周期陷阱？ | `async fn` 返回的 Future 借用了所有入参的生命周期，`tokio::spawn` 要求 `'static`，跨线程传递数据需用 `Arc` 或 `.clone()` |
| sqlx 的 `query!` vs `query_as!`？ | `query!` 返回匿名结构体，`query_as!` 要求目标结构体实现 `FromRow`；生产环境统一用 `query_as!` 便于复用 |
| 如何降低 Rust 编译时间？ | 使用 `cargo chef` 缓存依赖层，workspace 拆分 crate，开发期用 `opt-level = 0`，CI 用 sccache 缓存 |
| Rust 在 Web3 场景的内存优势？ | 与 Go 对比：解析大型 ABI JSON 时 Rust 不产生 GC 暂停，Reth 的同步速度比 Geth 快 10x 部分归功于零拷贝解析 |

## 参考资料

- [Rust 官方教程](https://doc.rust-lang.org/book/) — The Rust Programming Language，所有权与生命周期
- [Tokio 异步运行时](https://docs.rs/tokio/latest/tokio/) — Rust 异步运行时，epoll/kqueue 驱动
- [Axum Web 框架](https://docs.rs/axum/latest/axum/) — 基于 Tokio 的模块化 Web 框架
- [sqlx 异步 SQL](https://docs.rs/sqlx/latest/sqlx/) — 编译时检查的异步 SQL 工具包
- [Serde 序列化](https://docs.rs/serde/latest/serde/) — Rust 零成本序列化/反序列化框架
- [ethers-rs](https://docs.rs/ethers/latest/ethers/) — Rust 以太坊库，ABI 编解码与 Provider
- [Reth 执行客户端](https://github.com/paradigmxyz/reth) — Rust 实现的以太坊执行层客户端
