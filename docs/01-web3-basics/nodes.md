# 以太坊节点类型深度解析：Full Node、Archive Node、Light Node

## 背景与痛点

以太坊是一个由数千个节点组成的去中心化 P2P 网络。每个节点运行客户端软件（如 geth、reth、Nethermind），但并非所有节点都存储相同的数据量。根据存储需求和功能定位，节点分为三种核心类型。

**为什么你需要理解节点类型？**

- **成本决策**：运行一个 Archive Node 需要 ~13TB 存储（2025 年），而 Full Node 仅需 ~1TB。选错意味着每月几百美元的成本差异。
- **应用场景匹配**：做链上数据分析需要 Archive Node（查询历史状态），而运行 DApp 后端只需 Full Node 或甚至托管服务。
- **去中心化理解**：Light Node 让手机也能参与以太坊网络验证——这是区块链可扩展性的关键拼图。
- **面试高频**："Full Node 和 Archive Node 有什么区别？" 是几乎所有 Web3 后端/基础设施岗的必问题。

掌握节点类型后，你能正确评估托管服务定价、设计索引器架构、理解以太坊状态膨胀问题的根源。

## 学习路线图

以下是节点类型知识模块的学习路径：

```mermaid
graph TD
    FULL["🖥️ Full Node<br/><small>同步模式·存储·API</small>"]
    ARCHIVE["🗄️ Archive Node<br/><small>历史状态·数据分析</small>"]
    LIGHT["📱 Light Node<br/><small>轻客户端·LES协议</small>"]
    NaaS["☁️ 节点即服务<br/><small>Infura·Alchemy·QuickNode</small>"]

    FULL --> ARCHIVE
    FULL --> LIGHT
    ARCHIVE --> NaaS
    LIGHT --> NaaS

    style FULL fill:#4ade80,color:#000
    style ARCHIVE fill:#60a5fa,color:#000
    style LIGHT fill:#f59e0b,color:#000
    style NaaS fill:#a78bfa,color:#000
```

> **学习路径说明**：Full Node 是所有节点类型的基础（绿色），Archive Node（蓝色）和 Light Node（黄色）是其两种方向延伸——前者追求完整历史，后者追求轻量便携。节点即服务（紫色）是生产环境的实践选择。

| 序号 | 模块 | 预计阅读 | 难度 | 面试频率 |
|:---:|------|:------:|:---:|:---:|
| 1 | Full Node 详解 | ~20 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 2 | Archive Node 详解 | ~15 min | ⭐⭐⭐ | 🔥🔥🔥🔥 |
| 3 | Light Node 详解 | ~15 min | ⭐⭐⭐⭐ | 🔥🔥🔥 |
| 4 | 三种节点对比 | ~5 min | ⭐⭐ | 🔥🔥🔥🔥🔥 |
| 5 | 节点即服务 (NaaS) | ~10 min | ⭐⭐ | 🔥🔥🔥 |

---

## 核心模块

### 1. Full Node 详解

Full Node 是以太坊网络的**标准全节点**——它存储完整的区块链数据并验证所有区块和交易。与 Bitcoin 的 Full Node 不同，以太坊 Full Node 默认会修剪（prune）历史状态。

#### 1.1 Full Node 存储什么？

```
┌─────────────────────────────────────────────┐
│            Full Node 存储内容                 │
├─────────────────┬───────────────────────────┤
│  完整区块数据     │  所有区块头 + 区块体        │
│  完整交易数据     │  所有历史交易的收据          │
│  当前状态         │  最新 128 个区块的状态       │
│  不存储          │  历史状态（state trie 历史）  │
└─────────────────┴───────────────────────────┘
```

**关键点**：Full Node 可以重放所有交易来验证链的正确性，但**不能查询任意历史高度的账户余额**（例如"区块 #12,000,000 时 Vitalik 的地址有多少 ETH"），因为历史状态已被修剪。

#### 1.2 同步模式 (Sync Modes)

以太坊客户端支持多种同步策略，在速度、存储和安全性之间做权衡：

| 同步模式 | 客户端 | 存储需求 | 同步时间 | 信任假设 |
|---------|--------|:------:|:------:|------|
| **Snap Sync** | geth (默认) | ~1TB | ~12 小时 | 信任 PoS 最终性 |
| **Full Sync** | geth (--syncmode full) | ~1.2TB | ~2-4 周 | 信任程度最低 |
| **Light Sync** | geth (--syncmode light) | ~500MB | ~1 小时 | 信任多数诚实全节点 |

**Snap Sync**（geth 默认，2021 年后）：
```bash
# Snap Sync：快速同步——下载状态快照 + 验证 PoW/PoS 链
geth --syncmode snap

# 原理：
# 1. 下载区块头 → 验证 PoW/PoS 共识
# 2. 请求最新状态 trie 的快照（state snapshot）
# 3. 从快照点开始执行新区块
# 优势：12-24 小时完成，<1TB 存储
# 劣势：依赖快照提供方数据正确（但仍验证共识层）
```

**Full Sync**（经典模式，极其耗时）：
```bash
# Full Sync：从头执行每一笔交易，重建所有历史状态
geth --syncmode full

# 原理：
# 1. 从创世区块下载所有区块
# 2. 逐一执行每笔交易，构建 state trie
# 3. 验证所有状态转换
# 优势：完全自我验证，不信任任何外部数据
# 劣势：需要 2-4 周时间，CPU 密集型
```

实际场景中，几乎没人再使用 Full Sync——即使是最严格的场景也会先用 Snap Sync 快速追上，因为 PoS 最终性和状态根已经提供了足够的安全保证。

#### 1.3 运行 Full Node 的硬件需求（2025 年）

```bash
# 推荐配置（自建节点）
CPU:   4 核现代处理器（AMD Zen3+ 或 Intel 12代+）
RAM:   16GB（建议 32GB）
SSD:   2TB NVMe（读写速度 >3000 MB/s）
网络:  25 Mbps 专线（不限流量）

# 最低配置
CPU:   2 核
RAM:   8GB
SSD:   1TB（不建议，很快会满）
网络:  8 Mbps
```

⚠️ **关键瓶颈是 IOPS 而不是容量**——以太坊状态数据库有数十亿个键值对，NVMe SSD 是刚需。SATA SSD 或 HDD 会导致节点永远追不上最新区块。

#### 1.4 Full Node 的 JSON-RPC API

Full Node 提供完整的 JSON-RPC API，是 DApp 后端的核心基础设施：

```javascript
// eth_call — 执行只读调用（不消耗 gas）
const balance = await provider.call({
  to: "0xERC20...",
  data: "0x70a08231..." // balanceOf(address)
});

// eth_getBalance — 查询当前余额
const bal = await provider.getBalance("0xAddress...");

// eth_getTransactionReceipt — 获取交易收据（含 logs）
const receipt = await provider.getTransactionReceipt(txHash);

// eth_getLogs — 查询事件日志（Full Node 支持所有历史日志）
const logs = await provider.getLogs({
  address: "0xContract...",
  fromBlock: 10000000,
  toBlock: 20000000,
  topics: [transferEventSig]
});
```

**Full Node 不能做什么**：
- `eth_getBalance(address, blockNumber)` — **不支持**。这是 Archive Node 专属能力。
- `eth_call(tx, blockNumber)` 指定任意历史区块 — **不支持**。只能用于 latest/pending。
- 查询历史状态的 storage slot — **不支持**。

---

### 2. Archive Node 详解

Archive Node 是 Full Node 的**超集**——它保留了**所有历史区块的完整状态**（state trie 的快照），而不仅是最新状态。

#### 2.1 Archive Node 与 Full Node 的本质区别

```
Full Node 状态存储模型：
┌──────┬──────┬──────┬──────┬──────┐
│ B#100│ B#101│ B#102│ B#103│ B#104│  ← 历史区块（头+体+收据保留）
└──────┴──────┴──────┴──────┴──────┘
                                    ↓
                              ┌──────────┐
                              │ Latest   │  ← 只有最新 128 个区块的状态
                              │ State    │
                              └──────────┘

Archive Node 状态存储模型：
┌──────┬──────┬──────┬──────┬──────┐
│ B#100│ B#101│ B#102│ B#103│ B#104│  ← 历史区块（完整保留）
└──────┴──────┴──────┴──────┴──────┘
  ↓State  ↓State  ↓State  ↓State  ↓State

   每个区块的状态 trie 都完整保存！
```

**一句话总结**：Full Node 告诉你"现在账户 A 有多少钱"；Archive Node 还能告诉你"3 年前的区块 12M 时账户 A 有多少钱"。

#### 2.2 存储需求演进

| 年份 | Archive Node 大小 | Full Node 大小 | 倍数 |
|------|:--:|:--:|:--:|
| 2021 | ~6 TB | ~400 GB | 15x |
| 2023 | ~12 TB | ~700 GB | 17x |
| 2025 | ~16 TB | ~1 TB | 16x |

Archive 存储增速远超 Full Node——因为每个区块都在产生新的状态条目，而修剪只影响 Full Node。

```bash
# 运行 Archive Node（以 geth 为例）
geth --syncmode full --gcmode archive

# --gcmode archive：禁用状态垃圾回收
# 默认 gcmode=full 会修剪历史状态
# archive 模式永不删除任何状态 trie 节点

# 或者使用 Erigon —— 专为 Archive 优化的客户端
erigon --prune=disabled
# Erigon 的 Archive 比 geth 节省 30-40% 磁盘空间
```

#### 2.3 Archive Node 的使用场景

**✅ 适用场景**：

```solidity
// 场景1: 链上数据分析 / 审计
// 需要查询历史账户余额、存储快照
// 例如："某黑洞地址在 2022 年 5 月 1 日的 USDT 余额是多少？"

// 场景2: 合规与税务报告
// 需要精确的历史快照来生成税务报表

// 场景3: MEV 研究
// 需要回放历史区块来分析三明治攻击
```

**❌ 不适用场景**：

```solidity
// DApp 后端 —— Full Node 就够了
// 普通交易发送 —— Full Node 就够了
// 合约调用 —— Full Node 就够了
```

```javascript
// Archive Node 独有能力示例
// 查询任意历史高度的余额
const historicalBalance = await provider.send("eth_getBalance", [
  "0xVitalik...",
  "0xABCDEF" // 区块号或哈希
]);

// 在历史区块上执行只读调用
const historicalCall = await provider.send("eth_call", [
  { to: "0xUniswapV2...", data: "0x..." },
  "0xABCDEF" // 历史区块
]);

// 查询历史 storage slot
const slot = await provider.send("eth_getStorageAt", [
  "0xContract...",
  "0xSlotPosition...",
  "0xABCDEF" // 历史区块
]);
```

---

### 3. Light Node 详解

Light Node（轻节点/轻客户端）是区块链可扩展性愿景的关键拼图——它让资源受限的设备（手机、浏览器、IoT）也能**独立验证**以太坊状态，无需信任中心化 RPC 提供商。

#### 3.1 轻客户端原理

```
Full Node:                     Light Node:
┌─────────────────────┐       ┌─────────────────────┐
│ Block Headers ✓      │       │ Block Headers ✓      │
│ Block Bodies ✓       │       │ Block Bodies ✗       │
│ State Trie ✓         │       │ State Trie ✗         │
│ Transaction Receipts ✓│       │ Merkle Proofs (按需)  │
│ 存储: ~1TB            │       │ 存储: ~500MB          │
└─────────────────────┘       └─────────────────────┘
                                        │
                              向 Full Node 请求 Merkle Proof
                              本地验证 Header → 不信任数据提供方
```

**核心思想**：轻节点下载并验证所有**区块头**（包含 stateRoot、txRoot、receiptRoot），但**不下载**区块体和状态。当需要验证某条数据时（如账户余额），它向全节点请求 Merkle Proof，然后用自己的区块头中的 stateRoot 本地验证。

```mermaid
graph LR
    subgraph Light["Light Node"]
        Headers[区块头链]
        Verify[本地验证]
    end
    
    subgraph Full["Full Node"]
        State[完整状态 Trie]
        Proof[生成 Merkle Proof]
    end
    
    Light -->|"请求: 账户 A 的余额"| Full
    Full -->|"返回: balance + Merkle Proof"| Light
    Verify -->|"verify(proof, stateRoot)"| Pass[✅ 验证通过]
    
    style Light fill:#f59e0b,color:#000
    style Full fill:#4ade80,color:#000
```

#### 3.2 LES 协议（Light Ethereum Subprotocol）

LES 是轻节点与全节点通信的 P2P 子协议：

```
LES 请求类型：
├── GetBlockHeaders     → 获取区块头
├── GetBlockBodies      → 获取区块体（可选）
├── GetReceipts         → 获取交易收据
├── GetProofs           → 获取账户/存储的 Merkle Proof
├── GetHelperTrieProofs → 获取辅助 trie 证明
└── SendTx              → 发送交易
```

```bash
# 运行 Light Node（geth）
geth --syncmode light

# 轻节点启动流程：
# 1. 发现 LES 服务器（以太坊网络中的全节点）
# 2. 下载最近 epoch 的区块头
# 3. 验证 PoS 签名（验证者签名链）
# 4. 就绪：可查询账户余额/发送交易

# 资源占用：
# - 磁盘：~500 MB
# - 内存：~200 MB
# - 带宽：~5 MB/天
# - 启动时间：~5 分钟
```

#### 3.3 Light Node 的安全模型

Light Node 的安全假设与 Full Node 不同：

| 安全属性 | Full Node | Light Node |
|---------|:---:|:---:|
| 需要信任全节点提供的数据 | ❌ 自己验证一切 | ✅ 但通过 Merkle Proof 验证 |
| 可以检测无效区块 | ✅ | ❌ 需要诚实全节点的欺诈证明 |
| 可以检测数据隐藏攻击 | ✅ | ⚠️ 部分（需 fraud proof） |
| 拒绝错误余额证明 | ✅ | ✅（Merkle Proof 不可伪造） |
| 遭受日蚀攻击风险 | 低 | 中（连接数少） |

Light Node 的信任模型是 **"信任多数诚实全节点"**：
- 数据**完整性**可验证（Merkle Proof 是密码学保证）
- 数据**可用性**依赖全节点诚实提供数据
- 全节点隐藏数据时，Light Node 无法区分"数据不存在"和"节点不给我"

#### 3.4 现代轻客户端进展

```solidity
// 2023-2025 轻客户端重大进展：

// 1. Altair 升级引入 Sync Committee
//    轻节点只需验证 512 个验证者的签名（而非几十万）
//    签名聚合使验证成本降低 1000 倍

// 2. Helios（a16z 的 Rust 轻客户端）
//    可直接在浏览器 WASM 中运行
//    验证 PoS 共识 + 查询状态
//    对 RPC 提供商的信任最小化

// 3. Portal Network（以太坊无状态愿景）
//    分布式存储历史数据 + 状态
//    轻节点从 Portal 网络获取证明，不依赖单一全节点
```

---

### 4. 三种节点对比总表

| 维度 | Full Node | Archive Node | Light Node |
|------|-----------|-------------|------------|
| **存储（2025）** | ~1 TB | ~16 TB | ~500 MB |
| **同步时间** | ~12h (snap) / 2-4w (full) | ~2-3 个月 | ~5 min |
| **硬件成本/月** | $80-150（VPS） | $500-1000（裸金属） | $5-10（VPS） |
| **eth_getBalance(历史)** | ❌ | ✅ | ⚠️ 需要 Merkle Proof |
| **eth_call(历史)** | ❌ | ✅ | ⚠️ 需要 Merkle Proof |
| **eth_getLogs(历史)** | ✅（收据存在） | ✅ | ⚠️ 需要 Merkle Proof |
| **发送交易** | ✅ | ✅ | ✅（中继到全节点） |
| **独立验证全部数据** | ✅ | ✅ | ❌（依赖诚实多数） |
| **DApp 后端** | ✅ 推荐 | ❌ 过度 | ❌ 功能不足 |
| **链上分析** | ❌ | ✅ 推荐 | ❌ |
| **移动端/嵌入式** | ❌ | ❌ | ✅ 推荐 |
| **带宽消耗** | ~50 GB/月 | ~100 GB/月 | ~150 MB/月 |

---

### 5. 节点即服务 (Node-as-a-Service, NaaS)

自建节点成本高、维护复杂，生产环境中大量团队使用托管节点服务。

#### 5.1 主流 NaaS 提供商对比

| 特性 | Infura | Alchemy | QuickNode |
|------|--------|---------|-----------|
| **免费额度** | 100K 请求/天 | 300M CU/月 | 20M 请求/月 |
| **Archive 支持** | ✅（付费） | ✅（付费） | ✅（付费） |
| **WebSocket** | ✅ | ✅ | ✅ |
| **Trace API** | ✅（付费） | ✅ | ✅ |
| **Debug API** | ❌ | ✅ | ✅ |
| **专用节点** | ❌ | ✅（Growth+） | ✅（Pro+） |
| **多链支持** | ETH + L2 | ETH + L2 + Solana | 30+ 链 |
| **定价（入门）** | $50/月 | $49/月 | $49/月 |
| **定价（团队）** | $200-1000/月 | $199-999/月 | $399-999/月 |
| **SLA** | 99.95% | 99.95% | 99.9% |

```javascript
// 三大提供商的初始化方式对比

// Infura
const { ethers } = require("ethers");
const infura = new ethers.InfuraProvider("mainnet", "YOUR_API_KEY");

// Alchemy
const { Alchemy, Network } = require("alchemy-sdk");
const alchemy = new Alchemy({
  apiKey: "YOUR_API_KEY",
  network: Network.ETH_MAINNET
});

// QuickNode
const provider = new ethers.JsonRpcProvider(
  "https://YOUR_ENDPOINT.quiknode.pro/YOUR_TOKEN/"
);
```

#### 5.2 NaaS vs 自建：决策框架

```
是否需要自建节点？

├── 月请求量 > 100M？
│   ├── 是 → 自建 Full Node（NaaS 成本超过 VPS × 2）
│   └── 否 → 继续
├── 需要 Archive 查询？
│   ├── 频率高 → 考虑托管 Archive Node（成本 $300-500/月）
│   └── 偶尔查询 → NaaS 付费 Archive 即可
├── 需要 Debug / Trace API？
│   ├── 是 → QuickNode 或自建 Erigon/Reth
│   └── 否 → Infura/Alchemy 免费额度即可
├── 延迟敏感（如 MEV）？
│   ├── 是 → 自建（或租用物理近的专用节点）
│   └── 否 → NaaS 公共节点
└── 去中心化理念 / 监管原因？
    └── 是 → 自建！（每多一个独立节点，网络更强健）
```

---

## 核心原理

### 以太坊状态存储的 Merkle Patricia Trie 模型

节点的存储差异根源于以太坊状态存储的数据结构——Merkle Patricia Trie（MPT）。

```mermaid
graph TD
    subgraph BlockN["Block #N 区块头"]
        SR["stateRoot"]
        TR["txRoot"]
        RR["receiptRoot"]
    end
    
    SR --> StateTrie["状态 Trie<br/>Addr → Account{nonce,balance,storageRoot,codeHash}"]
    StateTrie --> StorageTrie["存储 Trie<br/>slot → value"]
    TR --> TxTrie["交易 Trie"]
    RR --> ReceiptTrie["收据 Trie"]
    
    SR -..-> |"Archive: 保留\nFull: 废弃"| OldState["历史状态 Trie"]
    
    style BlockN fill:#1a1a2e,color:#fff
    style StateTrie fill:#4ade80,color:#000
    style StorageTrie fill:#4ade80,color:#000
    style OldState fill:#f59e0b,color:#000
```

**为什么 Archive 这么大？** 以太坊目前每 12 秒产生一个新区块，每个区块都会修改数百至数千个状态条目。每次状态变更，MPT 的路径节点都会变化（新 hash）。Archive Node 保留所有这些被替换的旧节点，而 Full Node 的 GC 会清理无引用的历史节点。

### Node Client 多样性

```
以太坊执行层客户端市场份额（2025 Q2）：
┌─────────────────────────────────────────────────────┐
│ geth       ████████████████████████████████  52%     │
│ Nethermind ████████████████                  24%     │
│ Erigon     ████████                          13%     │
│ Reth       ██████                            9%      │
│ Besu       ██                                2%      │
└─────────────────────────────────────────────────────┘
```

客户端多样性对网络韧性至关重要——如果单一客户端有 bug 导致分叉，使用其它客户端的节点不受影响。这是以太坊社区推动"客户端多样性"的根本原因。

---

## 面试痛点与核心逻辑

### Q1: Full Node 和 Archive Node 的本质区别是什么？

**核心逻辑**：Full Node 保留完整的区块数据（头+体+收据）但**修剪历史状态 trie**。Archive Node 保留**所有历史状态 trie**。从功能上看，`eth_call(tx, blockNumber)` 和 `eth_getBalance(address, blockNumber)` 的 `blockNumber` 参数是否支持历史区块，是区分两者的最简单标准。Full Node 只能查询最新状态（因为它没有历史状态），Archive Node 可以查询任意历史高度。

**关键记忆**：Full Node 告诉你"现在"的值；Archive Node 告诉你"曾经"的值。两者都可以验证链的正确性，但只有 Archive Node 支持历史状态查询。

### Q2: 为什么不能只用 Light Node 跑 DApp？

**核心逻辑**：Light Node 不下载区块体和状态，所有数据查询需要通过 Merkle Proof 向全节点请求。对于 DApp 所需的 `eth_call`（模拟合约调用），Light Node 没有状态 trie，无法本地执行合约代码。它只能请求全节点执行然后返回结果，这与直接使用 Infura 等 RPC 服务没有本质区别——没有额外的信任最小化收益。Light Node 适合验证特定数据（如余额），但不适合需要频繁执行合约调用的后端服务。

### Q3: 节点即服务（Infura/Alchemy）是否违背去中心化？

**核心逻辑**：这是一个"实践与理想"的权衡。Infura 等服务提供了极佳的用户体验和低延迟，但确实创造了中心化依赖——2021 年 Infura 宕机曾导致 MetaMask 不可用和多家交易所暂停提币。但只要运行自己的节点没有技术门槛且成本合理，NaaS 就不会彻底侵蚀去中心化。EIP-4444（历史数据过期）和 Portal Network 等提案正在降低自建节点门槛。面试时建议表达两个层面：承认中心化风险，同时指出 NaaS 降低了 Web3 开发的准入门槛。

### Q4: 为什么 Archive Node 的存储增长速度比 Full Node 快 10 倍以上？

**核心逻辑**：Full Node 只保留最新 ~128 个区块的状态（GC 清理旧状态），存储增长主要是**区块数据**（头+体+收据），这是线性增长。Archive Node 保留**每个区块的整个 state trie 快照**——以太坊每天产生 ~7200 个区块，每个区块修改数百个状态条目，每个条目变更都会在 MPT 中产生新的路径节点。这些历史 trie 节点累积速度远超区块数据本身。

---

## 参考资料

- [Ethereum Nodes and Clients](https://ethereum.org/en/developers/docs/nodes-and-clients/) — 以太坊官方节点与客户端文档
- [Geth Documentation — Sync Modes](https://geth.ethereum.org/docs/fundamentals/sync-modes) — Geth 官方同步模式详解
- [Erigon — Archive Node 优化](https://erigon.tech/) — Erigon 客户端，专为 Archive 场景优化
- [Helios Light Client](https://github.com/a16z/helios) — a16z 开发的 Rust 轻客户端，可在浏览器运行
- [EIP-4444: Bound Historical Data in Execution Clients](https://eips.ethereum.org/EIPS/eip-4444) — 历史数据过期提案，影响 Full Node 存储策略
- [Portal Network](https://www.ethportal.net/) — 以太坊无状态网络，分布式存储历史数据和状态
- [Ethereum Node Tracker — Ethernodes](https://www.ethernodes.org/) — 以太坊节点分布与客户端市场份额实时数据
- [Infura vs Alchemy vs QuickNode Comparison (2025)](https://www.alchemy.com/comparisons/infura-vs-alchemy-vs-quicknode) — 三大 NaaS 提供商功能对比
- [Sync Committee — Altair Upgrade](https://ethereum.org/en/roadmap/beacon-chain/) — 信标链 Altair 升级引入 Sync Committee，支持轻客户端
