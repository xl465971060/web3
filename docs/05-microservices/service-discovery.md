# 服务发现（Consul / etcd / Nacos）

## 背景与痛点

在微服务架构中，服务实例动态扩缩容、滚动更新是常态。硬编码 IP:Port 的服务间通信在以下场景直接崩溃：

1. **实例扩缩容**：K8s HPA 自动扩缩导致 Pod IP 变化，上游服务配置过期。
2. **滚动更新**：新旧版本共存，请求需路由到正确版本（金丝雀发布）。
3. **健康检查不及时**：实例假死（进程存在但无响应），请求仍被路由导致超时。
4. **跨数据中心**：多集群部署时，就近路由优先但需要全局故障转移。
5. **配置与服务发现耦合**：配置变更（如切换 RPC URL）与服务上线/下线各自独立管理，但实践中常混在一起。

## 核心模块（含Demo代码）

### 服务注册 — Consul

```go
// service-registry/consul.go
package registry

import (
    "fmt"
    "github.com/hashicorp/consul/api"
)

type ConsulRegistry struct {
    client    *api.Client
    serviceID string
}

func NewConsulRegistry(addr, serviceName string, port int) (*ConsulRegistry, error) {
    config := api.DefaultConfig()
    config.Address = addr

    client, err := api.NewClient(config)
    if err != nil {
        return nil, err
    }

    serviceID := fmt.Sprintf("%s-%d-%s", serviceName, port, uuid.New().String()[:8])

    // 注册服务
    registration := &api.AgentServiceRegistration{
        ID:      serviceID,
        Name:    serviceName,
        Port:    port,
        Address: getLocalIP(), // 自动检测本机 IP
        Tags:    []string{"v1", "web3", "event-indexer"},
        Check: &api.AgentServiceCheck{
            HTTP:                           fmt.Sprintf("http://%s:%d/health", getLocalIP(), port),
            Interval:                       "10s",
            Timeout:                        "3s",
            DeregisterCriticalServiceAfter: "60s", // 1 分钟未恢复则自动摘除
        },
    }

    if err := client.Agent().ServiceRegister(registration); err != nil {
        return nil, err
    }

    return &ConsulRegistry{client: client, serviceID: serviceID}, nil
}

// 优雅关闭时注销
func (r *ConsulRegistry) Deregister() error {
    return r.client.Agent().ServiceDeregister(r.serviceID)
}
```

### 服务发现 — 客户端负载均衡

```go
// service-discovery/consul_resolver.go
package discovery

import (
    "sync"
    "math/rand"
    "github.com/hashicorp/consul/api"
)

type ServiceResolver struct {
    client    *api.Client
    mu        sync.RWMutex
    endpoints []string // 健康实例列表，后台 goroutine 定期刷新
}

func NewServiceResolver(consulAddr string) (*ServiceResolver, error) {
    client, err := api.NewClient(&api.Config{Address: consulAddr})
    if err != nil {
        return nil, err
    }

    r := &ServiceResolver{client: client}

    // 启动后台刷新
    go r.watchService("event-indexer")
    return r, nil
}

// 监听服务变更
func (r *ServiceResolver) watchService(serviceName string) {
    var lastIndex uint64
    for {
        services, meta, err := r.client.Health().Service(
            serviceName,  // 服务名
            "",           // tag 过滤
            true,         // 只返回健康实例
            &api.QueryOptions{
                WaitIndex: lastIndex, // 长轮询：有变更才返回
                WaitTime:  30 * time.Second,
            },
        )
        if err != nil {
            time.Sleep(5 * time.Second)
            continue
        }

        if meta.LastIndex != lastIndex {
            r.mu.Lock()
            r.endpoints = make([]string, 0, len(services))
            for _, svc := range services {
                endpoint := fmt.Sprintf("%s:%d", svc.Service.Address, svc.Service.Port)
                r.endpoints = append(r.endpoints, endpoint)
            }
            lastIndex = meta.LastIndex
            r.mu.Unlock()
            log.Printf("[Discovery] endpoints updated: %v", r.endpoints)
        }
    }
}

// 获取随机健康实例（简单负载均衡）
func (r *ServiceResolver) Resolve() (string, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()

    if len(r.endpoints) == 0 {
        return "", fmt.Errorf("no healthy instances")
    }
    return r.endpoints[rand.Intn(len(r.endpoints))], nil
}
```

### etcd — 分布式 KV + 服务发现

```go
// etcd/registry.go
package etcd

import (
    "context"
    "time"
    clientv3 "go.etcd.io/etcd/client/v3"
)

type EtcdRegistry struct {
    client    *clientv3.Client
    leaseID   clientv3.LeaseID
    serviceKey string
}

func NewEtcdRegistry(endpoints []string, serviceName string, port int) (*EtcdRegistry, error) {
    client, err := clientv3.New(clientv3.Config{
        Endpoints:   endpoints,
        DialTimeout: 5 * time.Second,
    })
    if err != nil {
        return nil, err
    }

    // 创建租约（TTL 15s，需要定期续约）
    lease, err := client.Grant(context.Background(), 15)
    if err != nil {
        return nil, err
    }

    serviceKey := fmt.Sprintf("/services/%s/%s:%d", serviceName, getLocalIP(), port)
    _, err = client.Put(context.Background(), serviceKey, getLocalIP(), clientv3.WithLease(lease.ID))
    if err != nil {
        return nil, err
    }

    // 启动续约协程
    keepAliveCh, err := client.KeepAlive(context.Background(), lease.ID)
    go func() {
        for range keepAliveCh {} // 消费续约响应
    }()

    return &EtcdRegistry{client: client, leaseID: lease.ID, serviceKey: serviceKey}, nil
}

// 监听服务变更
func (r *EtcdRegistry) WatchServices(serviceName string) (<-chan []string, error) {
    ch := make(chan []string, 10)
    prefix := fmt.Sprintf("/services/%s/", serviceName)

    go func() {
        // 初始加载
        resp, _ := r.client.Get(context.Background(), prefix, clientv3.WithPrefix())
        endpoints := extractEndpoints(resp)
        ch <- endpoints

        // Watch 增量变更
        watchCh := r.client.Watch(context.Background(), prefix, clientv3.WithPrefix())
        for wresp := range watchCh {
            for _, ev := range wresp.Events {
                log.Printf("[Etcd] %s %s", ev.Type, ev.Kv.Key)
            }
            // 全量刷新
            resp, _ := r.client.Get(context.Background(), prefix, clientv3.WithPrefix())
            ch <- extractEndpoints(resp)
        }
    }()

    return ch, nil
}
```

### 健康检查 — 多种策略

```go
// health/checker.go
package health

// 1. HTTP 健康检查
func httpHealthCheck() http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // 深度检查：ping 数据库和 RPC
        ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
        defer cancel()

        results := make(chan error, 2)
        go func() { results <- db.PingContext(ctx) }()
        go func() { results <- rpcClient.BlockNumber(ctx) }()

        for i := 0; i < 2; i++ {
            if err := <-results; err != nil {
                w.WriteHeader(http.StatusServiceUnavailable)
                json.NewEncoder(w).Encode(map[string]string{"status": "unhealthy", "reason": err.Error()})
                return
            }
        }

        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(map[string]string{"status": "healthy"})
    }
}

// 2. gRPC 健康检查（grpc-health-probe）
// 添加 health.proto 并使用 google.golang.org/grpc/health/grpc_health_v1

// 3. 优雅关闭：先标记不健康，等待排空，再关闭
func gracefulShutdown(srv *http.Server, registry *ConsulRegistry) {
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    // 1. 立即标记为不健康（Consul 停止路由流量）
    registry.Deregister()

    // 2. 等待已有请求完成（30s 宽限期）
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    // 3. 关闭 HTTP 服务器
    srv.Shutdown(ctx)
}
```

### 三款服务发现工具对比

| 特性 | Consul | etcd | Nacos |
|------|--------|------|-------|
| 一致性协议 | Raft | Raft | Raft + Distro（AP 模式） |
| 健康检查 | 内置（TCP/HTTP/gRPC/Script） | 依赖 Lease + 应用层 | 内置（TCP/HTTP/MySQL） |
| KV 配置 | 支持 | 支持 | 支持（更丰富的配置管理） |
| 多数据中心 | 原生支持 WAN Federation | 需自行实现 | 支持（Nacos-Sync） |
| Web UI | 支持 | 需第三方 | 支持（功能最丰富） |
| 适用场景 | 服务网格（配合 Envoy） | Kubernetes（作为控制平面） | Spring Cloud / Dubbo 微服务体系 |

## 核心原理

### 服务发现的核心：CAP 三角选择

服务发现系统本质是一个**分布式的 Key-Value 存储**，必须在 CAP 定理中做选择。

**第 1 层：CP vs AP 的选择**

- **Consul / etcd / ZooKeeper**：CP 系统——网络分区时牺牲可用性保证一致性。Leader 选举期间写入被拒，但保证读到的永远是最新数据。
- **Eureka / Nacos (AP 模式)**：AP 系统——网络分区时牺牲一致性保证可用性。可能返回过期数据（已下线的实例仍在列表），但服务永远可访问。

对服务发现来说，**AP 通常更合适**——宁可路由到一个可能已下线的实例（快速失败 + 重试），也不能因为注册中心不可用导致整个系统无法发现服务。

**第 2 层：Raft 共识协议（Consul/etcd 的核心）**

Raft 将一致性问题分解为三个子问题：
1. **Leader 选举**：节点在 `election timeout`（150-300ms）内未收到 Leader 心跳 → 转为 Candidate → 发起选举 → 获得过半选票成为 Leader
2. **日志复制**：Leader 收到写请求 → 追加到本地日志 → 并行发送 `AppendEntries` 到 Follower → 过半确认后提交 → 返回客户端
3. **安全性**：一个 Term 只有一个 Leader，日志条目按 Term + Index 全局有序

**第 3 层：健康检查的深度与广度**

```mermaid
sequenceDiagram
    participant S as Service Instance
    participant C as Consul Agent
    participant LB as Load Balancer

    Note over C: 每 10s 运行健康检查
    
    C->>S: TCP /health (Liveness)
    S-->>C: port open ✓
    Note over C: 基础存活检查通过
    
    C->>S: HTTP GET /health/deep (Readiness)
    Note over S: 深度检查：<br/>1. ping DB<br/>2. check Redis<br/>3. verify config loaded
    
    alt 深度检查失败
        S-->>C: 503 (DB unreachable)
        C->>C: 标记为 warning/critical
        C->>LB: 从 Service Pool 摘除
        Note over LB: 流量不再路由到该实例
    else 深度检查通过
        S-->>C: 200 OK
        C->>C: passing ✓
    end
    
    Note over C: DeregisterCriticalServiceAfter<br/>= 72h 自动注销长期不可用的实例
```

> 仅有 `Liveness` 检查是远远不够的——进程活着不代表能处理请求。深度健康检查必须在实际访问依赖服务后返回状态。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 服务发现 vs 负载均衡的关系？ | 服务发现回答"有哪些实例"，负载均衡回答"选哪一个"；客户端发现模式：客户端从注册中心获取列表自己均衡；服务端发现模式：客户端请求到负载均衡器由它转发 |
| Consul 如何保证一致性？ | 基于 Raft 协议：Leader 处理写请求 → 复制日志到 Follower → 过半确认后提交；读可以从 Leader 或 Follower（可能读到过期数据，用 Consistent 模式强一致） |
| 健康检查的假死问题？ | Liveness（进程存活）≠ Readiness（可接受请求）；使用深度健康检查：`/health/deep` 实际 ping 依赖服务；Consul 支持 `DeregisterCriticalServiceAfter` 自动摘除 |
| 服务发现如何实现金丝雀发布？ | 用 Tag 标记版本：`v1.0`、`v2.0-canary`；网关或客户端根据 header/cookie 路由到指定版本；Consul 的 Service Splitter 配合 Envoy 实现流量分割 |
| etcd vs ZooKeeper？ | etcd 更轻量（Go 实现，单二进制），性能更高；ZooKeeper 更成熟，Java 生态丰富（Kafka 依赖 ZK）；新项目选 etcd |
| 配置中心与服务发现放一起还是分离？ | 技术上都可以（Consul KV / Nacos Config），但运维上建议分离——配置变更有版本控制和审批流程，与服务上下线是不同生命周期 |

## 参考资料

- [HashiCorp Consul 文档](https://developer.hashicorp.com/consul/docs) — 服务注册、健康检查与 KV 存储
- [Consul 架构](https://www.consul.io/docs/architecture) — Raft 共识、Gossip 协议与数据中心设计
- [etcd 文档](https://etcd.io/docs/latest/) — 分布式键值存储，Kubernetes 核心依赖
- [Nacos 文档](https://nacos.io/docs/latest/what-is-nacos/) — 阿里开源，服务发现与配置中心一体化
- [Raft 共识算法](https://raft.github.io/) — 图解 Raft 分布式一致性协议
