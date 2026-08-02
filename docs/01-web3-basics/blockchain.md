# 区块链核心概念

## 背景与痛点

在区块链出现之前，数字世界面临三大核心问题：

1. **双花问题 (Double Spending)**：数字资产可以无限复制，无法保证唯一性。传统方案依赖中心化机构（银行）记账，存在单点故障和信任成本
2. **拜占庭将军问题**：在不可信网络中，如何让多个节点达成共识？这是分布式系统几十年的难题
3. **信任成本高昂**：跨境转账、资产托管、合同执行都需要第三方中介，成本高、效率低

2008 年中本聪发表《Bitcoin: A Peer-to-Peer Electronic Cash System》，首次将 PoW 共识 + 链式数据结构 + P2P 网络组合，创造性地解决了上述问题。

## 学习路线图

以下是 Web3 基础理论的推荐学习路径，标出了各模块之间的依赖关系：

```mermaid
graph TD
    BLOCK["1. Blockchain Core Concepts"] --> CRYPTO["2. Cryptography Basics"]
    BLOCK --> ACCOUNT["3. Account Model (EOA vs CA)"]
    CRYPTO --> EVM["4. EVM Execution Model"]
    ACCOUNT --> EVM
    EVM --> GAS["5. Gas Mechanism (EIP-1559)"]
    EVM --> MPT["6. MPT / State Trees"]
    GAS --> CHAINS["7. Public Chain Comparison"]
    MPT --> CHAINS

    style BLOCK fill:#4ade80,color:#000
    style CRYPTO fill:#60a5fa,color:#000
    style ACCOUNT fill:#60a5fa,color:#000
    style EVM fill:#f59e0b,color:#000
    style GAS fill:#a78bfa,color:#000
    style MPT fill:#a78bfa,color:#000
    style CHAINS fill:#f472b6,color:#000
```

> **学习路径说明**：绿色节点是本篇（区块链核心概念），蓝色是前置基础，黄色是核心执行层，紫色是进阶模块，粉色是综合对比。箭头表示依赖关系——必须先掌握箭头来源的模块，才能理解箭头指向的模块。

| 序号 | 模块 | 对应文章 | 前置知识 |
|------|------|----------|----------|
| 1 | 区块链核心概念 | 本篇 | 无 |
| 2 | 密码学基础 | [密码学基础](/01-web3-basics/cryptography) | 区块链概念 |
| 3 | 账户模型 | [账户模型](/01-web3-basics/accounts) | 区块链概念 |
| 4 | EVM 执行模型 | [EVM 执行模型](/01-web3-basics/evm) | 密码学 + 账户模型 |
| 5 | Gas 机制 | [Gas 机制详解](/01-web3-basics/gas) | EVM |
| 6 | MPT 状态树 | [MPT 树详解](/01-web3-basics/mpt) | EVM |
| 7 | 主流公链概览 | [主流公链概览](/01-web3-basics/chains) | Gas + MPT |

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

每个区块通过 `parentHash` 指向前一个区块，形成一条不可篡改的哈希链表。任何对历史区块的修改都会导致后续所有区块的哈希值变化。

### 2. 交易 (Transaction)

交易是以太坊网络中最基本的操作单元——无论是 ETH 转账、合约部署还是合约调用，最终都以交易的形式提交到网络中。

#### 2.1 交易的核心字段

一笔以太坊交易包含以下关键字段：

```javascript
// 以太坊交易完整结构 (Type 2, EIP-1559)
const tx = {
  // === 发送方与接收方 ===
  from: "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb2",  // 发送方地址 (由签名推导)
  to: "0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984",    // 接收方地址 (合约地址或 EOA)

  // === 金额与费用 ===
  value: ethers.parseEther("1.0"),           // 转账金额 (单位: wei)
  gasLimit: 21000n,                          // Gas 上限
  maxFeePerGas: ethers.parseUnits("50", "gwei"),   // 最高 Gas 单价
  maxPriorityFeePerGas: ethers.parseUnits("2", "gwei"), // 给验证者的小费

  // === 顺序与防重放 ===
  nonce: 5,          // 发送方交易序号
  chainId: 1,        // 链 ID (EIP-155 防重放)

  // === 数据负载 ===
  data: "0x",        // 合约调用数据 (纯转账时为空)
}
```

#### 2.2 Nonce 详解

**Nonce 是什么？**

Nonce 是从某个地址发出的交易序号，从 0 开始严格递增。它是一个标量值，等于该地址已发送的交易数量。

```
地址 0xAlice 的交易序列：
  nonce=0 → 第 1 笔交易
  nonce=1 → 第 2 笔交易
  nonce=2 → 第 3 笔交易 (pending)
  nonce=3 → 第 4 笔交易 (pending)
```

**Nonce 的两大核心作用：**

**① 防重放攻击 (Replay Protection)**

重放攻击是指攻击者截获一笔已广播的交易，在网络上再次广播以重复执行。Nonce 使得每笔交易都有唯一标识——当一个 nonce 已经被执行后，同一 nonce 的交易会被节点直接拒绝。

```
攻击者截获: Alice → Bob 转账 10 ETH (nonce=5)
攻击者重放: Alice → Bob 转账 10 ETH (nonce=5)  ← 节点拒绝：nonce=5 已执行
```

**② 保证交易顺序**

节点按照 nonce 的严格递增顺序执行交易。这意味着 nonce 之间的"空隙"会阻塞后续交易：

```
// 发送了 nonce=3 的交易但 gasPrice 太低，一直 pending
// nonce=4, 5, 6 的交易即使 gasPrice 很高也不会被打包
// 因为节点必须按 nonce 顺序处理
```

**Solidity 合约中获取 nonce：**

```solidity
// 合约中无法直接读取外部账户的 nonce（那是协议层数据）
// 但可以通过 assembly 获取：
function getNonce(address addr) external view returns (uint256) {
    // 使用内联汇编读取账户 nonce
    // 注意：这在 Solidity 中非常罕见，通常只在底层库中使用
}
```

实际上，Solidity 中更关心的是合约自身的 nonce——它决定新部署的子合约地址：

```solidity
// 合约的 nonce 决定了它部署的子合约地址
// 子合约地址 = keccak256(rlp([sender, sender_nonce])) 的最后 20 字节
contract Factory {
    // 每次 new Child() 都会消耗 Factory 的 1 个 nonce
    function deploy() external returns (address) {
        Child child = new Child();
        return address(child);
    }
}
```

**卡住的 nonce 如何解决？**

```javascript
// 方法 1: 加速原交易（提高 gasPrice / maxPriorityFeePerGas）
// 方法 2: 用相同的 nonce 发送一笔 gasPrice 更高的替代交易
// 方法 3: 发送一笔 0 ETH 的"自我转账"消耗掉卡住的 nonce
const replacementTx = {
  to: sender,       // 转给自己
  value: 0,
  nonce: stuckNonce,
  gasPrice: currentGasPrice * 2n,  // 提高 Gas 价格
}
```

#### 2.3 GasLimit 与 GasPrice

> 📖 **详细内容见：[Gas 机制详解 (EIP-1559)](/01-web3-basics/gas)**，这里仅做概述。

**GasLimit**：单笔交易最多允许消耗的 Gas 数量。用户设置这个上限来控制最坏情况下的成本。未消耗的 Gas 会全额退还。

**GasPrice (Legacy) / maxFeePerGas (EIP-1559)**：每单位 Gas 愿意支付的费用。在 EIP-1559 后，费用分为 `baseFee`（被销毁）和 `priorityFee`（给验证者的小费）。

```javascript
// 快速决策参考：
// - ETH 纯转账：gasLimit = 21000
// - ERC-20 转账：gasLimit ≈ 45000-65000
// - Uniswap swap：gasLimit ≈ 150000-250000
// - 复杂合约部署：gasLimit ≈ 500000-3000000
// 建议：estimateGas() × 1.2 作为 gasLimit
```

#### 2.4 Data 字段：合约调用 vs 纯转账

`data` 字段是交易中最容易被忽视但最重要的部分之一。

**纯 ETH 转账时 `data` 为空（`0x`）：**

```javascript
// 纯 ETH 转账：data 为空
const transferTx = {
  to: "0xAlice",
  value: ethers.parseEther("1.0"),
  data: "0x",  // 空数据 = 纯转账
}
```

**合约调用时 `data` 编码了函数签名和参数：**

```javascript
// 调用 ERC-20 transfer(address, uint256)
// data 结构：前 4 字节 = 函数选择器，后 32 字节 × N = 参数

// 函数选择器 = keccak256("transfer(address,uint256)") 的前 4 字节
// = 0xa9059cbb

// 完整 data 编码：
const iface = new ethers.Interface(["function transfer(address to, uint256 amount)"]);
const data = iface.encodeFunctionData("transfer", [
  "0xBob",
  ethers.parseUnits("100", 18) // 100 USDC (18 decimals)
]);
// 结果: 0xa9059cbb000000000000000000000000<Bob地址>00000000000000000000000000000000000000000000056bc75e2d63100000

console.log("Data:", data);
// 前 4 字节 a9059cbb → transfer(address,uint256)
// 参数 1: Bob 的地址，左补零到 32 字节
// 参数 2: 100 × 10^18，编码为 32 字节
```

**合约部署时 `data` 包含字节码：**

```javascript
// 合约部署：to = null，data = 合约字节码
const deployTx = {
  to: null,  // 合约部署时 to 为空！
  data: "0x60806040523480156100...",  // 合约编译后的字节码
}
```

> **关键区别**：如果 `to` 是 EOA 地址且有 data → 普通转账（data 被忽略）。如果 `to` 是合约地址且有 data → 调用合约函数。如果 `to` 为 null → 部署新合约。

#### 2.5 Value 的单位体系

以太坊的最小单位是 **wei**，所有链上计算和存储都以 wei 为单位：

| 单位 | wei 值 | 说明 |
|------|--------|------|
| `wei` | 1 | 最小单位 |
| `kwei` (babbage) | 10³ | 千 wei |
| `mwei` (lovelace) | 10⁶ | 百万 wei |
| `gwei` (shannon) | 10⁹ | Gas Price 常用单位 |
| `microether` (szabo) | 10¹² | |
| `milliether` (finney) | 10¹⁵ | |
| `ether` | 10¹⁸ | 1 ETH |

```javascript
// 单位转换的正确姿势
const { ethers } = require("ethers");

// ✅ 使用 ethers 工具函数，绝不手动写 18 个零
const oneEth = ethers.parseEther("1.0");    // 1000000000000000000 wei
const oneGwei = ethers.parseUnits("1", "gwei"); // 1000000000 wei

// ✅ 格式化显示
console.log(ethers.formatEther(oneEth));     // "1.0"
console.log(ethers.formatUnits(oneGwei, "gwei")); // "1.0"

// ❌ 常见错误：直接传数字导致 JS 精度丢失
// const bad = 0.1 * 1e18;  // 浮点数精度问题
// const good = ethers.parseEther("0.1");  // ✅ 用字符串
```

#### 2.6 ChainId 与 EIP-155 防重放

在 EIP-155 之前，交易签名不包含 chainId，这导致一个严重的安全问题：**跨链重放攻击**。

```
攻击场景：
1. 以太坊主网 (chainId=1) 和 ETC (chainId=61) 共用相同的地址和签名算法
2. Alice 在主网签了一笔转账交易并广播
3. 攻击者在 ETC 网络上重放同一笔签名交易
4. Alice 的 ETC 余额被转走！
```

**EIP-155 的解决方案**：在签名中包含 `chainId`：

```javascript
// EIP-155 签名哈希计算
// signingHash = keccak256(
//   0x09  // EIP-155 前缀
//   + rlp([nonce, gasPrice, gasLimit, to, value, data, chainId, 0, 0])
// )
// 最后两个 0 是 EIP-155 的占位符（原 v 值位置）

// 签名恢复出的 v 值 = {0,1} + chainId * 2 + 35
// 主网 chainId=1  → v ∈ {37, 38}
// Goerli chainId=5 → v ∈ {45, 46}
```

```javascript
// 实践：指定 chainId 构造交易
const provider = new ethers.JsonRpcProvider("https://eth.llamarpc.com");
const wallet = new ethers.Wallet(privateKey, provider);

// ethers.js v6 自动处理 chainId
const tx = await wallet.sendTransaction({
  to: "0xBob",
  value: ethers.parseEther("0.1"),
  chainId: 1,  // 显式指定主网，防止意外签名到其他链
});

// chainId 被编码进签名，不同链之间无法重放
console.log("chainId:", tx.chainId);  // 1
```

#### 2.7 构造交易的完整代码示例

```javascript
const { ethers } = require("ethers");

async function constructAndSendTransaction() {
  // 1. 连接节点
  const provider = new ethers.JsonRpcProvider("https://eth.llamarpc.com");
  const wallet = new ethers.Wallet("YOUR_PRIVATE_KEY", provider);

  // 2. 获取当前 nonce（发送方已确认的交易数）
  const nonce = await provider.getTransactionCount(wallet.address);
  console.log("Current nonce:", nonce);

  // 3. 获取当前 Gas 费用
  const feeData = await provider.getFeeData();
  console.log("Base fee:", ethers.formatUnits(feeData.gasPrice, "gwei"), "gwei");

  // 4. 构建交易（ERC-20 转账示例）
  const usdcAddress = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48";
  const iface = new ethers.Interface([
    "function transfer(address to, uint256 amount) returns (bool)"
  ]);

  const data = iface.encodeFunctionData("transfer", [
    "0xRecipientAddress",
    ethers.parseUnits("100", 6),  // USDC 是 6 位小数
  ]);

  // 5. 估算 Gas
  const gasLimit = await provider.estimateGas({
    from: wallet.address,
    to: usdcAddress,
    data: data,
  });

  // 6. 发送交易（ethers.js 自动处理签名、chainId、nonce）
  const tx = await wallet.sendTransaction({
    to: usdcAddress,
    data: data,
    gasLimit: gasLimit * 120n / 100n,  // +20% buffer
    maxFeePerGas: feeData.maxFeePerGas,
    maxPriorityFeePerGas: feeData.maxPriorityFeePerGas,
  });

  console.log("Transaction sent:", tx.hash);

  // 7. 等待确认
  const receipt = await tx.wait(2);  // 等待 2 个区块确认
  console.log("Confirmed in block:", receipt.blockNumber);
  console.log("Gas used:", receipt.gasUsed.toString());
}

constructAndSendTransaction().catch(console.error);
```

### 3. 共识机制 (Consensus)

共识机制是区块链网络中各节点就交易顺序和状态达成一致的规则。它回答了一个核心问题：**在没有中心化权威的 P2P 网络中，谁有权决定下一个区块的内容？**

#### 3.1 共识机制对比总览

| 机制 | 出块权决定因素 | 代表项目 | 优点 | 缺点 |
|------|--------------|----------|------|------|
| PoW | 算力（哈希率） | Bitcoin, Litecoin, Dogecoin | 经 15 年验证，安全性高 | 能耗巨大，TPS 低 |
| PoS | 质押资产量 + 随机性 | Ethereum, Solana (PoH+PoS) | 节能，高 TPS | 富者愈富，长程攻击 |
| DPoS | 社区投票选举超级节点 | EOS, Tron, BSC | 极高 TPS，低延迟 | 中心化，寡头治理 |
| PBFT | 多轮投票 + 2/3 阈值 | Tendermint/Cosmos | 即时最终确定性 | 节点数受限（<100） |

#### 3.2 PoW (Proof of Work) 详解

**核心原理**：矿工通过不断尝试不同的 nonce 值，计算区块头的哈希，直到找到一个小于难度目标的哈希值。

```
SHA256(SHA256(BlockHeader)) < Target

// 难度目标决定了领先零的数量：
// Target = 0x00000000000000000000FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF
//                  ↑ 20 个十六进制零 ≈ 80 个二进制前导零
```

**Nonce 搜索过程：**

```
矿工的操作循环：
  BlockHeader.nonce = 0
  while SHA256(SHA256(BlockHeader)) >= Target:
      BlockHeader.nonce += 1      // 穷举 nonce
      BlockHeader.timestamp = now  // 或更新时间戳
  

  找到后 → 立即广播区块 → 获得区块奖励
```

**难度调整机制：**

Bitcoin 每 2016 个区块（约 2 周）自动调整一次难度，使平均出块时间保持在 10 分钟：

```
新难度 = 旧难度 × (实际用时 / 目标用时)
目标用时 = 2016 × 10 分钟 = 20160 分钟

// 如果实际用时 < 20160（算力增长）→ 难度上调
// 如果实际用时 > 20160（算力下降）→ 难度下调
```

**51% 攻击成本分析：**

51% 攻击是指攻击者拥有超过全网 51% 的算力后，可以：
- 双花：回滚已有交易，在替代链上重新花费
- 阻止交易确认：持续挖空区块，拒绝包含特定交易
- 但**不能**：伪造签名、盗取他人资产（因为没有私钥）

```
Bitcoin 51% 攻击估算成本 (2024 数据):
- 全网算力: ~600 EH/s
- 51% 算力: ~306 EH/s
- 主流矿机 Antminer S21: 200 TH/s, $3500
- 所需矿机数: 306 EH/s ÷ 200 TH/s ≈ 153 万台
- 硬件成本: 153 万 × $3500 ≈ 53 亿美元
- 日电力成本: 306 EH/s × ~25 J/TH × $0.05/kWh ≈ $920 万/天

→ 攻击 6 个确认 (1 小时) 的成本远超数亿美元
→ 这就是 PoW 安全性的经济学基础
```

#### 3.3 PoS (Proof of Stake) 详解

**核心原理**：验证者质押 ETH 作为"保证金"，协议通过随机算法选择验证者来提议和验证区块。行为不当会被罚没质押金（slashing）。

**以太坊 Gasper 共识 (Casper FFG + LMD-GHOST)：**

```mermaid
graph TD
    EPOCH["Epoch (32 slots, ~6.4 min)"] --> SLOT["Slot (12s)"]
    SLOT --> PROPOSER["Proposer: proposes block"]
    SLOT --> ATTESTER["Attesters: vote on block"]
    ATTESTER --> JUSTIFY["Justification: 2/3 voted"]
    JUSTIFY --> FINALIZE["Finalization: 2 consecutive justified epochs"]
```

> **Gasper 共识流程**：每个 epoch 包含 32 个 slot（每个 slot 12 秒）。每个 slot 选出一个提议者出块，其他验证者作为见证人投票。当一个 checkpoint 获得 2/3 验证者投票后进入"合理化 (justified)"状态，再经过一个 epoch 后最终确定。

**验证者选择机制：**

```javascript
// 验证者选择伪代码
function selectProposer(epoch, slot) {
  // 1. 从活跃验证者池中按质押权重随机选择
  // 2. 使用 RANDAO 生成可验证的随机数
  // 3. 质押 32 ETH 以上的验证者有更高的被选中概率
  // 4. 每个 slot 选 1 个 proposer + 全体 attester 委员会
}
```

**成为以太坊验证者的条件：**

| 条件 | 说明 |
|------|------|
| 最低质押 | 32 ETH（只能以 32 的整数倍质押） |
| 硬件要求 | 普通消费级 PC + 稳定网络（非 GPU 挖矿） |
| 罚没风险 | 双重签名 / 包围投票 → slashing（罚没部分质押金） |
| 离线惩罚 | 轻度惩罚，离线时间越长扣得越多 |
| 退出机制 | 主动退出后有排队期（防止大量同时退出） |

**Slashing（罚没）机制：**

Slashing 是 PoS 的核心安全支柱——恶意行为有真实经济成本：

```solidity
// Slashing 的三种触发条件 (简化逻辑)
// 条件 1: 双重提议 (Double Proposal)
// 在同一 slot 签署两个不同的区块

// 条件 2: 包围投票 (Surround Vote)  
// 投票 A: source_a → target_a
// 投票 B: source_b → target_b
// 如果 source_a < source_b < target_b < target_a：违规！

// 处罚：
// - 立即罚没至少 1/32 的质押金（最低 1 ETH）
// - 强制退出验证者集合
// - 36 天锁定期后才能提取剩余质押金
```

**Nothing-at-Stake 问题及其解决：**

> **Nothing-at-Stake 问题**：在朴素的 PoS 设计中，验证者在分叉时可以同时在两条链上投票，因为投票本身没有成本。这会导致共识无法收敛——每个人都投所有链，没有"最重链"。

以太坊的解决方案：

1. **Slashing**：双重投票会被罚没，使"投所有链"有了真实成本
2. **LMD-GHOST 分叉选择规则**：验证者必须在"最新消息驱动的最重子树"上投票
3. **活跃度泄露 (Inactivity Leak)**：如果链无法最终确定（1/3 以上离线），离线的验证者会被持续罚款，直到他们重新上线或余额降到 16 ETH 以下被踢出

#### 3.4 PBFT 与 HotStuff（简要提及）

**PBFT (Practical Byzantine Fault Tolerance)**：

PBFT 通过三阶段消息传递（Pre-prepare → Prepare → Commit）在有 3f+1 个节点的网络中容忍 f 个拜占庭节点。

```
PBFT 三阶段 (简化):
  Leader 提议 → Pre-prepare (广播提案)
  Replicas 投票 → Prepare (≥2f+1 同意)  
  Replicas 提交 → Commit (≥2f+1 同意)
  → 区块最终确定
```

**HotStuff**：

HotStuff 是 PBFT 的现代改进版，被 Facebook 的 Diem（原 Libra）采用。核心改进：

- **线性通信复杂度**：PBFT 的 O(n²) → HotStuff 的 O(n)，适应大规模网络
- **流水线出块**：三阶段可以并行处理不同区块，提升吞吐量
- **响应者驱动**：Leader 只需收集 2f+1 票即可推进，无需等待全体
- **链式 HotStuff**：每个阶段产生一个区块，形成链式结构

> PBFT 和 HotStuff 适用于联盟链和有许可的公链（如 Cosmos/Tendermint），节点数通常在 100 以内。以太坊选择了更适合大规模去中心化网络的 Gasper 共识。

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

> 📖 **详细内容见：[MPT 树详解](/01-web3-basics/mpt)**，此处仅做概述。

MPT（Merkle Patricia Trie）是以太坊存储所有状态的底层数据结构。它融合了三种数据结构的优点：

| 数据结构 | 特点 | MPT 如何融合 |
|----------|------|-------------|
| **Merkle Tree** | 哈希验证，防篡改 | 每个节点都计算哈希，形成 Merkle 证明 |
| **Patricia Trie** | 前缀压缩，高效查询 | 共享前缀路径压缩，减少存储空间 |
| **Radix Tree** | 多分支，快速遍历 | 最多 16 个子节点（十六进制字符集） |

以太坊使用四种 MPT 树：

- **State Trie**：全局状态树，存储所有账户信息（余额、nonce、storageRoot、codeHash）
- **Storage Trie**：每个合约独立的存储树，存储合约的持久化数据
- **Transaction Trie**：每个区块的交易树，记录本区块所有交易
- **Receipt Trie**：每个区块的收据树，记录每笔交易的执行结果和日志

MPT 的核心价值在于：**轻客户端只需下载区块头（包含四个树根哈希），就可以通过 Merkle Proof 验证任意账户的余额或合约的存储值，无需信任全节点。**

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
    participant User as Wallet
    participant Mempool as Mempool
    participant Builder as Block Builder
    participant Validator as Validator
    participant Chain as Blockchain

    User->>User: 1. Sign tx with private key
    User->>Mempool: 2. Broadcast tx to P2P network
    Mempool->>Builder: 3. Sort by gas price
    Builder->>Builder: 4. Build new block
    Builder->>Builder: 5. Execute PoW or PoS
    Builder->>Validator: 6. Broadcast new block
    Validator->>Validator: 7. Verify block validity
    Validator->>Chain: 8. Block appended
    Chain->>User: 9. Tx confirmed (after N blocks)
```

> **交易生命周期**：用户用私钥签名 → 广播到节点的交易内存池 → 区块构建者按 Gas 价格排序并打包 → 构建新区块 → 广播给其他节点验证 → 区块上链 → 经过 N 个后续区块后确认。

### 区块链接与分叉示意

```mermaid
graph LR
    subgraph MAIN["Main Chain"]
    B100[Block 100] --> B101[Block 101]
    B101 --> B102[Block 102]
    B102 --> B103[Block 103]
    end
    
    B101 --> F101[Block 101 prime]
    F101 --> F102[Block 102 prime]
    
    style B100 fill:#4ade80,color:#000
    style B101 fill:#4ade80,color:#000
    style B102 fill:#4ade80,color:#000
    style B103 fill:#4ade80,color:#000
    style F101 fill:#f87171,color:#000
    style F102 fill:#f87171,color:#000
```

> **绿色 = 主链（最长链）**，红色 = 孤块/分叉。节点总是跟随累计工作量最大的链。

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

5. **EIP-155 解决了什么问题？**
   → 跨链重放攻击。在签名中包含 chainId，使同一笔签名交易无法在不同链上重放。签名 v 值 = {0,1} + chainId × 2 + 35

6. **Nonce 的两个核心作用？**
   → 防重放攻击（每笔交易有唯一 nonce）
   → 保证交易顺序（节点按 nonce 严格递增执行）
   → Nonce 间隙会阻塞后续交易

7. **51% 攻击能做什么，不能做什么？**
   → 能：双花、阻止交易确认、重组链
   → 不能：伪造签名、盗取他人资产（没有私钥）、修改共识规则
   → 核心约束：攻击者只能控制"包含哪些交易"，不能控制"交易内容"

## 参考资料

- [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) — 中本聪 2008 年发表的比特币白皮书，区块链技术的起源
- [Ethereum Whitepaper](https://ethereum.org/en/whitepaper/) — Vitalik Buterin 提出的以太坊白皮书，引入智能合约和通用区块链
- [Ethereum Development Documentation](https://ethereum.org/en/developers/docs/) — 以太坊官方开发文档，涵盖区块、交易、Gas、共识等核心概念
- [Mastering Ethereum](https://github.com/ethereumbook/ethereumbook) — Andreas Antonopoulos 的开源书籍，深入讲解以太坊架构
- [EIP-155: Simple Replay Attack Protection](https://eips.ethereum.org/EIPS/eip-155) — 引入 chainId 防止跨链重放攻击
- [EIP-1559: Fee Market Change](https://eips.ethereum.org/EIPS/eip-1559) — 以太坊 Gas 费用机制改革提案，引入 baseFee + priorityFee
- [Ethereum Consensus Mechanisms](https://ethereum.org/en/developers/docs/consensus-mechanisms/) — 官方对 PoW/PoS/Gasper 共识机制的详细说明
- [Gasper: Combining GHOST and Casper](https://arxiv.org/abs/2003.03052) — 以太坊 Gasper 共识论文
- [L2Beat](https://l2beat.com/) — Layer 2 项目数据汇总，理解以太坊扩容生态
