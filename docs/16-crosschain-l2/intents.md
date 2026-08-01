# Intents 架构（UniswapX / CoWSwap / Solver / 订单流）

## 背景与痛点

传统 AMM 交易模型是"用户指定交易路径"：用户在 Uniswap 前端输入"ETH → USDC"，前端计算出最优路径，用户签名执行。这是"交易（Transaction）"范式。

Intents 架构翻转了这个模型：用户只表达"我想要什么结果"（Intent），而不指定"怎么达成"——由专业 Solver 竞争找出最优路径并执行。

核心痛点：**(1) MEV 掠夺**——传统 AMM 中用户的交易暴露在公开 mempool，被 MEV bots 抢跑/三明治攻击；(**2) 路径优化**——普通用户不知道应该走 Uniswap V3 还是 Curve 还是聚合多个池子；**(3) 失败的交易仍需付 Gas**——用户发送交易但滑点太大导致 revert，白白浪费 gas；**(4) 跨链碎片化**——在不同链上持有资产，想要统一执行却需要自己管理每条链上的 gas 和桥接。

## 核心模块

### 1. Intent 交易流程

```
传统 AMM:
用户 → 指定路径(ETH→USDC via USDC/ETH 0.3% pool) → 执行 → 结果

Intents:
用户 → 表达意图("用最少 1000 USDC 换 ETH") → Solver 竞争 → 最优路径 → 结果

流程:
1. 用户签名一个 Intent (off-chain message)
2. Solver 网络接收 Intent
3. Solver 竞争：计算最优路径 + 报价
4. 最优 Solver 获得执行权
5. Solver 在链上执行（使用自己的流动性或聚合多个 DEX）
6. 用户收到 >= 指定数量的输出
```

### 2. UniswapX 实现

```solidity
// Dutch Order —— UniswapX 的 Intent 类型
struct DutchOrder {
    address inputToken;
    address outputToken;
    uint256 startAmount;    // 初始输入量
    uint256 endAmount;      // 最终输入量（随时间衰减）
    uint256 startOutput;    // 初始输出量
    uint256 endOutput;      // 最终输出量（随时间增加）
    uint256 startTime;      // 订单开始时间
    uint256 endTime;        // 订单过期时间
    address swapper;        // 用户
    uint256 nonce;          // 防重放
    // ... 更多字段
}

// Reactor: 链上结算合约
contract UniswapXReactor {
    function execute(DutchOrder calldata order, bytes calldata sig) external {
        // 1. 验证签名
        require(verify(order, sig), "invalid signature");
        
        // 2. 当前衰减后的价格
        uint256 decayedInput = decay(order.startAmount, order.endAmount, 
                                      order.startTime, order.endTime, block.timestamp);
        
        // 3. 从用户转走 input
        IERC20(order.inputToken).transferFrom(order.swapper, msg.sender, decayedInput);
        
        // 4. Solver 必须提供 >= output
        uint256 output = IERC20(order.outputToken).balanceOf(address(this));
        IERC20(order.outputToken).transfer(order.swapper, output);
    }
}
```

### 3. CoWSwap —— Batch Auction

```typescript
// CoWSwap 的订单提交
const order = {
  sellToken: '0xETH_ADDRESS',
  buyToken: '0xUSDC_ADDRESS',
  sellAmount: parseEther('1').toString(),
  buyAmount: (1900 * 1e6).toString(),  // 最少拿到 1900 USDC
  validTo: Math.floor(Date.now() / 1000) + 1800, // 30 min
  appData: '0x...',
  feeAmount: '0',
  kind: 'sell',
  partiallyFillable: false,
}

// 提交到 CoW Protocol API
const orderUid = await cowSdk.signOrder(order)
await cowSdk.cowApi.sendOrder(order)
```

CoWSwap 的特色：
- **批量拍卖**：所有同批次订单统一价格清算
- **Coincidence of Wants**：如果 A 想用 ETH 换 USDC，B 想用 USDC 换 ETH → 直接匹配，无需 AMM
- **MEV 保护**：交易不走公开 mempool

### 4. ERC-7683 —— 跨链 Intent 标准

```solidity
// ERC-7683: 标准化的跨链 Intent
struct Intent {
    address filler;       // 可选指定 filler
    address originChain;
    uint256[] openDeadlines;     // 各链过期时间
    uint256[] openResolverGas;   // 各链 gas 补偿
    bytes[] callDatas;           // 各链执行逻辑
}

// Filler 在源链锁定资金 → 目标链执行 → 证明 → 源链释放
```

### 5. 基于 Intent 的 MEV 保护

```
传统: 用户交易 → mempool → MEV bot 看到 → sandwich attack
                           → block builder 看到 → frontrun

Intent: 用户签名 intent → 直接发给可信 Solver
        → Solver 执行（使用 Flashbots/MEV-Boost 私有提交）
        → 交易不经过公开 mempool → 无法 sandwich

UniswapX 额外保护:
  - 订单使用 exclusive filler（前 N 秒只有指定 filler 能执行）
  - 即使 filler 失败，订单也在衰减 → 用户总是拿到 >= 指定价格
```

## 核心原理

### Intents 的范式转变

Intents（意图）是对传统交易模型的根本性重构：

**传统模型**：用户指定 **how**（路径、滑点、DEX）
**Intents 模型**：用户指定 **what**（想要什么结果），Solver 竞争给出最优路径

```
传统: "在 Uniswap 上用 100 USDC 换 ETH，滑点 0.5%"
Intent: "我想用最多 100 USDC 换至少 X ETH，越快越好"
```

```mermaid
sequenceDiagram
    participant User as 用户
    participant API as Intent API
    participant Solver as Solver 网络
    participant Chain as 区块链

    User->>API: 提交 Intent<br/>"用 100 USDC 买至少 0.05 ETH"
    API->>Solver: 广播 Intent

    Note over Solver: Solver A: Uniswap V3 路径<br/>Solver B: Curve + 1inch 路径<br/>Solver C: 自己的流动性池

    Solver->>Solver: 竞争出最优解
    
    Note over Solver: Solver B 胜出: 0.052 ETH

    Solver->>Chain: 执行最优路径
    Chain-->>User: 收到 0.052 ETH
    Solver-->>Solver: 赚取 0.002 ETH 滑点收益
```

### 为什么 Intents 可以防御 MEV？

- 用户不暴露具体交易路径 → 攻击者无法精确 front-run
- Solver 使用自己的流动性或批量执行 → 交易不在公开 mempool
- 链下拍卖（如 UniswapX 的 Dutch auction）→ 价格发现发生在链下

但代价是引入新的信任假设：**Solver 必须诚实执行**——否则可能给出次优价格。

## 面试痛点与核心逻辑

**Q: Intents vs 传统 AMM 交易的本质区别？**
- 传统: 用户指定 How（路径、滑点、gas）
- Intents: 用户指定 What（输入、最小输出、截止时间）
- Intents 将执行优化外包给专业做市商/Solver

**Q: Solver 如何赚钱？**
- 价格差价：Solver 给用户的价格 vs 自己执行的实际价格
- 批量优化：同一批次内多个订单的净额清算减少 gas
- 跨链套利：利用不同链间的价差

**Q: Intent 架构的风险？**
- Solver 中心化：如果只有少数 Solver 竞争，可能形成垄断
- 报价透明度：用户无法验证 Solver 是否给了最优价格
- 订单流拍卖（OFA）可能被利用

**核心逻辑**：Intents = "告诉我你想要什么，我来搞定怎么得到"——将路径规划和执行权从用户转移到专业参与者，提升效率并保护用户免受 MEV 侵害。

## 参考资料

- [UniswapX 文档](https://docs.uniswap.org/contracts/uniswapx/overview) — 意图驱动的 DEX 协议
- [CoW Protocol 文档](https://docs.cow.fi/) — 基于批量拍卖的意图交易协议
- [1inch Fusion](https://docs.1inch.io/docs/fusion-swap/introduction/) — 1inch 意图驱动交易模式
- [Anoma 文档](https://docs.anoma.net/) — 意图为中心的区块链架构
- [Across Protocol](https://docs.across.to/) — 意图驱动的跨链桥协议
- [Essential: 意图基础设施](https://docs.essential.builders/) — 意图驱动的区块链基础设施
