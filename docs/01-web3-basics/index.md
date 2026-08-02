# Web3 基础理论学习路径

Web3 基础理论模块是整个知识库的基石。掌握这一层的概念后，智能合约、前端 dApp、后端索引器、DeFi 协议等上层的所有内容才有扎实的根基。

---

## 学习路径图

```mermaid
graph TD
    CRYPTO["🔐 密码学基础<br/><small>哈希 · 签名 · Merkle</small>"]
    BC["⛓️ 区块链核心概念<br/><small>区块 · 共识 · 分叉</small>"]
    ACCOUNTS["👤 账户模型<br/><small>EOA · HD钱包 · BIP</small>"]
    GAS["⛽ Gas 机制<br/><small>EIP-1559 · 估算 · 优化</small>"]
    EVM["⚙️ EVM 执行模型<br/><small>栈机 · opcode · 预编译</small>"]
    CHAINS["🌐 主流公链概览<br/><small>ETH · Solana · L2</small>"]

    CRYPTO --> BC
    CRYPTO --> ACCOUNTS
    BC --> ACCOUNTS
    BC --> GAS
    BC --> EVM
    BC --> CHAINS
    EVM --> CHAINS
    GAS --> EVM

    style CRYPTO fill:#f9a8d4,stroke:#db2777,color:#831843
    style BC fill:#a78bfa,stroke:#7c3aed,color:#4c1d95
    style ACCOUNTS fill:#67e8f9,stroke:#06b6d4,color:#155e75
    style GAS fill:#fde68a,stroke:#f59e0b,color:#92400e
    style EVM fill:#86efac,stroke:#22c55e,color:#166534
    style CHAINS fill:#fca5a5,stroke:#ef4444,color:#7f1d1d
```

> 🔑 **箭头 = 前置依赖**：被指向的节点依赖箭头来源的知识。例如，学习账户模型前需要先掌握密码学（签名验证）和区块链（区块结构）的基础。

---

## 建议学习顺序

| 序号 | 文章 | 预计阅读 | 难度 | 面试频率 |
|:---:|------|:------:|:---:|:---:|
| 1 | [密码学基础](./cryptography) | ~45 min | ⭐⭐ | 🔥🔥🔥🔥🔥 |
| 2 | [区块链核心概念](./blockchain) | ~60 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 3 | [账户模型](./accounts) | ~40 min | ⭐⭐ | 🔥🔥🔥🔥 |
| 4 | [Gas 机制详解 (EIP-1559)](./gas) | ~30 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 5 | [EVM 执行模型](./evm) | ~45 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥 |
| 6 | [主流公链概览](./chains) | ~40 min | ⭐⭐ | 🔥🔥🔥 |

---

## 各文章重点提示

### 1. 🔐 密码学基础 → [阅读全文](./cryptography)

**为什么先学这个**：区块链的安全基石。没有密码学就没有去中心化信任。

核心知识点：
- **哈希函数**：SHA-256 vs Keccak-256，抗碰撞性，雪崩效应
- **非对称加密**：ECDSA (secp256k1)，公钥→地址的推导过程
- **Merkle 树**：Merkle Proof、Merkle Patricia Trie（以太坊状态树核心）
- **数字签名**：签名生成与验证、EIP-712 结构化签名

> 🎯 **面试高频**：Merkle Patricia Trie 的结构和验证原理是必考题。Airdrop 的 Merkle Proof 空投是经典场景。

---

### 2. ⛓️ 区块链核心概念 → [阅读全文](./blockchain)

**前置依赖**：密码学基础（哈希链需要哈希函数）

核心知识点：
- **区块结构**：区块头（parentHash, stateRoot, txRoot, receiptRoot）+ 区块体
- **共识机制**：PoW → PoS 演进，Casper FFG，LMD-GHOST
- **分叉**：软分叉 vs 硬分叉，叔块，重组 (reorg)
- **交易生命周期**：构造 → 签名 → 广播 → Mempool → 打包 → 确认 → 最终性

> 🎯 **面试高频**：ETH PoS 共识的 slot/epoch 机制、finality 概念、重组深度与确认数的关系。

---

### 3. 👤 账户模型 → [阅读全文](./accounts)

**前置依赖**：密码学基础 + 区块链核心概念

核心知识点：
- **EOA vs 合约账户**：本质区别、extcodesize 判定技巧
- **HD 钱包**：BIP32（层级确定性）、BIP39（助记词）、BIP44（多币种路径）
- **账户抽象 (ERC-4337)**：UserOperation、Bundler、Paymaster

> 🎯 **面试高频**：助记词→种子→主密钥→子密钥的完整推导链路，硬化派生 vs 非硬化派生的安全差异。

---

### 4. ⛽ Gas 机制详解 → [阅读全文](./gas)

**前置依赖**：区块链核心概念（需要理解交易和区块）

核心知识点：
- **Gas 三元组**：Gas Limit、Gas Price、Gas Used 的区别
- **EIP-1559**：baseFee（burn）+ priorityFee（tip）+ maxFee，区块弹性扩容
- **Opcode Gas 表**：SSTORE (20000) vs SLOAD (200)，为什么写比读贵 100 倍
- **Gas 优化**：storage packing、calldata vs memory、unchecked 算术

> 🎯 **面试高频**：EIP-1559 的 baseFee 调整算法、为什么 burn baseFee 可以降低 MEV？这是顶级交易所的常见题。

---

### 5. ⚙️ EVM 执行模型 → [阅读全文](./evm)

**前置依赖**：区块链核心概念 + Gas 机制

核心知识点：
- **体系结构**：栈机（Stack）、内存（Memory）、存储（Storage）、Calldata
- **Opcode**：PUSH/SWAP/DUP 等栈操作，CALL/DELEGATECALL/STATICCALL 的区别
- **预编译合约**：ecrecover、SHA2-256、modexp、bls12 配对
- **合约创建**：CREATE vs CREATE2，地址预测

> 🎯 **面试高频**：DELEGATECALL 的执行上下文（storage 在代理合约，逻辑在实现合约）是代理模式的基础，几乎每轮必问。

---

### 6. 🌐 主流公链概览 → [阅读全文](./chains)

**前置依赖**：以上所有（每条链的设计都基于对 EVM/共识/Gas 的理解）

核心知识点：
- **Ethereum L1**：PoS + EVM，安全性与去中心化最高，Gas 最贵
- **Solana**：PoH + Tower BFT + Sealevel 并行执行，账户模型 vs EVM 的差异
- **Optimistic Rollup**：Arbitrum、Base、OP — 欺诈证明、7 天挑战期
- **ZK Rollup**：zkSync、StarkNet — 有效性证明、即时最终性
- **Avalanche / Polygon**：Subnet 和 sidechain 架构的定位

> 🎯 **面试高频**：Optimistic vs ZK Rollup 的取舍（延迟、成本、EVM 兼容性），面试官期待你能做 tradeoff 分析，而非背诵特性。

---

## 面试重点总览

| 考点 | 出现频率 | 关联文章 | 典型问题 |
|------|:---:|------|------|
| Merkle Patricia Trie | ⭐⭐⭐⭐⭐ | [密码学](./cryptography) | "以太坊如何验证一笔交易在区块中？" |
| ECDSA 签名原理 | ⭐⭐⭐⭐⭐ | [密码学](./cryptography) | "从私钥到以太坊地址的完整推导" |
| PoW vs PoS | ⭐⭐⭐⭐⭐ | [区块链](./blockchain) | "PoS 如何防止 Nothing at Stake？" |
| EIP-1559 机制 | ⭐⭐⭐⭐⭐ | [Gas](./gas) | "baseFee 如何随区块利用率调整？" |
| DELEGATECALL | ⭐⭐⭐⭐⭐ | [EVM](./evm) | "代理合约升级时 storage 如何保持？" |
| EOA vs 合约账户 | ⭐⭐⭐⭐ | [账户](./accounts) | "如何判断一个地址是 EOA 还是合约？" |
| HD 钱包派生 | ⭐⭐⭐⭐ | [账户](./accounts) | "助记词到子密钥的完整路径" |
| L2 扩容方案 | ⭐⭐⭐⭐ | [公链](./chains) | "Optimistic vs ZK Rollup 的选择依据" |
| Gas 优化 | ⭐⭐⭐ | [Gas](./gas) | "SSTORE 为什么比 SLOAD 贵？" |

---

## 学习建议

1. **按顺序学，不要跳**：密码学是地基，没有它后面都浮在表面
2. **边学边验证**：每篇文章有 Demo 代码，在 Remix 或本地跑一遍
3. **记录面试卡点**：每篇文章末尾有"面试痛点与核心逻辑"，标记你不理解的部分
4. **构建思维导图**：用 Mermaid 或手绘整理概念间的依赖关系
