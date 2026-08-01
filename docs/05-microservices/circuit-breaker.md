# 熔断降级（三种状态 / Resilience4j / Hystrix）

## 背景与痛点

在分布式系统中，一个服务的故障可能像多米诺骨牌一样传播：事件索引器调用 RPC 节点超时 → 线程池耗尽 → 上游 API 网关超时 → 所有用户请求被阻塞。熔断器（Circuit Breaker）就是切断这链条的保险丝。常见痛点：

1. **超时不等于熔断**：给每个调用设 3 秒超时，如果 1000 个并发请求都等 3 秒，线程池就已经被打满——需要熔断的"快速失败"。
2. **半开状态的风险**：熔断器放行探测请求时，如果 RPC 节点仍然拥堵，探测请求的超时（如 5 秒）比正常 p99 延迟高得多，反而拖慢恢复。
3. **熔断后降级策略不当**：返回空数据、缓存数据、默认值——不同接口的降级策略不同，用错会导致数据错误。
4. **链式调用的熔断传播**：A→B→C，C 挂了导致 B 超时 → B 也被熔断 → A 熔断——需要更精细的"舱壁隔离"而非全链熔断。
5. **监控盲区**：熔断器打开后，不知道是上游真挂了还是网络抖动——需要搭配指标和告警。

## 核心模块（含Demo代码）

### 三种状态机制

```text
         ┌──────────────┐
         │   CLOSED     │ ← 正常状态，请求通过
         └──────┬───────┘
                │ 失败率 > 阈值
                ▼
         ┌──────────────┐
         │    OPEN      │ ← 熔断状态，直接拒绝
         └──────┬───────┘
                │ 等待时间窗口 (Sleep Window) 过后
                ▼
         ┌──────────────┐
         │  HALF-OPEN   │ ← 探测状态，放行少量请求
         └──────┬───────┘
       成功       │       失败
    ┌───────────┘ └───────────┐
    ▼                         ▼
  CLOSED                    OPEN
  (恢复正常)              (继续熔断)
```

### Resilience4j — 现代熔断库

```java
// Resilience4j CircuitBreaker 配置
@Configuration
public class CircuitBreakerConfig {

    @Bean
    public CircuitBreaker rpcCircuitBreaker() {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
            // 故障率阈值：50% 失败就熔断
            .failureRateThreshold(50)
            // 滑动窗口：统计最近 10 次调用
            .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED)
            .slidingWindowSize(10)
            // 最小调用次数：窗口内至少 5 次调用后才计算失败率
            .minimumNumberOfCalls(5)
            // 熔断持续时间：30 秒后进入 HALF-OPEN
            .waitDurationInOpenState(Duration.ofSeconds(30))
            // 半开状态允许的探测请求数
            .permittedNumberOfCallsInHalfOpenState(3)
            // 自动从 OPEN → HALF-OPEN
            .automaticTransitionFromOpenToHalfOpenEnabled(true)
            // 哪些异常算"失败"
            .recordExceptions(ConnectException.class, TimeoutException.class,
                             SocketTimeoutException.class)
            // 哪些异常算"忽略"（不算入失败统计）
            .ignoreExceptions(BadRequestException.class, NotFoundException.class)
            .build();

        return CircuitBreaker.of("rpc-cb", config);
    }
}

// 使用熔断器包装 RPC 调用
@Service
public class RpcService {

    @Autowired
    private CircuitBreaker rpcCircuitBreaker;

    public Block getBlockWithCircuitBreaker(long blockNumber) {
        Supplier<Block> blockSupplier = () -> {
            // 实际 RPC 调用
            return web3j.ethGetBlockByNumber(
                DefaultBlockParameter.valueOf(BigInteger.valueOf(blockNumber)),
                true
            ).send();
        };

        // 降级函数：熔断打开时返回最近一次成功的缓存
        Supplier<Block> fallbackSupplier = () -> {
            return blockCache.getIfPresent(blockNumber);
        };

        return rpcCircuitBreaker.decorateSupplier(blockSupplier)
            .recover(
                // 1. 先处理 CallNotPermittedException（熔断打开）
                CallNotPermittedException.class,
                e -> {
                    log.warn("Circuit breaker OPEN for block {}", blockNumber);
                    return fallbackSupplier.get();
                }
            )
            .recover(
                // 2. 再处理其他异常（超时、连接拒绝）
                Exception.class,
                e -> {
                    log.error("RPC call failed for block {}", blockNumber, e);
                    return fallbackSupplier.get();
                }
            )
            .get();
    }
}
```

### 舱壁隔离 (Bulkhead) — 防止线程池耗尽

```java
@Configuration
public class BulkheadConfig {

    @Bean
    public Bulkhead rpcBulkhead() {
        BulkheadConfig config = BulkheadConfig.custom()
            .maxConcurrentCalls(10)           // 最多 10 个并发调用
            .maxWaitDuration(Duration.ofMillis(500)) // 等待队列超时
            .build();
        return Bulkhead.of("rpc-bulkhead", config);
    }
}

// 信号量舱壁（SemaphoreBulkhead）：适用于非阻塞 I/O
@Bean
public Bulkhead semaphoreBulkhead() {
    BulkheadConfig config = BulkheadConfig.custom()
        .maxConcurrentCalls(10)
        .build();
    return Bulkhead.of("semaphore-bulkhead", config);
}

// 线程池舱壁（ThreadPoolBulkhead）：适用于阻塞 I/O
@Bean
public ThreadPoolBulkhead threadPoolBulkhead() {
    ThreadPoolBulkheadConfig config = ThreadPoolBulkheadConfig.custom()
        .maxThreadPoolSize(10)
        .coreThreadPoolSize(5)
        .queueCapacity(20)                    // 等待队列容量
        .keepAliveDuration(Duration.ofSeconds(30))
        .build();
    return ThreadPoolBulkhead.of("tp-bulkhead", config);
}

// 组合使用：重试 + 舱壁 + 熔断
@Service
public class ResilientRpcService {

    @Autowired
    private CircuitBreaker circuitBreaker;
    @Autowired
    private Bulkhead bulkhead;
    @Autowired
    private Retry retry;

    public Block fetchBlock(long blockNumber) {
        return Decorators.ofSupplier(() -> rpcCall(blockNumber))
            .withBulkhead(bulkhead)       // 1. 舱壁隔离（先）
            .withCircuitBreaker(circuitBreaker) // 2. 熔断（中）
            .withRetry(retry)              // 3. 重试（后）
            .withFallback(Arrays.asList(
                CallNotPermittedException.class,
                BulkheadFullException.class,
                TimeoutException.class
            ), e -> fallbackBlock(blockNumber))
            .get();
    }
}
```

### 降级策略 — 分接口设计

```java
// 降级策略取决于接口的业务语义
public enum DegradationStrategy {
    // 策略 1：返回缓存（适合 NFT 元数据、合约 ABI）
    RETURN_CACHED,

    // 策略 2：返回默认值（适合可选数据）
    RETURN_DEFAULT,

    // 策略 3：返回空列表（适合列表查询）
    RETURN_EMPTY,

    // 策略 4：静默失败（适合非关键通知）
    SILENT_FAIL,

    // 策略 5：快速失败（适合写操作，必须保证一致性）
    FAIL_FAST,
}

@Component
public class DegradedBlockService {

    // 关键接口（交易发送）：快速失败，不可降级
    @CircuitBreaker(name = "tx-submit", fallbackMethod = "failFastFallback")
    public String submitTransaction(RawTransaction tx) {
        return web3j.ethSendRawTransaction(tx.hexValue).send().getTransactionHash();
    }
    private String failFastFallback(RawTransaction tx, Exception e) {
        throw new ServiceUnavailableException("Transaction submission unavailable");
    }

    // 展示接口（代币列表）：返回缓存数据
    @CircuitBreaker(name = "token-list", fallbackMethod = "cachedFallback")
    public List<Token> getTokenList() {
        return tokenService.fetchFromRpc();
    }
    private List<Token> cachedFallback(Exception e) {
        log.warn("Token list RPC failed, serving from cache");
        return tokenCache.getAll(); // 可能过期但可用
    }

    // 分析接口（历史区块）：返回空列表
    @CircuitBreaker(name = "block-history", fallbackMethod = "emptyFallback")
    public List<Block> getBlockHistory() {
        return blockService.getRecentBlocks();
    }
    private List<Block> emptyFallback(Exception e) {
        return Collections.emptyList();
    }
}
```

### 监控与指标

```java
// Actuator + Micrometer 暴露熔断指标
@RestController
@RequestMapping("/actuator")
public class CircuitBreakerMetricsController {

    @Autowired
    private CircuitBreakerRegistry registry;

    @GetMapping("/circuitbreakers")
    public List<CircuitBreakerStatus> getStatus() {
        return registry.getAllCircuitBreakers().stream().map(cb -> {
            CircuitBreaker.Metrics metrics = cb.getMetrics();
            return new CircuitBreakerStatus(
                cb.getName(),
                cb.getState().name(),                  // CLOSED / OPEN / HALF_OPEN
                metrics.getFailureRate(),               // 当前失败率
                metrics.getNumberOfFailedCalls(),       // 失败次数
                metrics.getNumberOfSuccessfulCalls(),   // 成功次数
                metrics.getNumberOfNotPermittedCalls()  // 被熔断拒绝次数
            );
        }).collect(Collectors.toList());
    }
}
```

## 核心原理

### 熔断器状态机：有限状态自动机在分布式系统中的应用

熔断器的核心是一个**三态有限状态机**，每个状态转换由失败率和时间驱动。

**第 1 层：三态转换逻辑**

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    
    CLOSED : 正常状态
    CLOSED : 统计成功/失败
    CLOSED : 失败率 < 阈值
    
    OPEN : 熔断状态
    OPEN : 直接拒绝请求
    OPEN : Sleep Window 倒计时
    
    HALF_OPEN : 半开状态
    HALF_OPEN : 允许少量探测
    HALF_OPEN : 成功→CLOSED
    HALF_OPEN : 失败→OPEN
    
    CLOSED --> OPEN : 失败率 ≥ 50%<br/>(滑动窗口内)
    OPEN --> HALF_OPEN : Sleep Window 到期<br/>(默认 5s)
    HALF_OPEN --> CLOSED : 探测请求全部成功
    HALF_OPEN --> OPEN : 任一探测请求失败
```

**第 2 层：滑动窗口统计算法**

Resilience4j 支持两种窗口类型:
- **COUNT_BASED**：环形缓冲区，固定存储最近 N 次调用结果（默认 100）。适合 QPS 稳定场景，内存占用 O(N)。
- **TIME_BASED**：分区环形数组，每个分区统计 N 秒内的调用（默认 60s，10 个分区 = 6s/分区）。适合 QPS 波动场景，时间粒度更精细。

**第 3 层：熔断器与舱壁隔离的协同**

熔断器只能"拒绝"请求，不能"隔离"资源。如果没有舱壁隔离，即使熔断器打开了，大量请求仍然在熔断器之前排队等待，耗尽连接池或线程池。

```
┌─────────────────────────────────────┐
│           Thread Pool               │
│  ┌──────────┐  ┌──────────────────┐ │
│  │ 舱壁 A   │  │  舱壁 B          │ │
│  │ RPC 服务 │  │  数据库查询      │ │
│  │ 10 线程  │  │  20 线程         │ │
│  │          │  │                  │ │
│  │ Circuit  │  │  Circuit         │ │
│  │ Breaker  │  │  Breaker         │ │
│  └──────────┘  └──────────────────┘ │
│                                     │
│  舱壁 A 的熔断不影响舱壁 B 的线程   │
└─────────────────────────────────────┘
```

> 核心洞察：**熔断器告诉你能不能调用，舱壁隔离保证即使有人不遵守熔断器的决定（或熔断器还没反应过来），也不会拖垮整个系统**。两者缺一不可。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Hystrix vs Resilience4j？ | Hystrix 已停止维护，Resilience4j 是替代者。Resilience4j 更轻量（无线程池开销），函数式编程风格，支持 Java 8+ 和函数组合 |
| 熔断器的滑动窗口类型？ | COUNT_BASED：统计最近 N 次调用（适合稳定 QPS）；TIME_BASED：统计过去 N 秒内的调用（适合 QPS 波动大）。COUNT_BASED 内存更省 |
| 舱壁隔离的必要性？ | 防止线程池耗尽：即使下游挂了，熔断器打开也要在应用层拒绝请求——没有舱壁，大量请求堆积在熔断器之前排队等待，仍然耗尽资源 |
| 如何选择熔断阈值？ | 失败率 50% 是通用值；低延迟依赖（RPC）用 30% 更敏感；高延迟批量任务用 70% 更宽容；结合 p99 延迟做自适应阈值 |
| 半开状态探测失败怎么办？ | 立即回到 OPEN 状态，重置计时器。如果连续 3 次半开→打开，说明故障未恢复，应增大 Sleep Window 或触发告警让人工介入 |
| 如何避免连锁熔断？ | 舱壁隔离 + 独立线程池 + 合理的超时层级：调用方超时时间 < 被调用方超时时间 < 熔断超时时间（避免上游等下游） |

## 参考资料

- [Resilience4j 文档](https://resilience4j.readme.io/docs) — 熔断器、舱壁、重试、限流模块
- [Martin Fowler: Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html) — 熔断器模式起源与状态机模型
- [Azure: Circuit Breaker Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) — 熔断器在云架构中的实践
- [Hystrix Wiki](https://github.com/Netflix/Hystrix/wiki) — Netflix 熔断器（已停维，设计思想仍有价值）
- [Release It! (Nygard)](https://pragprog.com/titles/mnee2/release-it-second-edition/) — 稳定性模式经典著作（熔断器/舱壁/超时）
