# gRPC 微服务通信

## 背景与痛点

gRPC 基于 HTTP/2 和 Protocol Buffers，是微服务间高性能通信的事实标准。在 Web3 场景中，gRPC 常用于节点 RPC（如 geth 的 eth.proto）、索引器间通信、以及跨语言微服务调用。常见痛点：

1. **Proto 文件管理混乱**：多个服务各自维护 proto 定义，类型不一致导致运行时错误；缺乏统一的 proto registry。
2. **负载均衡误区**：gRPC 的长连接特性使传统 L4 负载均衡失效（所有请求打到同一后端），需要 L7 负载均衡或客户端负载均衡。
3. **流式传输的心跳与重连**：Server Streaming 用于订阅新区块，连接断开后如何无缝恢复？
4. **拦截器链顺序**：鉴权→日志→限流→重试的顺序搞反，导致限流检查在鉴权之前，攻击者可绕过。
5. **二进制调试困难**：与 REST 的 JSON 不同，gRPC 二进制流无法用 curl 调试，需要 grpcurl/grpcui。

## 核心模块（含Demo代码）

### Proto 定义 — 服务契约

```go
// proto/event_indexer/v1/event_indexer.proto
syntax = "proto3";

package event_indexer.v1;

option go_package = "github.com/web3-kb/proto/event_indexer/v1;eventv1";

// 服务定义
service EventIndexer {
  // Unary RPC：单次请求-响应
  rpc GetEvents(GetEventsRequest) returns (GetEventsResponse);

  // Server Streaming RPC：服务端推送事件流
  rpc WatchEvents(WatchEventsRequest) returns (stream Event);

  // Client Streaming RPC：客户端批量提交事件
  rpc BatchIndex(BatchIndexRequest) returns (BatchIndexResponse);

  // Bidirectional Streaming RPC：双向流
  rpc SyncEvents(stream SyncRequest) returns (stream SyncResponse);
}

// 消息定义
message Event {
  uint64 block_number = 1;      // 字段编号不可变，添加新字段只能用新编号
  string tx_hash = 2;
  string contract_address = 3;
  string event_signature = 4;
  bytes  topic1 = 5;
  bytes  topic2 = 6;
  bytes  topic3 = 7;
  string data = 8;
  uint32 log_index = 9;
  int64  block_timestamp = 10;
}

message GetEventsRequest {
  string contract_address = 1;
  uint64 from_block = 2;
  uint64 to_block = 3;
  uint32 page_size = 4;
  string page_token = 5; // 游标分页
  repeated string event_signatures = 6; // 可以指定多个事件签名
}

message GetEventsResponse {
  repeated Event events = 1;
  string next_page_token = 2;
  uint64 total_count = 3;
}
```

**Proto 向后兼容规则**：
- 删除字段：标记 `reserved` 或注释 `// deprecated`
- 添加字段：使用新编号（永远不能复用旧编号）
- 修改类型：绝对禁止，只能添加新字段

### Go 服务端实现

```go
// internal/server/event_server.go
package server

import (
    "io"
    "github.com/web3-kb/proto/event_indexer/v1"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)

type EventServer struct {
    eventv1.UnimplementedEventIndexerServer // 嵌入默认实现，Proto 变更时不会因缺失方法编译失败
    indexer *IndexerService
    watcher *EventWatcher
}

// Unary RPC — 标准实现
func (s *EventServer) GetEvents(
    ctx context.Context,
    req *eventv1.GetEventsRequest,
) (*eventv1.GetEventsResponse, error) {
    if req.ContractAddress == "" {
        return nil, status.Error(codes.InvalidArgument, "contract_address required")
    }

    events, nextToken, total, err := s.indexer.Query(ctx, IndexerQuery{
        Contract:  req.ContractAddress,
        FromBlock: req.FromBlock,
        ToBlock:   req.ToBlock,
        PageSize:  req.PageSize,
        PageToken: req.PageToken,
    })
    if err != nil {
        return nil, status.Errorf(codes.Internal, "query failed: %v", err)
    }

    return &eventv1.GetEventsResponse{
        Events:        convertEvents(events),
        NextPageToken: nextToken,
        TotalCount:    total,
    }, nil
}

// Server Streaming — 推送实时事件
func (s *EventServer) WatchEvents(
    req *eventv1.WatchEventsRequest,
    stream eventv1.EventIndexer_WatchEventsServer,
) error {
    // 创建事件订阅
    sub := s.watcher.Subscribe(req.ContractAddress, req.EventSignatures)
    defer s.watcher.Unsubscribe(sub)

    for {
        select {
        case <-stream.Context().Done():
            // 客户端断开连接
            return nil
        case event := <-sub.Events:
            pbEvent := &eventv1.Event{
                BlockNumber:     event.BlockNumber,
                TxHash:          event.TxHash,
                ContractAddress: event.ContractAddress,
                EventSignature:  event.Signature,
            }
            if err := stream.Send(pbEvent); err != nil {
                if err == io.EOF {
                    return nil // 正常关闭
                }
                return status.Errorf(codes.Internal, "send error: %v", err)
            }
        }
    }
}
```

### 拦截器链 — 横切关注点

```go
// interceptor/chain.go
package interceptor

import (
    "context"
    "time"
    "google.golang.org/grpc"
)

// 一元拦截器链
func UnaryServerInterceptorChain(
    ctx context.Context,
    req interface{},
    info *grpc.UnaryServerInfo,
    handler grpc.UnaryHandler,
) (interface{}, error) {
    // 1. 日志（最早进入，最后离开）
    start := time.Now()
    defer func() {
        log.Printf("method=%s duration=%v", info.FullMethod, time.Since(start))
    }()

    // 2. 鉴权
    if err := authenticate(ctx); err != nil {
        return nil, err
    }

    // 3. 限流
    if !rateLimiter.Allow() {
        return nil, status.Error(codes.ResourceExhausted, "rate limit exceeded")
    }

    // 4. 超时控制
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()

    // 5. Panic 恢复
    defer func() {
        if r := recover(); r != nil {
            log.Printf("panic recovered: %v", r)
        }
    }()

    return handler(ctx, req)
}

// 流式拦截器
func StreamServerInterceptorChain(
    srv interface{},
    ss grpc.ServerStream,
    info *grpc.StreamServerInfo,
    handler grpc.StreamHandler,
) error {
    // 对 WatchEvents 做特殊超时处理
    if info.FullMethod == "/event_indexer.v1.EventIndexer/WatchEvents" {
        // 流式调用不设超时（可能无限推送）
        return handler(srv, ss)
    }
    return handler(srv, ss)
}
```

### 客户端负载均衡

```go
// client/loadbalancer.go
package client

import (
    "google.golang.org/grpc"
    "google.golang.org/grpc/resolver"
)

func NewLoadBalancedClient(serviceName string) (*grpc.ClientConn, error) {
    // 使用 DNS resolver + round_robin 策略
    conn, err := grpc.Dial(
        fmt.Sprintf("dns:///%s:50051", serviceName), // dns:// 触发 DNS resolver
        grpc.WithDefaultServiceConfig(`{"loadBalancingPolicy":"round_robin"}`),
        grpc.WithInsecure(),
        grpc.WithKeepaliveParams(keepalive.ClientParameters{
            Time:                10 * time.Second, // 每 10s 发心跳
            Timeout:             3 * time.Second,  // 心跳超时
            PermitWithoutStream: true,             // 无活跃流也发心跳
        }),
        // 自动重试（幂等方法才安全）
        grpc.WithDefaultServiceConfig(`{
            "methodConfig": [{
                "name": [{"service": "event_indexer.v1.EventIndexer"}],
                "retryPolicy": {
                    "maxAttempts": 3,
                    "initialBackoff": "0.1s",
                    "maxBackoff": "1s",
                    "backoffMultiplier": 2,
                    "retryableStatusCodes": ["UNAVAILABLE"]
                }
            }]
        }`),
    )
    return conn, err
}
```

**gRPC 负载均衡的关键点**：
- HTTP/2 长连接让 L4 LB 失效，必须使用 L7 LB（如 Envoy/Linkerd）或客户端 LB
- `dns:///service` 让 gRPC 客户端解析 DNS A 记录，在自己的连接池中 round-robin
- Kubernetes 中推荐用 Headless Service + gRPC 客户端 LB

## 核心原理

### gRPC 的 HTTP/2 多路复用：为什么比 REST 快 7-10x？

gRPC 的性能优势不是"二进制编码"带来的，真正的引擎是 **HTTP/2 的多路复用 + 头部压缩**。

**第 1 层：HTTP/2 单连接多路复用**

HTTP/1.1 的每个请求独占一个 TCP 连接（或有限连接池），存在**队头阻塞（Head-of-Line Blocking）**——前一个请求慢会阻塞后续请求。HTTP/2 在一个 TCP 连接上通过**Stream 帧**同时传输多个请求响应，每个 Stream 有独立的状态机。

```
HTTP/1.1 连接:
Client ──TCP 1──> Server (req1... 等待...)
Client ──TCP 2──> Server (req2... 等待...)
Client ──TCP 3──> Server (req3... 等待...)

HTTP/2 连接:
Client ──TCP 1──> Server
  ├─ Stream 1: req1 → resp1
  ├─ Stream 3: req2 → resp2  (req2 可能在 req1 之后发送，但先返回)
  └─ Stream 5: req3 → resp3
```

**第 2 层：HPACK 头部压缩**

REST API 的每个请求都携带完整的 HTTP Headers（Authorization, Content-Type, User-Agent 等），这些在多次请求中几乎不变。HPACK 通过静态表（61 个常见头部字段预定义） + 动态表（连接内学习）将头部压缩 80-90%。对于频繁的微服务间调用，这意味着显著减少带宽。

**第 3 层：Protocol Buffers 的编码优势**

```mermaid
sequenceDiagram
    participant Client as gRPC Client
    participant Stub as Generated Stub
    participant HTTP2 as HTTP/2 Transport
    participant Server as gRPC Server
    participant Service as Service Impl

    Client->>Stub: GetEvents(contract_addr, from_block)
    Stub->>Stub: proto.Marshal → 紧凑二进制
    Note over Stub: 字段编号替代字段名<br/>Varint 编码整数<br/>避免 JSON 冗余
    
    Stub->>HTTP2: NEW STREAM (HEADERS + DATA frames)
    Note over HTTP2: 单 TCP 连接<br/>多 Stream 并发
    
    HTTP2->>Server: Stream 到达
    Server->>Server: proto.Unmarshal
    Server->>Service: 调用实现
    
    Service-->>Server: EventList
    Server-->>HTTP2: HEADERS (trailers) + DATA frames
    HTTP2-->>Client: Stream 完成
    
    alt Server Streaming
        Service-->>Server: Event1
        Server-->>HTTP2: DATA frame (Event1)
        Service-->>Server: Event2
        Server-->>HTTP2: DATA frame (Event2)
        Server-->>HTTP2: HEADERS (EOF)
    end
```

> 四种 RPC 模式中，Server Streaming 对链上事件推送最有用：服务端作为一条 Stream 持续推送新区块事件，客户端无需轮询。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| gRPC vs REST 如何选择？ | 微服务内部通信用 gRPC（性能、类型安全、流式传输）；对外开放 API 用 REST（调试友好、HTTP 生态成熟）或 gRPC-Gateway（自动生成 REST 接口） |
| Proto3 的默认值陷阱？ | `int32` 默认 0，无法区分"未设置"和"设置为 0"；使用 `optional` 关键字或 `google.protobuf.WrapperValue` |
| 四种 RPC 模式的使用场景？ | Unary：查询/命令；Server Streaming：实时推送（新区块、价格）；Client Streaming：批量上传（日志、事件）；Bidi Streaming：实时双向（聊天、游戏状态同步） |
| gRPC 如何做超时控制？ | 客户端设置 `context.WithTimeout`，deadline 通过 gRPC metadata 传播到服务端，服务端 ctx.Done() 感知；流式 RPC 需注意避免死线过期中断推送 |
| 如何用 grpcurl 调试？ | `grpcurl -plaintext -d '{"contract_address":"0x..."}' localhost:50051 event_indexer.v1.EventIndexer/GetEvents`；需要服务端开启 reflection |
| gRPC 的流控机制？ | HTTP/2 flow control：接收方通过 WINDOW_UPDATE 帧告诉发送方还能接收多少数据；gRPC 应用层通过 StreamObserver 的 `onReady` 回调做背压 |

## 参考资料

- [gRPC 官方文档](https://grpc.io/docs/) — 概念、快速开始与多语言教程
- [Protocol Buffers 文档](https://protobuf.dev/overview/) — Proto3 语法、代码生成与最佳实践
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) — Unary / Server Streaming / Client Streaming / Bidi
- [gRPC-Go 实现](https://github.com/grpc/grpc-go) — Go 语言 gRPC 实现与示例
- [HTTP/2 RFC 7540](https://datatracker.ietf.org/doc/html/rfc7540) — HTTP/2 协议规范，gRPC 底层传输
- [gRPC-Gateway](https://github.com/grpc-ecosystem/grpc-gateway) — gRPC 自动生成 REST JSON API
