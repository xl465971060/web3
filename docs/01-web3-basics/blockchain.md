# 区块链核心概念

## 背景与痛点

在区块链出现之前，数字世界面临三大核心问题：

1. **双花问题 (Double Spending)**：数字资产可以无限复制，无法保证唯一性。传统方案依赖中心化机构（银行）记账，存在单点故障和信任成本
2. **拜占庭将军问题**：在不可信网络中，如何让多个节点达成共识？这是分布式系统几十年的难题
3. **信任成本高昂**：跨境转账、资产托管、合同执行都需要第三方中介，成本高、效率低

2008 年中本聪发表《Bitcoin: A Peer-to-Peer Electronic Cash System》，首次将 PoW 共识 + 链式数据结构 + P2P 网络组合，创造性地解决了上述问题。

## 核心模块

### 1. 区块 (Block)

区块是区块链的基本数据单元，包含：

- **区块头 (Block Header)**：版本号、前一区块哈希、Merkle 根、时间戳、难度目标、Nonce
- **区块体 (Block Body)**：交易列表

```solidity
// 以太坊区块结构 (简化)
struct Block {
    bytes32 parentHash;      // 前一区块哈希
    bytes32 stateRoot;       // 状态树根
    bytes32 transactionsRoot;// 交易树根
    bytes32 receiptRoot;     // 收据树根
    uint256 number;          // 区块高度
    uint256 gasLimit;        // Gas 限制
    uint256 gasUsed;         // 已消耗 Gas
    uint256 timestamp;       // 时间戳
}
```

### 2. 交易 (Transaction)

每笔交易包含：from、to、value、gas、nonce、data、签名。

```javascript
// 以太坊交易结构
const tx = {
  from: "0x...",       // 发送方
  to: "0x...",         // 接收方 / 合约地址
  value: "1000000000", // 转账金额 (wei)
  gasLimit: 21000,     // Gas 上限
  gasPrice: "50000000000", // Gas 价格
  nonce: 5,            // 发送方交易序号
  data: "0x...",       // 调用数据
  chainId: 1,          // 链 ID
}
```

### 3. 共识机制 (Consensus)

| 机制 | 原理 | 代表项目 | 优缺点 |
|------|------|----------|--------|
| PoW | 计算哈希竞赛 | Bitcoin, Eth1 | 安全但能耗高 |
| PoS | 质押资产投票 | Eth2, Solana | 节能，但有富者愈富问题 |
| DPoS | 选举超级节点 | EOS, Tron | 高效但中心化 |
| PBFT | 三阶段拜占庭容错 | Tendermint | 确定性强但节点数受限 |

### 4. Gas 机制

> 📖 **详细内容见：[Gas 机制详解 (EIP-1559)](/01-web3-basics/gas)**

以太坊用 Gas 计量计算资源消耗，防止无限循环攻击和状态膨胀：

```solidity
// 一笔简单的 ETH 转账：
// Gas Used: 21,000
// 若 gasPrice = 50 gwei，ETH = 2000 USD
// 费用 = 21000 * 50 * 10^-9 ETH ≈ 0.00105 ETH ≈ 2.1 USD

// 合约交互 Gas 因操作码而异
contract GasExample {
    uint256 public value;
    function setValue(uint256 _value) public {
        value = _value; // SSTORE ~20000 gas（零→非零）
    }
}
```

EIP-1559 后费用 = `Gas Used × (BaseFee + PriorityFee)`，BaseFee 根据区块利用率自动调整并销毁。详见独立文章。

### 5. MPT 树 (Merkle Patricia Trie)

以太坊用 MPT 存储所有状态：

- **State Trie**：全局状态树，存储所有账户
- **Storage Trie**：每个合约的存储树
- **Transaction Trie**：每笔区块的交易树
- **Receipt Trie**：每笔区块的收据树

## 核心原理

### 区块链为什么不可篡改？

区块链的核心安全假设建立在**哈希函数的单向性 + 经济激励**之上。理解其原理需要从三个层面看：

**第 1 层：链式哈希锁定**

每个区块的区块头包含前一区块的哈希值。如果攻击者修改了第 N 个区块中的任意一笔交易，该区块的哈希值就会改变 → 第 N+1 个区块中存储的 "前一区块哈希" 不再匹配 → 必须重新计算第 N+1 个区块 → 依此类推，需要重算之后**所有**区块。在 PoW 网络中这意味着重新投入天文数字的算力。

```
原始链:   [Block 100] → [Block 101] → [Block 102]
           hash=0xabc      包含 hash=0xabc   包含 hash=0xdef

篡改后:   [Block 100'] → [Block 101 断裂!] → [Block 102 断裂!]
           hash=0xXYZ      包含 hash=0xabc     包含 hash=0xdef
                          (不匹配 0xXYZ!)      (不匹配新的 hash!)
```

**第 2 层：最长链原则 (Nakamoto Consensus)**

当网络中出现分叉（两个矿工同时出块），节点默认跟随累计工作量最大的链。这引出一个关键洞察：**安全性 = 经济成本 > 攻击收益**。

攻击者要想回滚一笔已确认的交易，需要：
1. 秘密构建一条比当前主链更长的替代链
2. 拥有超过全网 51% 的算力
3. 持续烧钱（电费 + 硬件折旧）直到超越主链

在 Bitcoin 网络中，6 个确认（约 1 小时）后，攻击成本高达数亿美元。

**第 3 层：状态转换机模型**

以太坊将区块链抽象为一个**状态机**：

```
S(n+1) = Υ(S(n), T)
```

其中 S(n) 是当前世界状态，T 是交易，Υ 是状态转换函数（EVM），S(n+1) 是新的世界状态。每个全节点都独立执行这个函数并验证结果，这意味着没有任何单一节点可以 "伪造" 状态。

### 交易生命周期（从签名到确认）

```mermaid
sequenceDiagram
    participant User as 👤 用户钱包
    participant Mempool as 📋 交易内存池
    participant Builder as ⛏️ 区块构建者
    participant Validator as ✅ 验证者
    participant Chain as 🔗 区块链

    User->>User: 1. 用私钥签名交易
    User->>Mempool: 2. 广播交易到 P2P 网络
    Mempool->>Builder: 3. 按 Gas Price 排序交易
    Builder->>Builder: 4. 打包交易构建新区块
    Builder->>Builder: 5. 执行 PoW/PoS 出块
    Builder->>Validator: 6. 广播新区块
    Validator->>Validator: 7. 验证区块合法性
    Validator->>Chain: 8. 区块上链
    Chain->>User: 9. 交易确认 (N 个区块后)
```

### 区块链接与分叉示意

```mermaid
graph LR
    subgraph 主链
    B100[Block 100] --> B101[Block 101]
    B101 --> B102[Block 102]
    B102 --> B103[Block 103]
    end
    
    B101 --> F101[Block 101']
    F101 --> F102[Block 102']
    
    style B100 fill:#4ade80,color:#000
    style B101 fill:#4ade80,color:#000
    style B102 fill:#4ade80,color:#000
    style B103 fill:#4ade80,color:#000
    style F101 fill:#f87171,color:#000
    style F102 fill:#f87171,color:#000
```

> **绿色 = 主链（最长链）**，红色 = 孤块/分叉。节点总是跟随最长链。

## 面试痛点与核心逻辑

**高频考点**：

1. **为什么区块链能解决双花问题？**
   → 最长链原则 + 确认数机制。攻击者需要重算所有后续区块，成本超过收益则经济上不可行

2. **PoW vs PoS 本质区别**
   → PoW：算力决定出块权（物理资源绑定）
   → PoS：质押决定出块权（经济资源绑定）
   → 核心是 "参与共识需要付出什么代价"

3. **以太坊为什么用 Gas？**
   → 防止无限循环（停机问题）
   → 经济激励矿工/验证者
   → 防止状态膨胀（存储有成本）

4. **MPT 树 vs 普通 Merkle Tree**
   → MPT 支持快速状态查询和轻客户端验证
   → 每次状态变更只需更新路径上的节点

## 参考资料

- [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) — 中本聪 2008 年发表的比特币白皮书，区块链技术的起源
- [Ethereum Whitepaper](https://ethereum.org/en/whitepaper/) — Vitalik Buterin 提出的以太坊白皮书，引入智能合约和通用区块链
- [Ethereum Development Documentation](https://ethereum.org/en/developers/docs/) — 以太坊官方开发文档，涵盖区块、交易、Gas、共识等核心概念
- [Mastering Ethereum](https://github.com/ethereumbook/ethereumbook) — Andreas Antonopoulos 的开源书籍，深入讲解以太坊架构
- [EIP-1559: Fee Market Change](https://eips.ethereum.org/EIPS/eip-1559) — 以太坊 Gas 费用机制改革提案，引入 baseFee + priorityFee
- [Ethereum Consensus Mechanisms](https://ethereum.org/en/developers/docs/consensus-mechanisms/) — 官方对 PoW/PoS/Gasper 共识机制的详细说明
- [L2Beat](https://l2beat.com/) — Layer 2 项目数据汇总，理解以太坊扩容生态
