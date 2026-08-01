# RPC 节点（Geth / Erigon / MEV-Boost）

## 背景与痛点

RPC 节点是 Web3 基础设施的基石——没有可靠的 RPC，一切 dApp 都不可用。自建节点的核心痛点：

1. **同步时间的生死线**：Geth 全节点从创世区块同步需要 2-4 周（取决于硬件和网络），期间遇到状态损坏得重来。
2. **存储爆炸**：Geth 全归档节点需要 13+ TB SSD，且每月增长约 100-150GB——硬件成本月均数百美元。
3. **MEV 的暗池**：没有 MEV-Boost 的节点会错过大量 MEV 奖励，但不正确配置可能被 MEV 搜索者抢跑自己的交易。
4. **负载均衡困境**：多节点部署时，某些节点落后于链头（head lag），用户查询可能得到过期数据。
5. **状态管理**：Geth 的 LevelDB 状态存储会随时间碎片化，需要定期修剪（prune）或离线压缩。

## 核心模块（含Demo代码）

### Geth 部署与调优

```bash
# geth 启动参数（生产环境）
geth \
  # 网络与同步
  --mainnet \
  --syncmode=snap \                    # snap 同步（推荐，比 full 快 5x）
  --gcmode=full \                      # 完整垃圾回收

  # 存储优化
  --datadir=/data/geth \               # SSD 存储路径
  --cache=16384 \                      # 16GB 内存缓存（减少磁盘 I/O）
  --cache.trie.rejournal=60m \         # Trie 日志重写间隔
  --cache.preimages \                  # 保留 preimage（调试用）

  # 网络优化
  --maxpeers=100 \                     # 最大连接节点数
  --maxpendpeers=50 \                  # 最大待连接数
  --nat=extip:$(curl -s ifconfig.me) \ # 公网 IP（提高连接成功率）

  # RPC 配置
  --http \                             # 启用 HTTP-RPC
  --http.addr=0.0.0.0 \
  --http.port=8545 \
  --http.api=eth,net,web3,txpool,debug \
  --http.vhosts=* \                    # 允许跨域（生产需限制）
  --http.corsdomain=* \

  --ws \                               # 启用 WebSocket
  --ws.addr=0.0.0.0 \
  --ws.port=8546 \
  --ws.api=eth,net,web3 \

  # 验证者配置（如果做 PoS 验证者）
  --authrpc.addr=0.0.0.0 \             # Engine API（与 CL 通信）
  --authrpc.port=8551 \
  --authrpc.jwtsecret=/data/jwt.hex    # CL 通信认证
```

### Erigon — 高效客户端

```bash
# Erigon 的优势
# 1. 同步速度：从创世全同步约 3-5 天（vs Geth 2-4 周）
# 2. 磁盘占用：约 2TB（vs Geth 13TB+ 归档）
# 3. 查询性能：RPC 查询通常快 2-5x

erigon \
  --chain=mainnet \
  --datadir=/data/erigon \
  --private.api.addr=localhost:9090 \  # 内部 gRPC API

  # HTTP / WebSocket RPC
  --http \
  --http.addr=0.0.0.0 \
  --http.port=8545 \
  --http.api=eth,erigon,web3,net,debug,trace,txpool \
  --ws \

  # 内存
  --batchSize=512MB \                  # 批量提交大小
  --torrent.download.rate=64mb \       # BitTorrent 下载速率（Erigon 用 BT 同步历史数据）

  # 外部 CL（Prysm/Lighthouse）
  --externalcl                         # 使用外部共识层客户端
```

**Geth vs Erigon 对比**：

| 维度 | Geth | Erigon |
|------|------|--------|
| 同步时间（全节点） | 5-10 天 | 2-3 天 |
| 磁盘占用（归档） | 13TB+ | 2TB |
| RPC 查询延迟 | 中 | 低（优化的 MDBX 存储） |
| 社区支持 | 最大 | 快速增长 |
| 调试 API (trace_) | 支持 | 支持 |
| 选择建议 | 默认选择，生态最成熟 | 新节点首选，存储/速度优势明显 |

### MEV-Boost — 捕获 MEV 奖励

```bash
# mev-boost 配置
# 架构：Geth (EL) ← Engine API → Lighthouse (CL) → MEV-Boost → MEV Relays

# 1. 启动 MEV-Boost
mev-boost \
  -mainnet \
  -addr 0.0.0.0:18550 \
  -relays https://0xac6e77dfe25ecd6110b8e780608cce0dab71fdd5ebea22a16c0205200f2f8e2e3ad3b71d3499c54ad14d6c21b41a37ae@boost-relay.flashbots.net,https://0xad0a8bb54565c2211cee576349f2e9397b8e1a6b69aa134b4e4c2a9ddc4b2c44a33243a007da9e4d1fac56b3f29b6186@bloxroute.max-profit.blxrbdn.com \
  -min-bid 0.05 \                      # 最低出价 0.05 ETH
  -log-json

# 2. Lighthouse (CL) 配置
lighthouse bn \
  --network mainnet \
  --execution-endpoint http://localhost:8551 \
  --execution-jwt /data/jwt.hex \
  --builder http://localhost:18550 \   # 连接到 MEV-Boost
  --http \
  --checkpoint-sync-url https://sync-mainnet.beaconcha.in
```

```yaml
# docker-compose.yml — 全栈部署
version: '3.8'
services:
  geth:
    image: ethereum/client-go:latest
    volumes:
      - /data/geth:/root/.ethereum
    command:
      - --mainnet
      - --syncmode=snap
      - --http
      - --http.addr=0.0.0.0
      - --http.port=8545
      - --http.api=eth,net,web3
      - --ws
      - --authrpc.addr=0.0.0.0
      - --authrpc.port=8551
      - --authrpc.jwtsecret=/jwt.hex
    ports:
      - "8545:8545"
      - "8546:8546"
      - "30303:30303"
      - "30303:30303/udp"

  lighthouse:
    image: sigp/lighthouse:latest
    volumes:
      - /data/lighthouse:/root/.lighthouse
      - /data/jwt.hex:/jwt.hex
    command:
      - lighthouse
      - bn
      - --network=mainnet
      - --execution-endpoint=http://geth:8551
      - --execution-jwt=/jwt.hex
      - --checkpoint-sync-url=https://sync-mainnet.beaconcha.in
      - --http
      - --http-address=0.0.0.0
      - --http-port=5052
    ports:
      - "5052:5052"
      - "9000:9000"
```

### RPC 节点负载均衡

```text
# nginx-rpc-lb.conf
upstream rpc_backend {
    # 加权：性能好的节点权重高
    server rpc-erigon-1:8545 weight=5;
    server rpc-erigon-2:8545 weight=5;
    server rpc-geth-1:8545   weight=3;
    server rpc-infura:8545   weight=1 backup; # 备份（付费端点）

    # 健康检查：每隔 10s 检查一次
    # 提取最新区块号，差距 > 10 块则标记为不健康
}

server {
    listen 8545;

    location / {
        proxy_pass http://rpc_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # 超时：某些 RPC 调用（eth_getLogs）可能耗时较长
        proxy_read_timeout 30s;
        proxy_connect_timeout 5s;
    }
}
```

### 节点健康监控

```go
// node-monitor.go
package monitor

import (
    "context"
    "math/big"
    "sync"
    "time"
)

type NodeHealth struct {
    URL            string
    IsHealthy      bool
    BlockNumber    uint64
    HeadLag        int64      // 与最高区块的差距
    PeerCount      int
    ResponseTime   time.Duration
    LastCheckedAt  time.Time
}

func (m *Monitor) CheckAllNodes() map[string]NodeHealth {
    nodes := m.getNodes()
    var (
        mu      sync.Mutex
        results = make(map[string]NodeHealth)
        wg      sync.WaitGroup
    )

    for _, node := range nodes {
        wg.Add(1)
        go func(n Node) {
            defer wg.Done()

            start := time.Now()
            health := NodeHealth{URL: n.URL, LastCheckedAt: time.Now()}

            client, err := rpc.DialContext(context.Background(), n.URL)
            if err != nil {
                health.IsHealthy = false
                mu.Lock()
                results[n.URL] = health
                mu.Unlock()
                return
            }
            defer client.Close()

            // 并发检查多项指标
            var (
                blockNum     uint64
                peerCount    uint64
                syncProgress *ethereum.SyncProgress
            )

            err1 := client.CallContext(ctx, &blockNum, "eth_blockNumber")
            err2 := client.CallContext(ctx, &peerCount, "net_peerCount")
            err3 := client.CallContext(ctx, &syncProgress, "eth_syncing")

            health.ResponseTime = time.Since(start)

            if err1 == nil {
                health.BlockNumber = blockNum
            }
            if err2 == nil {
                health.PeerCount = int(peerCount)
            }
            // syncing != nil 表示正在同步中
            if err3 == nil && syncProgress != nil {
                health.IsHealthy = false // 同步中的节点不健康
            } else {
                health.IsHealthy = err1 == nil
            }

            mu.Lock()
            results[n.URL] = health
            mu.Unlock()
        }(node)
    }
    wg.Wait()

    // 计算 Head Lag
    var maxBlock uint64
    for _, h := range results {
        if h.BlockNumber > maxBlock {
            maxBlock = h.BlockNumber
        }
    }
    for k, h := range results {
        h.HeadLag = int64(maxBlock) - int64(h.BlockNumber)
        results[k] = h
    }

    return results
}
```

## 核心原理

### JSON-RPC 协议与以太坊执行层架构

以太坊 RPC 不是简单的 HTTP API，其底层是**执行层（EL）+ 共识层（CL）** 的分离架构。

**第 1 层：JSON-RPC 协议规范**

以太坊 RPC 严格遵循 JSON-RPC 2.0 规范。每个请求是独立的、无状态的，节点对 `eth_call`（模拟执行）和 `eth_sendRawTransaction`（广播交易）的处理路径完全不同：

- `eth_call`：在本地 EVM 中模拟执行，不广播，不消耗 Gas，不改变链上状态
- `eth_estimateGas`：模拟执行并测量 Gas 消耗
- `eth_sendRawTransaction`：验证签名 → 加入 txpool → 广播到 P2P 网络

**第 2 层：EL + CL 分离架构 (Post-Merge)**

```
┌──────────────────────────────────────────┐
│           共识层 (Consensus Layer)        │
│     Prysm / Lighthouse / Teku / Nimbus   │
│                                          │
│  - 管理验证者（Proposer + Attestation）   │
│  - 运行 Casper FFG 共识                   │
│  - 通过 Engine API 驱动执行层             │
└────────────┬─────────────────────────────┘
             │ Engine API (JWT 认证)
┌────────────▼─────────────────────────────┐
│           执行层 (Execution Layer)         │
│     Geth / Nethermind / Erigon / Reth    │
│                                          │
│  - 执行交易 (EVM)                         │
│  - 维护状态树 (MPT)                        │
│  - 暴露 JSON-RPC 接口                     │
│  - 管理 txpool                            │
└──────────────────────────────────────────┘
```

**第 3 层：节点同步全过程**

```mermaid
sequenceDiagram
    participant Node as 新节点
    participant P2P as P2P 网络
    participant Peer as 对等节点
    participant DB as 本地数据库

    Node->>P2P: 启动 → 发现对等节点 (Discv5)
    P2P-->>Node: 返回 Peer 列表
    
    Note over Node: Snap Sync (Geth 推荐)
    Node->>Peer: GetBlockHeaders (最新区块头)
    Peer-->>Node: 区块头列表
    Node->>Peer: GetNodeData (状态 Trie 节点)
    Note over Peer: 仅发送最新状态的<br/>Trie 节点数据
    Peer-->>Node: 状态节点 (约 50GB)
    
    Node->>DB: 写入状态数据到 LevelDB/MDBX
    Note over DB: 状态数据占总存储 ~70%
    
    Node->>Peer: GetBlockBodies (完整区块体)
    Peer-->>Node: 区块体 (交易列表)
    Node->>Node: 本地验证 Merkle Proof
    
    Note over Node: 同步完成，开始接收新区块
    Node->>P2P: 订阅新区块广播 (eth/68)
    Node->>Node: 执行新区块 → 更新状态
```

> 三种同步模式中，Snap Sync 是最佳平衡：比 Full Sync 快 10x（跳过历史状态 Trie），比 Light Sync 更自主（拥有完整区块数据，可独立验证交易）。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| Geth 的三种同步模式？ | Full：下载所有区块 + 状态（500GB+）；Snap：快速同步状态 + 完整区块体（500GB，推荐）；Light：只下载区块头，依赖全节点提供数据（不推荐用于 RPC） |
| MEV-Boost 的工作流程？ | 验证者出块时：CL 通过 MEV-Boost 向多个 Relay 请求区块 → Relay 聚合 Builder 的 bid → 验证者选择最高 bid → 签署并广播区块 → Builder 获得 MEV，验证者获得部分奖励 |
| 如何设计高可用的 RPC 集群？ | 多节点（至少 3 个，分布不同机房） + 负载均衡 + 健康检查（检查 block lag）+ 读写分离（查询走快节点，交易广播走多个节点）+ Fallback（付费 RPC 兜底） |
| Erigon vs Geth 的技术区别？ | Erigon 使用 MDBX（LMDB fork）作为状态数据库，Stage-Based 同步架构，BitTorrent 下载历史数据；Geth 使用 LevelDB + 树形状态 Trie |
| 节点 Disk I/O 优化？ | 必须使用 NVMe SSD（SATA SSD 同步慢 3x+）；Geth cache 设置物理内存的 50%；定期 prune（geth snapshot prune-state）；Erigon 自带高效存储 |
| 如何保护私有 RPC 节点不被滥用？ | 防火墙 IP 白名单、JWT 认证（--authrpc.jwtsecret）、Nginx 限流 + 按 IP/API Key 鉴权、eth_call 和 eth_getLogs 单体限额、监控异常调用模式 |

## 参考资料

- [Geth 官方文档](https://geth.ethereum.org/docs) — go-ethereum 客户端配置与运维
- [Erigon 执行客户端](https://github.com/ledgerwatch/erigon) — 高效以太坊客户端，Stage-Based 同步
- [Ethereum 节点与客户端](https://ethereum.org/en/developers/docs/nodes-and-clients/) — 以太坊官方节点指南
- [Ethereum Engine API 规范](https://ethereum.github.io/execution-apis/api-documentation/) — 执行层 API 标准
- [MEV-Boost](https://github.com/flashbots/mev-boost) — PBS (Proposer-Builder Separation) 中间件
- [Ethereum JSON-RPC 规范](https://ethereum.org/en/developers/docs/apis/json-rpc/) — eth_* 接口标准
