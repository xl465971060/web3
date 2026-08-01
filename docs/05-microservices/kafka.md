# Kafka 事件流平台

## 背景与痛点

Kafka 是 Web3 数据管道的核心组件——从链上 RPC 到数据仓库，事件流经 Kafka 解耦每个处理阶段。实际痛点：

1. **Partition 设计不当**：partition 数量直接决定并行度。太少 → 消费者无法扩容；太多 → 元数据开销大、选举慢。
2. **消息乱序**：同一合约的事件被路由到不同 partition，消费者并行处理导致顺序错乱——需要 partition key 设计。
3. **Exactly-Once 语义的代价**：开启幂等生产者 + 事务后吞吐下降 40-60%，大多数场景 At-Least-Once + 消费者幂等足以应对。
4. **Consumer Group Rebalance**：新消费者加入或旧消费者心跳超时时触发，期间所有消费暂停，大量 Rebalance 可导致消费积压。
5. **数据保留策略**：链上事件的保留周期需要平衡存储成本与回溯需求（如 Bug 修复后需要重放历史事件）。

## 核心模块（含Demo代码）

### Topic 与 Partition 设计

```bash
# 创建 topic
kafka-topics.sh --create \
  --bootstrap-server localhost:9092 \
  --topic chain-events \
  --partitions 12 \          # 12 个分区 = 12 并行消费者上限
  --replication-factor 3 \   # 3 副本（至少 3 个 broker）
  --config retention.ms=2592000000 \  # 保留 30 天
  --config segment.bytes=1073741824 \  # 每段 1GB
  --config compression.type=zstd \      # 压缩（zstd 比 snappy 高 20%）
  --config min.insync.replicas=2       # 最少 2 个副本确认
```

### Producer — 高性能写入

```java
// ProducerConfig.java — Spring Kafka
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, ChainEvent> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);

        // 可靠性配置
        props.put(ProducerConfig.ACKS_CONFIG, "all");              // 所有 ISR 确认
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);  // 幂等生产者（避免重试重复）
        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5); // 幂等下可 > 1

        // 性能配置
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");
        props.put(ProducerConfig.LINGER_MS_CONFIG, 5);             // 延迟攒批
        props.put(ProducerConfig.BATCH_SIZE_CONFIG, 65536);        // 64KB 批次

        return new DefaultKafkaProducerFactory<>(props);
    }
}

// 生产者服务
@Service
public class ChainEventProducer {
    @Autowired
    private KafkaTemplate<String, ChainEvent> kafkaTemplate;

    public void publishEvent(ChainEvent event) {
        // partition key：保证同一合约的事件进同一分区
        String key = event.getContractAddress();

        ProducerRecord<String, ChainEvent> record = new ProducerRecord<>(
            "chain-events",         // topic
            null,                   // partition (null = 自动按 key hash)
            event.getBlockTimestamp().toEpochMilli(), // timestamp
            key,                    // partition key
            event                   // value
        );

        // 异步发送 + 回调
        kafkaTemplate.send(record).addCallback(
            result -> {
                RecordMetadata meta = result.getRecordMetadata();
                log.debug("Sent to partition {}, offset {}", meta.partition(), meta.offset());
            },
            failure -> {
                log.error("Failed to send event {}", event.getTxHash(), failure);
                // 降级：写入本地日志/S3，定时补发
                fallbackStore(event);
            }
        );
    }
}
```

### Consumer — 可靠消费与 Rebalance

```java
// ConsumerConfig.java
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, ChainEvent> consumerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "event-processor");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);

        // 消费语义
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);    // 手动提交
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest"); // 新消费者从头开始

        // Rebalance 调优
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 500);       // 单次拉取 500 条
        props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300000); // 5 分钟处理窗口
        props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, 30000);   // 30s 心跳超时
        props.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG, 3000);  // 3s 心跳间隔

        // 隔离配置
        props.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed"); // 只读已提交

        return new DefaultKafkaConsumerFactory<>(props);
    }
}

// 消费者服务
@Service
public class EventConsumer {

    @KafkaListener(
        topics = "chain-events",
        concurrency = "6", // 6 个消费者线程（需 <= partition 数）
        containerFactory = "batchFactory"
    )
    public void consumeBatch(
        List<ConsumerRecord<String, ChainEvent>> records,
        Acknowledgment ack
    ) {
        List<ChainEvent> batch = records.stream()
            .map(ConsumerRecord::value)
            .collect(Collectors.toList());

        try {
            // 批量写入数据库
            eventRepository.saveAll(batch);
            // 批量 ACK
            ack.acknowledge();
        } catch (DataAccessException e) {
            log.error("Batch insert failed, will retry", e);
            // 不 ACK → Kafka 会重新投递
            // 重要：必须保证 saveAll 是幂等的
            throw e; // 抛出异常让 Listener 容器知道处理失败
        }
    }
}
```

### Exactly-Once 事务

```java
// 跨 Kafka + DB 的原子写入
@Service
public class TransactionalEventProcessor {

    @Autowired
    private KafkaTemplate<String, ChainEvent> kafkaTemplate;
    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Transactional // Spring 事务管理器：先 DB，后 Kafka
    public void processAndPublish(ChainEvent event, ProcessedResult result) {
        // 1. 写入数据库
        jdbcTemplate.update(
            "INSERT INTO processed_events (tx_hash, result) VALUES (?, ?)",
            event.getTxHash(), result.toJson()
        );

        // 2. 发送 Kafka 消息（仅当 DB 事务提交后才真正发送）
        kafkaTemplate.executeInTransaction(operations -> {
            operations.send("processed-events", event.getTxHash(), result);
            return true;
        });
    }
}

// Kafka 端事务配置
@Bean
public KafkaTransactionManager<?> kafkaTransactionManager(
    ProducerFactory<String, ChainEvent> producerFactory
) {
    return new KafkaTransactionManager<>(producerFactory);
}

// 注意：Exactly-Once 的代价
// 1. 吞吐下降 40-60%（事务日志 + 额外网络往返）
// 2. 要求 consumer 设置 isolation.level=read_committed
// 3. producer 必须开启 enable.idempotence=true
```

### 死信队列

```java
@Configuration
public class DeadLetterConfig {

    @Bean
    public DeadLetterPublishingRecoverer recoverer(KafkaTemplate<Object, Object> template) {
        return new DeadLetterPublishingRecoverer(
            template,
            (record, ex) -> new TopicPartition(
                record.topic() + ".dlq", // chain-events.dlq
                record.partition()
            )
        );
    }

    @Bean
    public DefaultErrorHandler errorHandler(DeadLetterPublishingRecoverer recoverer) {
        DefaultErrorHandler handler = new DefaultErrorHandler(recoverer,
            new FixedBackOff(5000L, 3) // 5s 间隔，最多重试 3 次
        );
        // 某些异常不重试（反序列化错误、数据格式错误）
        handler.addNotRetryableExceptions(
            DeserializationException.class,
            MessageConversionException.class
        );
        return handler;
    }
}
```

## 核心原理

### Kafka 的 Partition + ISR 机制：分布式日志的核心

Kafka 被定义为"分布式提交日志"而非"消息队列"，其核心抽象是 **Partition + ISR (In-Sync Replicas)**。

**第 1 层：Partition 作为并行单元**

一个 Topic 分为 N 个 Partition，每个 Partition 是一个**有序、不可变的消息序列**。关键约束：
- 同一 Partition 内消息严格有序（按 offset）
- 一个 Partition 同一时刻只能被一个 Consumer Group 内的一个 Consumer 消费
- **并行度上限 = Partition 数量**——10 个 Partition 最多 10 个消费者并行

这意味着 Partition 数量是 Kafka 吞吐量的第一限制因素。单 Partition 吞吐约 10-20 MB/s。

**第 2 层：ISR 副本同步机制**

每个 Partition 有一个 Leader 和多个 Follower。ISR 是**与 Leader 同步延迟在 `replica.lag.time.max.ms`（默认 30s）内的 Follower 集合**。关键点：
- `acks=all`：Leader 等待所有 ISR 副本写入后才确认——保证消息不丢
- `min.insync.replicas`：参与确认的最小 ISR 数——低于此值写入被拒
- `unclean.leader.election.enable=false`：ISR 外的副本不能成为 Leader——牺牲可用性换一致性

```
Topic: events (partitions=3, replication=3)

Partition 0:  Broker 1 (Leader), Broker 2 (ISR), Broker 3 (ISR)
Partition 1:  Broker 2 (Leader), Broker 3 (ISR), Broker 1 (ISR)  
Partition 2:  Broker 3 (Leader), Broker 1 (ISR), Broker 2 (ISR)
```

**第 3 层：Consumer Group Rebalance 机制**

```mermaid
sequenceDiagram
    participant GC as Group Coordinator
    participant C1 as Consumer 1
    participant C2 as Consumer 2
    participant C3 as Consumer 3

    Note over C1,C3: 正常运行：C1→P0, C2→P1, C3→P2
    
    C3--xGC: 心跳超时 (session.timeout.ms)
    Note over GC: 检测到 C3 离开
    
    GC->>C1: JoinGroup (rebalance)
    GC->>C2: JoinGroup (rebalance)
    C1-->>GC: subscriptions
    C2-->>GC: subscriptions
    
    GC->>GC: 重新分配 Partition<br/>C1 → P0, P2<br/>C2 → P1
    
    GC->>C1: SyncGroup (P0, P2)
    GC->>C2: SyncGroup (P1)
    
    Note over C1,C2: Rebalance 期间整个 Group 暂停消费<br/>(Stop-The-World 效应)
```

> Cooperative StickyAssignor（Kafka 2.4+）改进了 rebalance 机制：只重新分配离开消费者的 Partition，其他消费者不受影响——消除了 Stop-The-World 效应。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Kafka 如何保证消息不丢失？ | Producer：acks=all + retries + 幂等；Broker：replication.factor ≥ 3 + min.insync.replicas ≥ 2 + unclean.leader.election=false；Consumer：手动提交 + 处理完再 commit |
| At-Least-Once vs Exactly-Once 如何选？ | 90% 场景用 At-Least-Once + 消费者幂等；Exactly-Once 仅在金融交易、资产流转等强一致性场景使用，且需接受 40-60% 吞吐折损 |
| 分区数如何确定？ | 预期峰值吞吐 / 单分区吞吐（通常 10-20 MB/s）；预留 2-3 倍扩容空间；分区数 ≥ 消费者线程数 × 未来扩展倍数 |
| Consumer Group Rebalance 如何优化？ | 增大 session.timeout.ms 和 max.poll.interval.ms；使用 Cooperative StickyAssignor（增量 rebalance）；避免频繁启停消费者 |
| 消息积压怎么处理？ | 临时增加消费者实例（上限 = partition 数）；如果 partition 不够 → 紧急扩 partition（注意消息顺序会变）；降低下游处理延迟（批量写入、异步化） |
| Kafka vs RabbitMQ 的区别？ | Kafka 是分布式日志（消息持久化，可回溯），适合流处理和大数据管道；RabbitMQ 是消息代理（消费后删除），适合任务分发和 RPC |

## 参考资料

- [Apache Kafka 官方文档](https://kafka.apache.org/documentation/) — 架构设计、配置与运维指南
- [Kafka 设计文档](https://kafka.apache.org/documentation/#design) — 持久化、分区、消费者组设计原理
- [Confluent 开发者资源](https://developer.confluent.io/) — Kafka 教程、模式与最佳实践
- [Kafka Consumer 配置](https://docs.confluent.io/platform/current/clients/consumer.html) — Consumer Group / Offset / Rebalance
- [Kafka Exactly-Once Semantics](https://kafka.apache.org/documentation/#semantics) — 幂等 Producer 与事务
- [KIP-429: Incremental Rebalance](https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Incremental+Cooperative+Rebalancing) — Cooperative StickyAssignor 设计
