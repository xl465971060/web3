# 缓存架构（穿透 / 击穿 / 雪崩 / Cache-Aside）

## 背景与痛点

缓存是高并发系统的"降压药"——正确使用可以 10-100 倍降低数据库负载。但缓存引入了一个永恒难题：**缓存数据与数据库的一致性**。Web3 场景下的特殊痛点：

1. **链上数据不可缓存？** RPC 调用 `eth_call` 的结果在同一区块内是不变的——可以按 block hash 缓存。但多数开发者不了解这个"确定性窗口"。
2. **多级缓存的更新风暴**：本地缓存（Caffeine）→ Redis → DB，三级缓存的每个节点都要在自己的 TTL 内失效和刷新，错配导致缓存击穿。
3. **NFT 元数据的冷热不均**：1% 的热门 NFT 贡献 90% 的请求——缓存策略需要区分对待。
4. **缓存预热失败**：服务重启后缓存为空，所有请求穿透到数据库——预热期间需要限流保护。
5. **大 Key 导致的 Redis 阻塞**：全量 NFT 集合的 `tokenURI` 映射缓存为单个 Hash，百万字段的 HGETALL 阻塞整个 Redis 单线程。

## 核心模块（含Demo代码）

### 缓存穿透 / 击穿 / 雪崩 — 三位一体防护

```java
// cache-shield.java — 三级防护
@Service
public class CacheShieldService {

    @Autowired
    private RedisTemplate<String, Object> redis;
    @Autowired
    private CacheManager caffeineCache;
    @Autowired
    private BlockRepository blockRepo;

    // ========== 穿透防护：缓存空值 + 布隆过滤器 ==========
    private BloomFilter<String> bloomFilter = BloomFilter.create(
        Funnels.stringFunnel(Charset.defaultCharset()),
        10_000_000,  // 预期容量
        0.001        // 误判率 0.1%
    );

    @PostConstruct
    public void initBloomFilter() {
        // 启动时加载所有已知 block hash 到布隆过滤器
        blockRepo.findAllHashes().forEach(bloomFilter::put);
    }

    public Block getBlock(String blockHash) {
        // 1. 布隆过滤器判定"一定不存在" → 直接返回 null
        if (!bloomFilter.mightContain(blockHash)) {
            return null; // 拦截不存在 key 的查询
        }

        // 2. 查缓存
        String cacheKey = "block:" + blockHash;
        Block cached = (Block) redis.opsForValue().get(cacheKey);
        if (cached != null) {
            if (cached == Block.NULL) return null; // 空值占位
            return cached;
        }

        // 3. 缓存未命中 → 加锁查 DB（击穿防护）
        return getBlockWithLock(cacheKey, blockHash);
    }

    // ========== 击穿防护：分布式锁 + 单线程回源 ==========
    private Block getBlockWithLock(String cacheKey, String blockHash) {
        String lockKey = "lock:block:" + blockHash;
        String lockValue = UUID.randomUUID().toString();

        try {
            // 尝试获取锁（10 秒 TTL）
            Boolean locked = redis.opsForValue()
                .setIfAbsent(lockKey, lockValue, Duration.ofSeconds(10));

            if (Boolean.TRUE.equals(locked)) {
                // Double Check：锁内再查一次缓存
                Block cached = (Block) redis.opsForValue().get(cacheKey);
                if (cached != null) return cached != Block.NULL ? cached : null;

                // 回源查数据库
                Block block = blockRepo.findByHash(blockHash);
                if (block != null) {
                    // 缓存正常值 + 随机 TTL（雪崩防护）
                    int ttl = 600 + ThreadLocalRandom.current().nextInt(120);
                    redis.opsForValue().set(cacheKey, block, Duration.ofSeconds(ttl));
                } else {
                    // 缓存空值（穿透防护，TTL 短）
                    redis.opsForValue().set(cacheKey, Block.NULL, Duration.ofSeconds(60));
                }
                return block;
            } else {
                // 未获锁 → 等待 + 重试
                Thread.sleep(100);
                Block retry = (Block) redis.opsForValue().get(cacheKey);
                return retry != null && retry != Block.NULL ? retry : null;
            }
        } finally {
            // 释放锁 (Lua 原子操作)
            String script = "if redis.call('get', KEYS[1]) == ARGV[1] then " +
                           "return redis.call('del', KEYS[1]) else return 0 end";
            redis.execute(new DefaultRedisScript<>(script, Long.class),
                Collections.singletonList(lockKey), lockValue);
        }
    }
}
```

### 多级缓存架构 — L1 本地 + L2 Redis

```java
// multi-level-cache.java
@Component
public class MultiLevelCache {

    // L1: 本地缓存（Caffeine — 纳秒级）
    private final Cache<String, Block> localCache = Caffeine.newBuilder()
        .maximumSize(10_000)          // 最多 1 万个条目
        .expireAfterWrite(1, TimeUnit.MINUTES)  // TTL 1 分钟
        .recordStats()                // 记录命中率
        .build();

    // L2: 分布式缓存（Redis — 毫秒级）
    @Autowired
    private RedisTemplate<String, Block> redis;

    public Block get(String key) {
        // L1 查询
        Block block = localCache.getIfPresent(key);
        if (block != null) {
            metrics.incrementL1Hit();
            return block;
        }
        metrics.incrementL1Miss();

        // L2 查询
        block = redis.opsForValue().get(key);
        if (block != null) {
            // 回填 L1
            localCache.put(key, block);
            metrics.incrementL2Hit();
            return block;
        }
        metrics.incrementL2Miss();

        // 回源
        block = loadFromDB(key);
        if (block != null) {
            // 同时写 L2 和 L1
            redis.opsForValue().set(key, block, Duration.ofMinutes(5));
            localCache.put(key, block);
        }
        return block;
    }

    // 缓存同步：DB 更新后通知所有节点失效本地缓存
    public void invalidate(String key) {
        localCache.invalidate(key);                           // 失效 L1
        redis.delete(key);                                    // 失效 L2
        redis.convertAndSend("cache:invalidate", key);        // 通知其他节点
    }

    // 监听 Redis Pub/Sub 实现集群内 L1 同步失效
    @PostConstruct
    public void listenInvalidations() {
        redis.getConnectionFactory().getConnection()
            .subscribe((message, pattern) -> {
                String key = new String(message.getBody());
                localCache.invalidate(key);
            }, "cache:invalidate".getBytes());
    }
}
```

### Cache-Aside vs Read-Through vs Write-Behind

```text
策略对比：

┌────────────────────────────────────────────────────────┐
│  Cache-Aside (旁路缓存) — 最常用                        │
│                                                         │
│  App ──→ Cache (查) ──→ miss ──→ DB (查) ──→ App      │
│  App ──→ DB (写) ──→ Cache.del(key)                    │
│                                                         │
│  优点：简单、灵活、缓存层无状态                          │
│  缺点：首次查询慢、缓存逻辑在应用层                      │
├────────────────────────────────────────────────────────┤
│  Read-Through (读穿透) — 缓存透明代理                    │
│                                                         │
│  App ──→ Cache (自动查 DB 并缓存) ──→ App               │
│                                                         │
│  优点：应用层无侵入、缓存逻辑集中                        │
│  缺点：首次加载慢（同步）                                │
├────────────────────────────────────────────────────────┤
│  Write-Behind (写回) — 异步批量写入                      │
│                                                         │
│  App ──→ Cache (立即返回) ──→ DB (异步批量写入)         │
│                                                         │
│  优点：写延迟极低、批量写入提高吞吐                      │
│  缺点：Cache 挂掉 = 数据丢失，一致性弱                    │
│  适用：高频写入计数（点赞数、浏览量）                    │
└────────────────────────────────────────────────────────┘
```

### 热点数据探测与自动升舱

```java
// hotkey-detector.java
@Component
public class HotKeyDetector {

    // 滑动窗口统计每个 key 的访问频率
    private final ConcurrentHashMap<String, AtomicLong> accessCount = new ConcurrentHashMap<>();
    private final int HOT_THRESHOLD = 100; // 每秒 100 次 = 热点

    @Scheduled(fixedDelay = 1000)
    public void detectHotKeys() {
        Map<String, Long> snapshot = new HashMap<>();
        accessCount.forEach((key, count) -> {
            long val = count.getAndSet(0); // 重置计数器
            if (val > 0) snapshot.put(key, val);
        });

        Set<String> hotKeys = snapshot.entrySet().stream()
            .filter(e -> e.getValue() > HOT_THRESHOLD)
            .map(Map.Entry::getKey)
            .collect(Collectors.toSet());

        if (!hotKeys.isEmpty()) {
            log.info("Hot keys detected: {}", hotKeys);
            // 1. 自动提升到本地缓存
            hotKeys.forEach(key -> {
                Block block = redis.opsForValue().get(key);
                if (block != null) localCache.put(key, block);
            });
            // 2. 增加 Redis TTL（避免频繁过期）
            // 3. 多副本缓存（key 拆分为 N 个分片）
        }
    }
}
```

## 核心原理

### Cache-Aside 模式：为什么"删除"而不是"更新"缓存？

缓存策略中最常被问到的问题是：为什么更新 DB 后是**删除缓存**，而不是**更新缓存**？

**第 1 层：并发写的更新顺序问题**

```
时间线 T1:  线程A 更新 DB (value=100)
时间线 T2:  线程B 更新 DB (value=200)
时间线 T3:  线程B 更新缓存 (value=200)
时间线 T4:  线程A 更新缓存 (value=100)  ← 旧值覆盖新值！

结果：DB=200, Cache=100 → 不一致
```

如果 T3 和 T4 的顺序颠倒（网络延迟、GC 暂停等），就会产生永久不一致。而**删除是幂等的**——无论删除多少次，下次读都会回源到 DB 的最新值。

**第 2 层：延迟双删 (Delayed Double Delete)**

```
写 DB → 删除缓存 → 等待 500ms → 再次删除缓存
```

为什么需要第二次删除？因为第一次删除后，其他线程可能在 500ms 内读到旧 DB 值并写入缓存——第二次删除清理这个"脏缓存"。

**第 3 层：多级缓存架构**

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant L1 as L1 本地缓存<br/>(node-cache / Caffeine)
    participant L2 as L2 Redis 集群
    participant DB as PostgreSQL
    participant MQ as Kafka

    Client->>L1: GET nft:metadata:123
    
    alt L1 命中
        L1-->>Client: 返回 (< 1ms)
    else L1 未命中
        L1->>L2: GET nft:metadata:123
        alt L2 命中
            L2-->>L1: 返回 (< 5ms)
            L1->>L1: 回填本地缓存 (TTL 30s)
            L1-->>Client: 返回
        else L2 未命中
            L2->>DB: SELECT metadata FROM nfts WHERE id=123
            DB-->>L2: JSONB (50ms)
            L2->>L2: 回填 Redis (TTL 300s)
            L2-->>L1: 返回
            L1-->>Client: 返回
        end
    end
    
    Note over MQ: 缓存失效通知
    DB->>MQ: 发布 cache:invalidate:nft:123
    MQ->>L2: 消费 → DEL nft:metadata:123
    MQ->>L1: 消费 → 删除本地缓存
```

> 金字塔原则：**越热的数据离用户越近**。L1 命中率理想 80%+，L2 命中率理想 95%+。缓存层级之间通过 Pub/Sub 广播失效消息保持一致性——但这是最终一致性，不是强一致。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 缓存穿透 / 击穿 / 雪崩的区别和解决方案？ | 穿透：查不存在的数据 → 布隆过滤器 + 缓存空值；击穿：热点 key 过期 → 互斥锁回源 + 永不过期；雪崩：大量 key 同时过期 → TTL + 随机抖动 + 多级缓存 |
| Cache-Aside 为什么"删"而非"更新"缓存？ | 并发写操作导致更新顺序不确定，可能出现旧值覆盖新值；删除是幂等的，下次读会自然回源到最新值 |
| 如何保证缓存与 DB 的最终一致性？ | 先更新 DB 再删缓存；延迟双删（写 DB → 删缓存 → 延迟 500ms → 再删缓存）；订阅 binlog (Canal) 异步更新 |
| 本地缓存如何保证集群一致性？ | Pub/Sub 广播失效消息（Redis/Kafka）；配置中心推送（Apollo/Nacos）；Tactical TTL 短过期（30s）+ 被动过期 |
| 多级缓存的适用场景？ | L1 本地（热点数据、配置、ABI）→ L2 Redis（用户 session、NFT 元数据）→ DB（冷数据、精准查询）；核心原则：越热越近 |
| 缓存预热策略？ | 启动后延迟服务注册（等待预热完成）；从备份 Redis/AOF 加载热门 key；基于访问日志重放；灰度流量渐进式接入 |

## 参考资料

- [Redis Cache-Aside Pattern](https://redis.io/docs/latest/develop/use/patterns/cache-aside/) — 缓存旁路模式与应用级缓存策略
- [Redis 缓存设计模式](https://redis.io/docs/latest/develop/use/patterns/) — Write-Through / Write-Behind 等模式
- [Guava Cache 文档](https://github.com/google/guava/wiki/CachesExplained) — JVM 本地缓存库
- [Caffeine Cache](https://github.com/ben-manes/caffeine) — 高性能 JVM 缓存（Guava 继任者）
- [Amazon ElastiCache 最佳实践](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/BestPractices.html) — 云缓存策略与高可用设计
