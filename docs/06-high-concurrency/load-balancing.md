# 负载均衡（四层 vs 七层 / 一致性哈希 / 加权轮询）

## 背景与痛点

Web3 后端中，RPC 节点、API 网关、Kafka 消费者集群都需要负载均衡将流量均匀分配到多实例。实践中的痛点：

1. **四层七层选型错误**：对 RPC 长连接用七层 LB 导致 SSL 终结开销巨大；对 HTTP API 用四层 LB 丢失了按 URL 路由的能力。
2. **会话保持与无状态冲突**：WebSocket 订阅必须保持连接到同一节点，但 HTTP 请求应该均匀分布——两者混在同一 LB 规则下冲突。
3. **一致性哈希的"一致性"误解**：节点增减时，一致性哈希最小化迁移——但它不保证"均匀分布"，虚拟节点数少时热点问题严重。
4. **加权轮询的权重如何计算**：给 32 核服务器权重 32、16 核权重 16——但网络带宽、磁盘 I/O 等瓶颈也会影响，简单按核数加权不准确。
5. **健康检查的假阳性**：TCP 端口通就认为健康——但 RPC 节点可能 JSON-RPC 接口已挂，TCP 层却正常。

## 核心模块（含Demo代码）

### 四层负载均衡（L4/TCP）— Nginx Stream

```text
# nginx-stream.conf — TCP/UDP 负载均衡
stream {
    # 上游服务器组
    upstream rpc_nodes {
        # 最少连接算法：当前活跃连接最少的节点优先
        least_conn;

        server rpc1.internal:8545 max_fails=3 fail_timeout=30s;
        server rpc2.internal:8545 max_fails=3 fail_timeout=30s;
        server rpc3.internal:8545 backup; # 备用节点
    }

    # TCP 代理
    server {
        listen 8545;
        proxy_pass rpc_nodes;
        proxy_connect_timeout 5s;
        proxy_timeout 30s;

        # TCP 健康检查（Nginx Plus 商业版）
        # health_check interval=10s fails=3 passes=2;
    }
}
```

### 七层负载均衡（L7/HTTP）— Nginx

```text
# nginx-http.conf — HTTP 负载均衡
http {
    upstream api_servers {
        # 加权轮询：2 核权重 2，4 核权重 4
        server api1.internal:8080 weight=2;
        server api2.internal:8080 weight=2;
        server api3.internal:8080 weight=4;
        server api4.internal:8080 weight=4;

        # 启用 keepalive 连接复用（减少 TCP 握手）
        keepalive 32;
        keepalive_requests 1000;
        keepalive_timeout 60s;
    }

    server {
        listen 80;

        # WebSocket 升级到特定上游组
        location /ws/ {
            proxy_pass http://ws_servers;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_read_timeout 3600s; # 长连接不超时
        }

        # 普通 API 请求
        location /api/ {
            proxy_pass http://api_servers;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # 失败重试（仅幂等方法 GET/HEAD）
            proxy_next_upstream error timeout http_502 http_503;
            proxy_next_upstream_tries 3;
            proxy_next_upstream_timeout 10s;
        }

        # 健康检查返回自定义状态码
        location /health {
            return 200 "OK";
        }
    }
}
```

### 一致性哈希 — 分布式缓存均衡

```go
// consistent-hash.go
package lb

import (
    "hash/crc32"
    "sort"
    "strconv"
    "sync"
)

type ConsistentHash struct {
    mu        sync.RWMutex
    hashRing  []uint32          // 排序的哈希值环
    hashMap   map[uint32]string // hash → 节点名
    vNodeCount int              // 每物理节点的虚拟节点数
}

func NewConsistentHash(vNodeCount int) *ConsistentHash {
    return &ConsistentHash{
        hashMap:    make(map[uint32]string),
        vNodeCount: vNodeCount,
    }
}

// 添加节点（含虚拟节点）
func (ch *ConsistentHash) AddNode(node string) {
    ch.mu.Lock()
    defer ch.mu.Unlock()

    for i := 0; i < ch.vNodeCount; i++ {
        // vNode name: "node1#0", "node1#1", ...
        vNodeKey := node + "#" + strconv.Itoa(i)
        hash := crc32.ChecksumIEEE([]byte(vNodeKey))
        ch.hashRing = append(ch.hashRing, hash)
        ch.hashMap[hash] = node
    }
    sort.Slice(ch.hashRing, func(i, j int) bool {
        return ch.hashRing[i] < ch.hashRing[j]
    })
}

// 查找 key 对应的节点
func (ch *ConsistentHash) GetNode(key string) string {
    ch.mu.RLock()
    defer ch.mu.RUnlock()

    if len(ch.hashRing) == 0 {
        return ""
    }

    hash := crc32.ChecksumIEEE([]byte(key))

    // 二分查找第一个 >= hash 的位置
    idx := sort.Search(len(ch.hashRing), func(i int) bool {
        return ch.hashRing[i] >= hash
    })

    // 环状结构：超出末尾则回到第一个
    if idx == len(ch.hashRing) {
        idx = 0
    }

    return ch.hashMap[ch.hashRing[idx]]
}

// 移除节点
func (ch *ConsistentHash) RemoveNode(node string) {
    ch.mu.Lock()
    defer ch.mu.Unlock()

    newRing := make([]uint32, 0)
    for _, h := range ch.hashRing {
        if ch.hashMap[h] != node {
            newRing = append(newRing, h)
        } else {
            delete(ch.hashMap, h)
        }
    }
    ch.hashRing = newRing
}

// 实际使用示例：按 contract address hash 到固定消费者
func routeContract(contractAddr string) string {
    ch := NewConsistentHash(150) // 150 虚拟节点 = 标准差 < 5%
    ch.AddNode("consumer-1")
    ch.AddNode("consumer-2")
    ch.AddNode("consumer-3")
    return ch.GetNode(contractAddr)
    // 同一 contract address 永远路由到同一 consumer
}
```

**一致性哈希的负载标准差**：
- 1 个虚拟节点/物理节点：标准差 ~25%（非常不均匀）
- 150 个虚拟节点/物理节点：标准差 ~5%（基本均匀）
- 1000 个虚拟节点/物理节点：标准差 ~2%（非常均匀）

### 最少连接算法（Least Connections）

```typescript
// least-connections.ts
class LeastConnectionBalancer {
  private servers: Server[];
  private connections: Map<string, number> = new Map();

  constructor(servers: Server[]) {
    this.servers = servers;
    servers.forEach(s => this.connections.set(s.id, 0));
  }

  // O(n) 遍历找最少连接——适合小规模（<100 服务器）
  getServer(): Server {
    let minServer = this.servers[0];
    let minConns = this.connections.get(minServer.id)!;

    for (const server of this.servers) {
      const conns = this.connections.get(server.id)!;
      // 同时考虑权重：有效连接数 = 连接数 / 权重
      const effectiveConns = conns / server.weight;
      const minEffective = minConns / minServer.weight;
      if (effectiveConns < minEffective) {
        minServer = server;
        minConns = conns;
      }
    }

    this.connections.set(minServer.id, minConns + 1);
    return minServer;
  }

  releaseConnection(serverId: string) {
    const current = this.connections.get(serverId) || 0;
    this.connections.set(serverId, Math.max(0, current - 1));
  }
}

// 加权最少连接 = 连接数 / 权重，选最小的
```

### 负载均衡算法对比

| 算法 | 原理 | 适用场景 | 缺点 |
|------|------|---------|------|
| 轮询（Round Robin） | 依次分配 | 同质服务器 | 不考虑负载差异 |
| 加权轮询 | 按权重比例分配 | 异质服务器 | 连续请求可能打到同一台 |
| 最少连接 | 选连接数最小的 | 长连接场景（WebSocket、gRPC） | 需要维护连接计数 |
| 一致性哈希 | hash(key) 映射到环 | 缓存集群、分区消费 | 需虚拟节点保证均匀 |
| 随机 | 随机选一台 | 简单场景 | 分布不够均匀 |
| 最快响应 | 选最近响应最快的 | 跨地域部署 | 需要持续测量延迟 |

## 核心原理

### 一致性哈希：分布式路由的数学基础

一致性哈希不是简单的 `hash(key) % N`。它的核心是**哈希环 + 虚拟节点**。

**第 1 层：为什么不能用取模？**

`hash(key) % N` 的致命问题：当 N 从 5 变为 6，几乎所有 Key 的映射都改变——触发缓存**雪崩**。一致性哈希将节点和 Key 都映射到同一个哈希环上（范围 0 ~ 2^32-1），Key 找到顺时针第一个节点。当节点增删时，只影响相邻节点上的 Key 分布。

**第 2 层：虚拟节点解决倾斜**

3 个物理节点在哈希环上的分布极不均匀——某个节点可能承担 3 倍于其他节点的负载。引入 150+ 个虚拟节点（每个物理节点映射为 50+ 个虚拟节点散落在环上），负载标准差从 ~30% 降至 < 5%。

**第 3 层：四层 vs 七层负载均衡**

```mermaid
graph TD
    subgraph 客户端
    C[Client]
    end
    
    subgraph L4 LB
    L4[L4 LB<br/>Nginx Stream / HAProxy<br/>TCP/UDP 层]
    end
    
    subgraph L7 LB
    L7[L7 LB<br/>Nginx HTTP / Envoy<br/>HTTP/gRPC 层]
    end
    
    subgraph 后端
    S1[Server 1]
    S2[Server 2]
    S3[Server 3]
    end
    
    C -->|"DNS → VIP"| L4
    L4 -->|"IP:Port 转发<br/>不看内容"| S1
    L4 -->|"NAT/DR/TUN"| S2
    
    C -->|"HTTP Host: api.example.com"| L7
    L7 -->|"按 URL 路径路由<br/>按 Cookie 粘性<br/>SSL 终结"| S2
    L7 -->|"按 Header 路由<br/>限流/鉴权"| S3
```

| 层级 | 操作对象 | 性能 | 功能 | gRPC 兼容 |
|------|---------|------|------|----------|
| L4 | IP:Port | 极高（内核级） | 仅转发 | ❌ (HTTP/2 长连接) |
| L7 | HTTP 内容 | 高（用户态） | 内容路由、SSL | ✅ (Envoy/Linkerd) |

> gRPC 使用 HTTP/2 长连接，L4 LB 只在连接建立时负载均衡一次——后续所有请求走同一连接。要让 gRPC 真正受益于负载均衡，必须用支持 HTTP/2 的 L7 LB 或客户端 LB（`dns:/// + round_robin`）。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| 四层 vs 七层负载均衡？ | L4 看 IP+Port，性能高、透明代理，适合 TCP 长连接和 gRPC；L7 看 HTTP Header/URL/Cookie，可以做内容路由、缓存、SSL 终结，性能略低 |
| 一致性哈希为什么需要虚拟节点？ | 物理节点太少（3-5 个）导致哈希环上分布不均匀，热点节点负载是其他节点的 2-3 倍；150+ 虚拟节点将标准差降到 < 5% |
| 加权轮询的权重如何计算？ | 基准测试确定单机 QPS 上限（如 1000 QPS），期望分配比例 1000:2000:3000 → 权重 1:2:3；定期更新（服务器性能随负载变化） |
| 如何处理节点故障转移？ | 主动健康检查（定期 ping）+ 被动检测（连接失败）；max_fails + fail_timeout 自动剔除；熔断器配合 LB 更精细 |
| gRPC 负载均衡的特殊性？ | HTTP/2 长连接使 L4 LB 失效（连接建立后不再切换）；需用 L7 LB（Envoy/Linkerd）或客户端 LB（dns:// + round_robin） |
| 如何设计跨可用区的负载均衡？ | GeoDNS 就近解析 → 区域内 L4 LB → 服务网格 L7 LB；多活架构用最快响应策略，主备架构用主优先 + 故障切换 |

## 参考资料

- [NGINX 文档](https://nginx.org/en/docs/) — 反向代理与负载均衡配置
- [Envoy Proxy 文档](https://www.envoyproxy.io/docs) — 云原生 L7 代理，服务网格数据面
- [gRPC 负载均衡指南](https://grpc.io/docs/guides/load-balancing/) — 客户端 LB、Look-aside LB 模式
- [HAProxy 文档](https://www.haproxy.org/) — 高性能 TCP/HTTP 负载均衡器
- [Consistent Hashing 论文](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf) — 一致性哈希原始论文
