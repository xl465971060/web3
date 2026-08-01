# AMM 做市商 (Uniswap V2/V3/V4)

## 技术背景

传统金融市场依赖订单簿（Order Book）进行交易撮合：买家和卖家分别挂单，做市商提供流动性、缩小买卖价差。然而这套机制在区块链上遭遇了严重瓶颈。

以太坊等公链的出块时间（12s）和 Gas 成本使得高频做市、连续挂单撤单几乎不可行。2016-2018 年间，EtherDelta 等早期 DEX 尝试链上订单簿，但流动性极度分散、Gas 消耗巨大、用户体验糟糕。

2018 年，Vitalik Buterin 在 Reddit 上提出了「恒定乘积做市商」的构想，Hayden Adams 受此启发，在 2018 年 11 月部署了 Uniswap V1。AMM（Automated Market Maker，自动化做市商）由此诞生，彻底改变了链上资产交换的范式。

## 解决的痛点

| 痛点 | 传统方案 | AMM 方案 |
|------|---------|---------|
| 流动性门槛 | 专业做市商才能提供 | 任何人都可以存入资产成为 LP |
| Gas 成本 | 每笔挂单撤单都需上链 | 只需 swap 交易上链 |
| 交易对手方 | 需要匹配买卖双方 | 直接与流动性池交易 |
| 长尾资产 | 无做市商愿意覆盖 | 任何人可为任何代币创建池 |
| 去中心化程度 | 依赖中心化撮合引擎 | 完全由智能合约驱动 |

## 核心模块与 Demo 代码

### 1. 恒定乘积公式 (x × y = k)

这是 Uniswap V2 的核心数学。设池中有 x 个 Token A 和 y 个 Token B，恒有 `x × y = k`。交易后 k 不变（除去手续费）。

```solidity
// Uniswap V2 核心公式的简化实现
contract SimpleAMM {
    // x * y = k
    function getAmountOut(
        uint256 amountIn,
        uint256 reserveIn,
        uint256 reserveOut
    ) public pure returns (uint256 amountOut) {
        // 0.3% 手续费
        uint256 amountInWithFee = amountIn * 997;
        uint256 numerator = amountInWithFee * reserveOut;
        uint256 denominator = reserveIn * 1000 + amountInWithFee;
        amountOut = numerator / denominator;
    }
}
```

### 2. 流动性提供与 LP Token

```solidity
// LP Token 铸造逻辑
contract LiquidityProvider {
    function addLiquidity(
        uint256 amountADesired,
        uint256 amountBDesired
    ) external returns (uint256 liquidity) {
        (uint256 reserveA, uint256 reserveB) = getReserves();
        
        if (totalSupply == 0) {
            // 首次添加：liquidity = sqrt(amountA * amountB) - MINIMUM_LIQUIDITY
            liquidity = sqrt(amountADesired * amountBDesired) - 1000;
        } else {
            // 按现有比例计算
            uint256 liquidityA = amountADesired * totalSupply / reserveA;
            uint256 liquidityB = amountBDesired * totalSupply / reserveB;
            liquidity = liquidityA < liquidityB ? liquidityA : liquidityB;
        }
        
        _mint(msg.sender, liquidity);
    }
}
```

### 3. Uniswap V3 — 集中流动性

V3 的核心创新：LP 可以选择在特定价格区间提供流动性，大幅提高资本效率。

```solidity
// V3 头寸管理（简化）
contract ConcentratedLiquidity {
    struct Position {
        int24 tickLower;   // 价格下限（用 tick 表示）
        int24 tickUpper;   // 价格上限
        uint128 liquidity; // 在该区间内的流动性
    }
    
    // 添加集中流动性
    function mint(
        address recipient,
        int24 tickLower,
        int24 tickUpper,
        uint128 amount,
        bytes calldata data
    ) external returns (uint256 amount0, uint256 amount1) {
        // 在 [tickLower, tickUpper] 区间内添加流动性
        // 实际需要复杂的 tick 计算和价格映射
        // ...
    }
    
    // 计算当前价格对应的 tick
    function getTickAtPrice(uint160 sqrtPriceX96) public pure returns (int24 tick) {
        // sqrtPriceX96 到 tick 的转换
        // tick = log_{1.0001}(price)
    }
}
```

### 4. Uniswap V4 — Hooks 架构

V4 的核心是「单例合约 + Hooks」：所有池共享一个合约，每个池可以挂载自定义 Hook 合约，在 swap/LP/捐赠等生命周期节点执行自定义逻辑。

```solidity
// V4 Hooks 接口（简化）
interface IHooks {
    // 在 swap 之前调用，返回覆盖的 fee
    function beforeSwap(
        address sender,
        PoolKey calldata key,
        IPoolManager.SwapParams calldata params,
        bytes calldata hookData
    ) external returns (bytes4, BeforeSwapDelta, uint24);

    // 在 swap 之后调用
    function afterSwap(
        address sender,
        PoolKey calldata key,
        IPoolManager.SwapParams calldata params,
        BalanceDelta delta,
        bytes calldata hookData
    ) external returns (bytes4, int128);
    
    // 在添加/移除流动性之前
    function beforeModifyLiquidity(
        address sender,
        PoolKey calldata key,
        IPoolManager.ModifyLiquidityParams calldata params,
        bytes calldata hookData
    ) external returns (bytes4);
}

// PoolKey 定义
struct PoolKey {
    Currency currency0;
    Currency currency1;
    uint24 fee;
    int24 tickSpacing;
    IHooks hooks;  // 关联的 Hook 合约
}
```

### 5. 无常损失计算

```typescript
// TypeScript: 无常损失计算器
function impermanentLoss(priceRatio: number): number {
  // priceRatio = 新价格 / 初始价格
  const sqrtRatio = Math.sqrt(priceRatio);
  const valueInPool = 2 * sqrtRatio;        // 池中资产价值
  const valueIfHeld = 1 + priceRatio;       // 持有不动的价值
  const il = (valueInPool / valueIfHeld) - 1;
  return il * 100; // 百分比
}

// 示例：价格涨到 5 倍
console.log(impermanentLoss(5)); // ≈ -25.46% （相比持有）
console.log(impermanentLoss(0.5)); // ≈ -5.72% （价格跌一半）
```

## 核心原理

### 恒定乘积做市商的数学推导

Uniswap V2 的核心公式 `x × y = k` 源于一个经济学约束：**流动性永不枯竭**。

**推导过程**：

设池中有 x 个 Token A，y 个 Token B。用户用 Δx 个 A 换取 Δy 个 B。交易前后 k 不变：

```
x × y = k
(x + Δx) × (y - Δy) = k
```

展开：
```
xy = (x + Δx)(y - Δy)
xy = xy - x·Δy + y·Δx - Δx·Δy
x·Δy = y·Δx - Δx·Δy
Δy = (y·Δx) / (x + Δx)
```

考虑 0.3% 手续费后：
```
Δy = (0.997·y·Δx) / (x + 0.997·Δx)
```

**价格发现机制**：交易前的瞬时价格 p = y/x。当 Δx 增大时，Δy/Δx 减小——大额交易承受更高的滑点。这是 AMM 的天然定价机制。

```mermaid
graph TD
    subgraph "x × y = k 曲线"
        K["恒定乘积曲线<br/>x × y = k"]
    end
    
    A["初始状态<br/>(x=100, y=100, k=10000)"] -->|"买入 10 A"| B["(x=90, y≈111.1)<br/>价格 = 111.1/90 ≈ 1.23"]
    B -->|"买入 10 A"| C["(x=80, y=125)<br/>价格 = 125/80 ≈ 1.56"]
    
    A -->|"价格 = 1.0"| P1["滑点: 0%"]
    B -->|"价格 ≈ 1.23"| P2["滑点: ~23%"]
    C -->|"价格 ≈ 1.56"| P3["滑点: ~56%"]

    style K fill:#60a5fa,color:#000
    style A fill:#4ade80,color:#000
```

### 无常损失的数学本质

无常损失 = AMM 自动再平衡导致的"机会成本"：

当价格从 p₀ 变为 p₁ 时，LP 在池中的资产价值 / 持有不动的价值：

```
IL = (2√(p₁/p₀)) / (1 + p₁/p₀) - 1
```

- 价格涨 5 倍（p₁/p₀ = 5）：IL ≈ -25.5%
- 价格涨 1.5 倍：IL ≈ -2.0%
- 价格跌 50%：IL ≈ -5.7%

关键洞察：**IL 只与价格比有关，与池规模无关**。且 IL 在价格回到初始值时消失——这也是"无常"（impermanent）名称的由来。

## 面试核心

**Q1: 为什么 Uniswap V2 用 `x × y = k` 而不是 `x + y = k`？**
> 恒定和公式会导致池中某资产被完全掏空（流动性耗尽）。恒定乘积保证无论交易量多大，池中始终有两种资产，价格随供需连续变化而不会出现断崖。

**Q2: V3 集中流动性如何提高资本效率？**
> V2 中 LP 的流动性分布在 `[0, ∞]` 全价格区间，大部分流动性闲置。V3 允许 LP 将流动性集中在预期交易价格附近（如 `[0.95, 1.05]`），同样资金可实现 10-100 倍深度。但代价是 LP 需主动管理头寸，且价格离开区间后 LP 停止赚手续费。

**Q3: V4 Hooks 与传统可升级合约有什么区别？**
> Hooks 是无状态/轻状态的、部署在池创建时的一次性选择，不可更改。这保留了去中心化和确定性，同时允许无限扩展（TWAMM、动态手续费、限价单等）。传统可升级代理有管理员风险。

**Q4: 无常损失的本质是什么？**
> 无常损失不是真正的"损失"，而是 AMM 自动再平衡导致的「机会成本」——相比简单持有，LP 在价格剧烈波动时少赚了。它源于 AMM 在价格上涨时卖出、下跌时买入的机制。只有当 LP 移除流动性时，「无常」才变成「有常」。

## 参考资料

- [Uniswap V2 白皮书](https://docs.uniswap.org/contracts/v2/overview) — Uniswap V2 恒定乘积 AMM 协议
- [Uniswap V3 文档](https://docs.uniswap.org/contracts/v3/overview) — 集中流动性 AMM 协议
- [Uniswap V4 文档](https://docs.uniswap.org/contracts/v4/overview) — Hooks 驱动的可扩展 AMM
- [Balancer 白皮书](https://docs.balancer.fi/) — 多资产加权池 AMM
- [Curve 稳定币 AMM](https://curve.readthedocs.io/) — 针对稳定资产优化的 AMM 公式
- [EIP-7535: ERC-4626 Tokenized Vault](https://eips.ethereum.org/EIPS/eip-4626) — 收益聚合器代币化金库标准
