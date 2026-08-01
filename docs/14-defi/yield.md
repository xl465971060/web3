# 收益聚合器

## 技术背景

DeFi 生态的「收益层」碎片化严重：各协议提供不同的收益率，且收益来自不同来源（交易手续费、借贷利息、代币激励）。普通用户面临两个难题：

1. **信息不对称**：数十个协议、上百个池，哪个收益率最高、最安全？
2. **操作复杂**：手动在不同协议之间存入、取出、复投，Gas 成本高且需要持续监控

2020 年 DeFi Summer 期间，Yearn Finance（由 Andre Cronje 创建）开创了「收益聚合器」（Yield Aggregator）品类——用户存入资产，策略合约自动将资金分配到最优收益池并复投。此后涌现了 Beefy、Harvest Finance、Autofarm 等同类产品。

## 解决的痛点

| 痛点 | 说明 | 聚合器方案 |
|------|------|-----------|
| 策略选择 | 用户需自己判断哪个协议收益最优 | 链上/链下策略引擎自动选择 |
| 复投 (Compounding) | 手动收集奖励并再投资，Gas 不划算 | 批量复投，Gas 成本由所有用户分摊 |
| 收益波动 | APY 时常变化，需要切换协议 | 策略自动切换（移仓） |
| 多链管理 | 资金分散在多条链 | 统一的 vault 接口 |

## 核心模块与 Demo 代码

### 1. Vault 架构

Yearn V2/V3 的 Vault 是一个代币化收益金库：用户存入底层资产获得 yvToken，Vault 内的资金被分配给策略合约进行收益耕种。

```solidity
// Yearn V2 Vault 简化实现
contract Vault is ERC20 {
    IERC20 public token;           // 底层资产（如 USDC）
    address public strategy;       // 当前活跃策略
    
    uint256 public pricePerShare;  // 1 yvToken 能兑换多少底层资产（持续增长）
    uint256 public totalDebt;      // 借给策略的总金额
    
    // 存入
    function deposit(uint256 amount) external returns (uint256 shares) {
        // 先结算（收集策略收益）
        _earn();
        
        token.transferFrom(msg.sender, address(this), amount);
        
        if (totalSupply == 0) {
            shares = amount;
        } else {
            shares = amount * totalSupply / (pricePerShare / 1e18);
        }
        
        _mint(msg.sender, shares);
    }
    
    // 提取
    function withdraw(uint256 shares) external returns (uint256 amount) {
        amount = shares * pricePerShare / 1e18;
        _burn(msg.sender, shares);
        
        // 如果 Vault 中余额不足，从策略中赎回
        if (token.balanceOf(address(this)) < amount) {
            uint256 needed = amount - token.balanceOf(address(this));
            IStrategy(strategy).withdraw(needed);
        }
        
        token.transfer(msg.sender, amount);
    }
    
    // 将闲置资金分配给策略
    function _earn() internal {
        uint256 balance = token.balanceOf(address(this));
        if (balance > 0) {
            token.approve(strategy, balance);
            IStrategy(strategy).deposit(balance);
        }
    }
}
```

### 2. 策略合约

```solidity
// 策略合约接口
interface IStrategy {
    function deposit() external;                    // 接收资金
    function withdraw(uint256 amount) external;     // 回撤资金
    function estimatedTotalAssets() external view returns (uint256); // 总资产估值
    function harvest() external;                    // 收菜 + 复投
}

// 一个将 USDC 存入 Aave 并复投的策略示例
contract AaveLendingStrategy is IStrategy {
    IERC20 public want;         // USDC
    IERC20 public aToken;       // aUSDC (Aave 存款凭证)
    IAavePool public aave;
    
    // Vault 拨款时调用
    function deposit() external {
        uint256 balance = want.balanceOf(address(this));
        want.approve(address(aave), balance);
        aave.deposit(address(want), balance, address(this), 0);
    }
    
    // 收菜：收集 Aave 利息和奖励代币，换成更多 USDC 重新存入
    function harvest() external {
        // 1. 领取 Aave 奖励 (stkAAVE 等)
        // 2. 将奖励代币通过 DEX 换成 USDC
        // 3. 将 USDC 重新存入 Aave
        // 这样实现了复利效果
    }
    
    function withdraw(uint256 amount) external {
        // 从 Aave 提取
        aave.withdraw(address(want), amount, msg.sender);
    }
    
    function estimatedTotalAssets() external view returns (uint256) {
        // aUSDC 余额 + 可领取奖励的估值
        return aToken.balanceOf(address(this));
    }
}
```

### 3. 复投数学

```typescript
// 复利计算器：对比简单利息和复利
function compoundApy(apr: number, compoundsPerYear: number): number {
  // APY = (1 + APR/n)^n - 1
  return Math.pow(1 + apr / compoundsPerYear, compoundsPerYear) - 1;
}

// 每日复投 vs 每周复投
const apr = 0.10; // 10% APR
console.log(`每日复投 APY: ${(compoundApy(apr, 365) * 100).toFixed(2)}%`);
// 每日复投 APY: 10.52%
console.log(`每周复投 APY: ${(compoundApy(apr, 52) * 100).toFixed(2)}%`);
// 每周复投 APY: 10.51%

// 关键问题：复投频率越高 APY 越高，但 Gas 成本也随之增加
// 聚合器需要在两者之间找最优平衡点
```

### 4. 健康检查与风控

```solidity
// Yearn 健康检查接口
interface IHealthCheck {
    // 策略变更前检查
    function check(
        uint256 profit,    // 预期收益
        uint256 loss,     // 预期亏损
        uint256 debt,     // 资金规模
        uint256 protocolFees
    ) external view returns (bool);
}

// 风控措施包括：
// - 单策略资金上限 (cap)
// - 最大亏损容忍度
// - 流动性要求（多长时间能全部撤离）
// - 多层签名控制策略切换
```

### 5. 多策略轮换

```go
// Go: 策略轮换引擎（链下部分）
type StrategyEngine struct {
    vaults map[string]*VaultState
}

func (e *StrategyEngine) Rebalance() {
    for _, vault := range e.vaults {
        bestStrategy := e.findBestStrategy(vault.Asset)
        
        if bestStrategy.APY > vault.CurrentStrategy.APY * 1.05 {
            // 收益显著更高时才迁移（避免 Gas 浪费）
            e.migrateFunds(vault, bestStrategy)
        }
    }
}

func (e *StrategyEngine) findBestStrategy(asset string) *Strategy {
    // 查询链上各协议当前 APY
    // 考虑因子：基础利率 + 代币激励 + 无常损失风险
    // 返回风险调整后收益最高的策略
}
```

## 核心原理

### Yearn Vault 的 shares 机制

Yearn Vault 的核心创新是 **ERC-4626 标准化**：用 shares（份额）追踪用户权益，`pricePerShare` 只涨不跌。

```
shares = deposit_amount / pricePerShare
redeem_amount = shares × pricePerShare

pricePerShare = totalAssets / totalSupply
```

```mermaid
sequenceDiagram
    participant U1 as 用户 A
    participant Vault as Yearn Vault
    participant Strategy as 策略合约
    participant Yield as 收益来源

    U1->>Vault: deposit(1000 USDC)
    Note over Vault: pricePerShare = 1.0<br/>shares = 1000
    Vault->>Strategy: 转移资金到策略
    Strategy->>Yield: 投入产生收益
    Yield-->>Strategy: +10 USDC 收益
    Strategy->>Vault: report(10 USDC profit)
    Note over Vault: totalAssets = 1010<br/>pricePerShare = 1.01

    Note over Vault: --- 时间流逝，更多收益产生 ---

    Note over Vault: pricePerShare = 1.05
    U1->>Vault: withdraw(全部)
    Note over Vault: redeemAmount = 1000 × 1.05 = 1050 USDC
    Vault->>U1: 1050 USDC + 销毁 1000 shares
```

### 为什么 pricePerShare 只涨不跌？

这是 Yearn 的设计约束，而非数学必然：

1. **收益才更新**：策略只在产生正收益时 `report()`，亏损时延迟报告
2. **损失社会化**：如果策略亏损，第一批提款者承担损失（pricePerShare 下跌），后续存款者不受影响
3. **保险机制**：部分 Vault 有保险基金覆盖策略损失

本质上，这是将**收益即时分配**与**损失延迟分配**的不对称设计。

## 面试核心

**Q1: pricePerShare 为什么只涨不跌？**
> 理论上可能跌（策略亏损），但 Yearn V2 引入了 `loss` 报告机制——亏损会被记录并限制后续存入。V3 进一步引入 `loss` 隔离。良好的策略设计确保 pps 单调递增，即使发生亏损，也只是增速变慢而非回退。

**Q2: 策略为什么不能直接调用 Vault 的 deposit？**
> 避免资金循环。如果策略可以把资金存回 Vault，Vault 又拨给策略，会形成无限循环放大人为的 TVL。策略只能与外部协议交互。

**Q3: 聚合器如何防范策略攻击（rug pull）？**
> 多层防御：(1) TVL cap 限制单策略敞口；(2) 健康检查合约在策略部署时审计其行为；(3) 多签/时间锁控制策略切换；(4) 紧急关停（emergency shutdown）允许从策略强制撤回所有资金。

**Q4: Vault 的「免费」提款是怎么实现的？**
> 实际上并非免费。当用户提款时，Vault 持有的闲置资金不足，会调用 `strategy.withdraw()` 赎回。策略从底层协议撤出需要 Gas。但 Vault 有「缓冲池」机制，保留一部分资金（如 1-5%）在合约中用于日常提款，减少了频繁调用策略撤资的 Gas 消耗。

## 参考资料

- [Yearn Finance 文档](https://docs.yearn.finance/) — DeFi 收益聚合器先驱
- [Convex Finance 文档](https://docs.convexfinance.com/) — Curve 流动性增强和收益优化
- [Beefy Finance 文档](https://docs.beefy.finance/) — 多链收益优化器
- [EIP-4626: Tokenized Vault](https://eips.ethereum.org/EIPS/eip-4626) — 收益聚合金库标准化接口
- [Pendle 文档](https://docs.pendle.finance/) — 收益代币化和交易协议
- [Alchemix: 自偿还借贷](https://alchemix-finance.gitbook.io/) — 收益支持的自动还款系统
