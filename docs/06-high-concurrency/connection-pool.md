# 连接池（PgBouncer / HikariCP）

## 背景与痛点

数据库连接是 Web3 后端最昂贵的资源之一——每个连接消耗 2-10MB 内存、TCP 三次握手 + SSL 协商 + PostgreSQL 进程 fork。连接池设计的常见问题：

1. **连接数计算错误**：`pool_size = 核心数 * 2 + 磁盘数` 这个公式来自旋转磁盘时代，NVMe SSD 的 effective_spindle_count 接近 1，公式失效。
2. **连接泄漏**：事务中执行 RPC 调用（3 秒超时），连接一直被占用，其他请求排队——最终连接池耗尽。
3. **事务模式的误解**：PgBouncer 的 `transaction` 模式会丢弃 `SET` 和 `PREPARE` 语句——依赖会话级状态的查询突然失效。
4. **连接风暴**：K8s 中所有 Pod 同时启动，每个初始化 20 个连接——100 个 Pod = 2000 个连接直接打爆数据库。
5. **读写分离的连接池**：主库连接池用于写入，只读副本连接池用于查询——两者超时和池大小配置应不同。

## 核心模块（含Demo代码）

### PgBouncer — 连接池中间件

```text
# pgbouncer.ini — 生产环境配置
[databases]
# 数据库别名 = 连接字符串
web3_main = host=pg-master.internal port=5432 dbname=web3
web3_read = host=pg-replica.internal port=5432 dbname=web3

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

;; === 连接池核心配置 ===

# 事务模式：连接在事务结束时归还池
# 优点：高复用率，支持更多客户端
# 缺点：不支持 PREPARE/SET/LISTEN/NOTIFY
pool_mode = transaction

# 每个数据库的最大连接数（到 PostgreSQL 的实际连接）
# 不要超过 PostgreSQL max_connections 的 25%
default_pool_size = 25

# 预留连接：池满时的额外连接（用于紧急情况）
reserve_pool_size = 5
reserve_pool_timeout = 3  # 等待预留连接的秒数

# 客户端最大连接数（应用程序到 PgBouncer）
max_client_conn = 500

# 客户端空闲超时（秒）
client_idle_timeout = 600

# 服务端连接生命周期
server_lifetime = 3600  # 1 小时后回收连接
server_idle_timeout = 600  # 10 分钟空闲回收
server_connect_timeout = 5  # 连接 PostgreSQL 超时（秒）

# 查询超时
query_timeout = 30  # 单条查询 30 秒超时
query_wait_timeout = 10  # 排队等待连接的最大时间

# 日志
log_connections = 1
log_disconnections = 1

;; === 按数据库粒度覆盖 ===
[web3_main]
pool_size = 20
reserve_pool_size = 3

[web3_read]
pool_size = 40  # 只读副本可以开更多连接（查询为主）
reserve_pool_size = 5
```

### HikariCP — Java 高性能连接池

```java
// HikariCP 配置
@Configuration
public class DataSourceConfig {

    @Bean
    @Primary
    public DataSource masterDataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://pg-master.internal:5432/web3");
        config.setUsername("app");
        config.setPassword("${DB_PASSWORD}");

        // === 核心池配置 ===
        config.setMaximumPoolSize(20);  // 最大连接数
        config.setMinimumIdle(10);      // 保持空闲连接数（加速预热）
        config.setIdleTimeout(600000);  // 空闲连接回收（10 分钟）
        config.setMaxLifetime(1800000); // 连接最大寿命（30 分钟）
        config.setConnectionTimeout(5000); // 等待连接超时（5 秒）

        // === 性能优化 ===
        config.setConnectionTestQuery("SELECT 1"); // 连接活性检查
        config.setValidationTimeout(3000); // 验证超时

        // === 连接泄漏检测 ===
        config.setLeakDetectionThreshold(10000); // 10 秒未归还视为泄漏

        return new HikariDataSource(config);
    }

    @Bean
    public DataSource readOnlyDataSource() {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://pg-replica.internal:5432/web3");
        config.setMaximumPoolSize(40); // 读库连接更多
        config.setReadOnly(true);
        // ... 其他配置同上
        return new HikariDataSource(config);
    }
}
```

### 连接数计算公式

```text
连接数 = (核心数 * 2) + effective_spindle_count

传统 HDD: effective_spindle_count ≈ 磁盘数量
NVMe SSD:  effective_spindle_count ≈ 1
→ 8 核 NVMe 服务器: (8 * 2) + 1 = 17 连接

实际修正：
  - 连接使用率通常 50-70%，所以实际 pool_size = 公式值 * 1.5
  - 共用一个 PgBouncer 的 N 个服务：每个服务 pool_size = 公式值 / N
  - 最终值通过压测调优：逐步增加连接数 → 观察 TPS 拐点
```

### 连接泄漏检测与防护

```java
// HikariCP 连接泄漏检测 + 应用层防护
@Component
public class ConnectionLeakGuard {

    // 1. HikariCP 自动检测（leakDetectionThreshold）
    // 日志输出: "Connection leak detection triggered for conn..."

    // 2. 应用层 AOP 防护
    @Around("@annotation(Transactional)")
    public Object guardTransaction(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            long duration = System.currentTimeMillis() - start;
            if (duration > 5000) { // 事务超过 5 秒
                log.warn("Long transaction detected: {} {}ms",
                    pjp.getSignature(), duration);
            }
        }
    }

    // 3. 应用中不应在事务内调用外部服务
    // ❌ 错误写法
    @Transactional
    public void processBlock(long blockNum) {
        Block block = rpcClient.getBlock(blockNum); // RPC 调用 3 秒
        blockRepository.save(block);                 // 连接被占用 3+ 秒
    }

    // ✅ 正确写法
    public void processBlock(long blockNum) {
        Block block = rpcClient.getBlock(blockNum); // 先获取数据
        transactionalSave(block);                    // 单独事务写入
    }

    @Transactional
    private void transactionalSave(Block block) {
        blockRepository.save(block); // 连接占用 < 100ms
    }
}
```

### Node.js 连接池（node-postgres + pg-pool）

```typescript
// pg-pool.ts
import { Pool, PoolConfig } from 'pg';
import { createHook } from 'async_hooks';

const poolConfig: PoolConfig = {
  host: 'pgbouncer',          // 连接到 PgBouncer 而非直接 PG
  port: 6432,
  database: 'web3',
  user: 'app',
  password: process.env.DB_PASSWORD,
  max: 20,                    // 应用层连接数
  idleTimeoutMillis: 30000,   // 30s 空闲回收
  connectionTimeoutMillis: 5000,
  // PgBouncer transaction 模式下禁用 prepared statements
  statement_timeout: 10000,
};

const pool = new Pool(poolConfig);

// 连接池事件监控
pool.on('connect', (client) => {
  console.log('New connection established');
});
pool.on('acquire', (client) => {
  console.log('Connection acquired from pool');
});
pool.on('remove', (client) => {
  console.log('Connection removed from pool');
});
pool.on('error', (err, client) => {
  console.error('Unexpected error on idle client', err);
});

// 连接泄漏检测
const connections = new Map<number, { stack: string; time: number }>();
createHook({
  init(asyncId, type) {
    if (type === 'TCPSERVERWRAP') {
      connections.set(asyncId, {
        stack: new Error().stack!,
        time: Date.now(),
      });
    }
  },
}).enable();

setInterval(() => {
  const now = Date.now();
  const { totalCount, idleCount, waitingCount } = pool;
  console.log(`Pool: total=${totalCount} idle=${idleCount} waiting=${waitingCount}`);

  // 告警：等待请求过多
  if (waitingCount > totalCount * 2) {
    console.error('CRITICAL: Too many requests waiting for connections');
  }
}, 10000);
```

### Go 连接池（pgxpool）

```go
// pgxpool.go
package main

import (
    "context"
    "github.com/jackc/pgx/v5/pgxpool"
)

func createPool() (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig(
        "postgres://app:pass@pgbouncer:6432/web3?sslmode=disable",
    )
    if err != nil {
        return nil, err
    }

    // 连接池配置
    config.MaxConns = 20                // 最大连接数
    config.MinConns = 5                 // 最小空闲连接
    config.MaxConnLifetime = 30 * time.Minute  // 连接最大寿命
    config.MaxConnIdleTime = 5 * time.Minute   // 空闲连接回收
    config.HealthCheckPeriod = 1 * time.Minute  // 健康检查间隔

    // 连接获取超时
    config.ConnConfig.ConnectTimeout = 5 * time.Second

    pool, err := pgxpool.NewWithConfig(context.Background(), config)
    if err != nil {
        return nil, err
    }

    // 启动时预热连接池
    if err := pool.Ping(context.Background()); err != nil {
        return nil, err
    }

    // 定期输出池状态
    go func() {
        ticker := time.NewTicker(30 * time.Second)
        for range ticker.C {
            stats := pool.Stat()
            log.Printf("Pool: total=%d idle=%d acquired=%d max=%d",
                stats.TotalConns(),
                stats.IdleConns(),
                stats.AcquiredConns(),
                stats.MaxConns(),
            )
        }
    }()

    return pool, nil
}
```

## 核心原理

### 连接池的有限状态机与资源管理

连接池的核心是一个**资源池有限状态机**——每个连接在 idle / active / evict / invalid 状态间转换。

**第 1 层：连接生命周期**

1. **创建**：TCP 三次握手 + DB 认证（耗时 5-50ms）。连接池将创建成本平摊到多次复用中。
2. **借用**：从 idle 队列取出，标记为 active，设置 `lastBorrowTime`
3. **归还**：标记为 idle，放回队列。如果 idle 数超过 `maxIdle`，关闭多余连接
4. **驱逐**：定时检查 `idleTimeout` / `maxLifetime` / `keepaliveTime`，驱逐过期连接
5. **验证**：借用前可选地执行 `connectionTestQuery`（如 `SELECT 1`），确保连接未断开

**第 2 层：PgBouncer 的三种池化模式**

| 模式 | 连接绑定周期 | 适用场景 | 注意事项 |
|------|------------|----------|----------|
| Session | 整个会话 | 需要 PREPARE/LISTEN/SET | 复用率最低 |
| Transaction | 事务期间 | 短事务应用 | **不支持 PREPARE** |
| Statement | 每条语句 | 极高并发 | 仅 `auto-commit` |

**第 3 层：连接风暴的防御**

```mermaid
sequenceDiagram
    participant App as 应用实例
    participant Pool as 连接池
    participant DB as PostgreSQL

    Note over App: 应用启动
    
    App->>Pool: 初始化连接池 (maxSize=20)
    
    rect rgb(255, 230, 200)
    Note over App: 大量请求涌入 (50 并发)
    
    App->>Pool: getConnection() #1
    Pool->>DB: 创建 TCP 连接 (5ms)
    App->>Pool: getConnection() #2
    App->>Pool: ...
    App->>Pool: getConnection() #20
    Note over Pool: 池满——20 个连接全部 active
    
    App->>Pool: getConnection() #21
    Note over Pool: 调用者阻塞等待<br/>等待 timeout (default 30s)
    end
    
    rect rgb(200, 255, 200)
    Pool-->>App: #1 归还连接
    Pool->>App: #21 获得连接
    Note over App: FIFO 公平分配
    end
    
    rect rgb(255, 200, 200)
    App->>Pool: getConnection() #30 (排队超过 30s)
    Pool-->>App: ConnectionTimeoutException
    Note over App: 熔断 → 快速失败
    end
```

> 核心公式：`pool_size = ((core_count * 2) + effective_spindle_count)`。更实用的是从 `active=0, idle=max` 的压测开始，逐步加压直到出现 waiting，取峰值 70% 作为 `maxSize`。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| PgBouncer 三种模式的区别？ | Session：连接绑定整个会话（兼容性最好，复用率最低）；Transaction：事务结束归还（复用率最高，不支持 PREPARE/SET/LISTEN）；Statement：每条语句后归还（极端复用，仅自动提交） |
| 连接池大小如何确定？ | 基础公式 + 压测调优 + 预留 30% 余量；监控 `waiting` 指标：理想状态 0 等待；监控 `active` vs `idle`：idle 长期为 0 应扩容 |
| 为什么事务中不能调用 RPC？ | 事务持有数据库锁 + 连接；RPC 可能超时 3-30 秒；连接被占用期间其他请求排队；极端情况导致连接池耗尽、雪崩 |
| HikariCP 为什么快？ | 字节码级别优化（Javassist 生成代理而非反射）、并发数据结构（ConcurrentBag 无锁）、连接验证并行化 |
| 连接风暴的应对？ | 应用层：启动随机延迟（0-5s）、渐进式预热；PgBouncer：reserve_pool 兜底；K8s：initContainer 等待数据库就绪 + startupProbe |
| 读写分离的连接池如何配置？ | 主库：pool_size 小（10-15），connectionTimeout 短（3s），因为写操作不应排队；读库：pool_size 大（30-50），可用多个只读副本做负载均衡 |

## 参考资料

- [HikariCP 连接池](https://github.com/brettwooldridge/HikariCP) — 极速 JDBC 连接池，字节码级优化
- [PgBouncer 文档](https://www.pgbouncer.org/) — PostgreSQL 轻量级连接池
- [PgBouncer 配置指南](https://www.pgbouncer.org/config.html) — Session / Transaction / Statement 三种模式
- [node-postgres Pool](https://node-postgres.com/features/pooling) — Node.js PostgreSQL 连接池
- [PostgreSQL 连接文档](https://www.postgresql.org/docs/current/libpq-connect.html) — libpq 连接参数与性能调优
- [HikariCP 关于连接池大小的分析](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) — 连接池大小公式推导
