# MEV 深入

## 技术背景

MEV（Maximal Extractable Value，最大可提取价值）是区块链领域的「暗黑物理学」——它并非设计出来的功能，而是区块链交易排序机制中「涌现」出的博弈行为。

在以太坊等公链中，交易在被矿工/验证者打包进区块之前存在于公开的 mempool（内存池）中。任何人都可以看到这些待处理交易，而区块生产者有权决定交易的包含和顺序。这让「提前看到交易 → 抢先插入自己的交易 → 获利」成为可能。

最初 MEV 指 Miner Extractable Value，因为 PoW 时代的矿工控制出块顺序。以太坊转向 PoS 后，改为 Maximal Extractable Value，因为不仅是验证者，搜索者（Searcher）、构建者（Builder）、中继者（Relay）都参与了这个生态。

## 解决的痛点

MEV 本身是一个「需要被管理和缓解」的问题，而非解决方案：

| 问题 | 影响 |
|------|------|
| 三明治攻击 | 普通用户的 swap 被前后夹击，承受额外滑点 |
| 抢先跑 (Frontrunning) | 套利者的交易被机器人抢先 |
| 链上拥堵 | 搜索者竞相抬高 Gas，挤压正常用户 |
| 共识层不稳定 | MEV 激励验证者重组区块（time-bandit attack） |
| 协议收益流失 | DeFi 协议创造的 MEV 被搜索者/验证者捕获而非协议自身 |

## 核心模块与 Demo 代码

### 1. 三明治攻击原理

```solidity
// 受害者交易：在 Uniswap 用 10 ETH 买 LINK
// 攻击者看到这笔交易在 mempool 中，构造三明治：

// 前置交易（front-run）：攻击者用 50 ETH 买 LINK → LINK 价格上涨
// 受害者交易：用 10 ETH 买 LINK → 以更差的价格买入
// 后置交易（back-run）：攻击者卖出刚才买的 LINK → 以更高价格卖出，获利

contract SandwichBot {
    function executeSandwich(
        address pool,
        address victimTx // 从 mempool 获取的目标交易
    ) external {
        uint256 ethAmount = 50 ether;
        
        // 1. Frontrun: 先买 LINK
        // swap ETH → LINK
        uniswap.swapExactETHForTokens(ethAmount, pool);
        
        // 2. 受害者交易会在这个区块中执行（以更差的价格）
        // （不需要攻击者触发，mev-boost 构建者会按 Gas 费排序）
        
        // 3. Backrun: 卖出 LINK
        // swap LINK → ETH
        uniswap.swapExactTokensForETH(linkBalance, pool);
        
        // 利润 = 卖出的 ETH - 50 ETH - Gas 费
    }
}
```

### 2. Flashbots / MEV-Boost 架构

```typescript
// MEV-Boost 中的角色
enum Participant {
  Searcher,  // 搜索者：发现 MEV 机会，构造 bundle
  Builder,   // 构建者：聚合多个 bundle，构建完整区块
  Relay,     // 中继者：在 Builder 和 Proposer 之间传递区块
  Proposer,  // 提议者：验证者，选择出价最高的区块
}

// searcher 通过 mev_sendBundle 提交 bundle 到 Flashbots relay
interface MevBoostAPI {
  // Bundle: 一组按序执行的交易（保证原子性）
  // 可以是：frontrun + victim + backrun 三笔交易
  
  sendBundle: {
    txs: string[];         // 交易列表
    blockNumber: number;   // 目标区块
    minTimestamp?: number; // 可选时间约束
    maxTimestamp?: number;
  }
  
  // Builder 提交区块到 Relay
  submitBlock: {
    block: ExecutionPayload;
    value: bigint;         // 给 Proposer 的支付金额
  }
}
```

### 3. 链上 MEV 保护 — CowSwap (CoW Protocol)

```solidity
// CowSwap 使用批量拍卖替代 AMM 单笔交易
// 用户提交「意图」(intent) 而非交易，由 Solver 在链下匹配

contract CoWSwap {
    struct Order {
        address sellToken;
        address buyToken;
        uint256 sellAmount;
        uint256 buyAmount;  // 最小愿意接受的 buyAmount
        uint256 validTo;
        bytes32 appData;
    }
    
    // 用户只提交限价单
    function placeOrder(Order memory order) external {
        // 订单在链下被 Solver 批量处理
        // 同一批次内，交易价格统一（Coincidence of Wants）
        // 不存在 front-run 空间
    }
}
```

### 4. 协议层 MEV 捕获

```solidity
// 通过 Hook 捕获协议自身创造的 MEV
// Uniswap V4: 自定义手续费方案

contract MevAwareHook is IHooks {
    // 在 swap 时捕获部分 MEV
    function afterSwap(
        address,
        PoolKey calldata key,
        IPoolManager.SwapParams calldata params,
        BalanceDelta delta,
        bytes calldata
    ) external returns (bytes4, int128) {
        // 动态手续费：高波动时提高费率
        uint24 dynamicFee = calculateDynamicFee();
        // 这部分收益归 LP 或协议金库，而非 MEV 搜索者
        
        return (IHooks.afterSwap.selector, 0);
    }
    
    function calculateDynamicFee() internal view returns (uint24) {
        // 基于波动率指数调整手续费
        // 减少套利者利润空间，将其转化为协议收入
    }
}
```

### 5. MEV 检测与模拟

```typescript
// 使用 Foundry 模拟 MEV 攻击
// test/Sandwich.t.sol
contract SandwichTest is Test {
    function testSandwichProtection() public {
        // 1. 部署 Uniswap 池和代币
        // 2. 部署受害者合约
        // 3. 模拟 mempool 交易
        // 4. 验证受害者滑点保护是否生效
        
        vm.createSelectFork("https://eth-mainnet.g.alchemy.com/v2/...");
        
        // 测试三明治攻击场景
        address victim = makeAddr("victim");
        address attacker = makeAddr("attacker");
        
        // deal tokens...
        // execute sandwich...
        // assert victim's minAmountOut was respected
    }
}

// 链下 MEV 检测脚本
async function detectSandwich(txHash: string) {
    const tx = await provider.getTransaction(txHash);
    const block = await provider.getBlock(tx.blockNumber!);
    
    // 在同一区块中检查前后交易
    const txIndex = block.transactions.indexOf(txHash);
    const prevTx = block.transactions[txIndex - 1];
    const nextTx = block.transactions[txIndex + 1];
    
    // 如果前后交易都调用同一个池子，可能是三明治
    // 需要进一步分析交易内容判断
}
```

### 6. 隐私交易 — 加密 Mempool

```solidity
// SUAVE / Shutter Network：加密 mempool
// 交易内容在被打包前对验证者也加密
// 只有 block 构建完成后才解密

// 使用阈值加密（Threshold Encryption）
// 用户用网络公钥加密交易 → 提交到加密 mempool
// 验证者选出一批交易后，由密钥持有者委员会解密
// 验证者按 Gas 排序但不改变内容
```

## 核心原理

### 三明治攻击的精确机制

三明治攻击（Sandwich Attack）利用的是**交易排序权 + 滑点容忍度**：

```
受害者交易: 用 100 ETH 换 $X USDC（滑点容忍 0.5%）
攻击者: 在受害者之前买入 → 受害者推高价格 → 在受害者之后卖出
```

```mermaid
sequenceDiagram
    participant Pool as USDC/ETH 池
    participant Attacker as 攻击者
    participant Victim as 受害者交易
    participant Builder as 区块构建者

    Note over Pool: 初始: 2000 USDC/ETH

    Attacker->>Builder: 提交买入交易 (高 Gas)
    Note over Builder: MEV 搜索者发现受害者交易在 mempool
    
    Attacker->>Pool: 前置交易: 买入 ETH
    Note over Pool: 价格: 2000 → 2020 USDC/ETH

    Victim->>Pool: 受害者交易: 用 USDC 买入 ETH
    Note over Pool: 价格: 2020 → 2040 USDC/ETH

    Attacker->>Pool: 后置交易: 卖出 ETH
    Note over Pool: 攻击者获利: (2040-2020) × 数量 - Gas

    Note over Builder: Bundle 原子执行: 前置 + 受害者 + 后置
```

### MEV 的经济学模型

MEV（Miner/Maximal Extractable Value）是**区块生产者从交易排序、插入和审查中提取的价值**：

```
MEV = max(交易排序收益, 交易插入收益, 交易审查收益)
```

- **套利 MEV**：DEX 价格不一致时套利，使价格趋同（正面）
- **清算 MEV**：竞争清算借贷协议中的水下头寸（正面）
- **三明治 MEV**：前端跑 + 受害者 + 后端跑（负面，纯粹剥削）

**Flashbots 的解决方案**：通过 MEV-Boost 将区块构建权外包给专业 builder，使用 sealed-bid 拍卖消除公开 mempool 的 front-running。

## 面试核心

**Q1: 什么是三明治攻击？如何防御？**
> 攻击者在 mempool 中看到你的 swap 交易后：(1) 在你之前买入同一 token 推高价格；(2) 你的交易以更差价格成交；(3) 攻击者在你之后卖出获利。防御手段：(a) 设置滑点容忍度（如 0.5%），超出则回滚；(b) 使用 Flashbots/私有 mempool 隐藏交易；(c) 使用批量拍卖协议（如 CowSwap）；(d) 使用 RFQ 系统（如 Hashflow 的签名报价）。

**Q2: MEV-Boost 中 Proposer-Builder Separation (PBS) 解决了什么问题？**
> PBS 将区块构建和区块提议分离：验证者（Proposer）不需要运行复杂的 MEV 搜索算法，只需选择 Builder 给出的出价最高的区块。这降低了验证者门槛、减少了中心化风险，但也引入了中继（Relay）的信任假设。当前 PBS 是「协议外」的（通过 mev-boost），未来可能会被纳入以太坊协议本身（enshrined PBS）。

**Q3: MEV 一定是坏事吗？**
> 并非完全负面。一部分 MEV 是正面的：套利让各 DEX 之间价格一致、清算让借贷协议避免坏账。问题在于 MEV 的分配不均——协议和用户创造的价值被搜索者和验证者提取。好的设计（如 V4 hooks）能将 MEV 内部化回协议。

**Q4: Flashbots 的「bundle」和普通交易有什么区别？**
> Bundle 是一组有原子性保证的交易序列，且不会被 mempool 拆分。Bundle 的另一关键特性是隐私——交易不会在公共 mempool 曝光，只有在被打包进区块后才会公开。这防止了三明治攻击者提前看到。

## 参考资料

- [Flashbots 文档](https://docs.flashbots.net/) — MEV 研究和解决方案先驱
- [MEV-Boost 文档](https://boost.flashbots.net/) — 以太坊 PBS (Proposer-Builder Separation)
- [EigenPhi: MEV 数据分析](https://eigenphi.io/) — MEV 市场数据和分析平台
- [MEV-Explore (已归档)](https://explore.flashbots.net/) — 历史 MEV 数据浏览器
- [Ethereum PBS 规范](https://ethereum.github.io/builder-specs/) — 提案者-构建者分离协议规范
- [Flashbots Protect RPC](https://docs.flashbots.net/flashbots-protect/overview) — 用户 MEV 保护工具
