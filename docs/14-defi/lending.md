# 借贷协议 (Aave/Compound/Morpho)

## 技术背景

传统金融借贷依赖银行等中介机构：储户存款获得低息，银行评估借款人信用、要求抵押或担保后放贷，从中赚取利差。这个过程高度中心化，存在以下结构性问题：

- **准入壁垒**：无银行账户或信用记录的人群无法借贷
- **信息不透明**：银行如何管理资金、风险敞口多大，储户无从知晓
- **效率低下**：跨境借贷中间环节多、结算慢
- **收益率鸿沟**：储户获得的利息远低于银行放贷收益

区块链的出现提供了天然解决方案：智能合约可以托管资产、自动执行清算规则、透明记录每笔借贷。2018 年 Compound 上线，2019 年 Aave 前身 ETHLend 改版，标志链上借贷进入成熟阶段。

## 解决的痛点

| 痛点 | 传统借贷 | 链上借贷协议 |
|------|---------|-------------|
| 准入 | 需要 KYC/信用评分 | 无许可，有抵押物即可 |
| 利率 | 银行单方面决定 | 算法根据供需动态调整 |
| 清算 | 漫长法律流程 | 即时自动清算 |
| 透明度 | 黑箱操作 | 所有资金流向链上可查 |
| 全球可及 | 受地域限制 | 任何联网的人都能使用 |

## 核心模块与 Demo 代码

### 1. cToken / aToken — 生息代币模型

用户存入资产后获得凭证代币，随着借贷利息累积，凭证代币持续增值。

```solidity
// Compound cToken 简化版
contract CToken is ERC20 {
    ERC20 public underlying;
    uint256 public exchangeRate; // 1 cToken = ? underlying
    uint256 public totalBorrows;
    uint256 public borrowRate;   // 年化借款利率 (APY)
    
    // 存入资产 → 获得 cToken
    function mint(uint256 underlyingAmount) external returns (uint256) {
        underlying.transferFrom(msg.sender, address(this), underlyingAmount);
        uint256 cTokenAmount = underlyingAmount * 1e18 / exchangeRate;
        _mint(msg.sender, cTokenAmount);
        return cTokenAmount;
    }
    
    // 赎回资产
    function redeem(uint256 cTokenAmount) external returns (uint256) {
        uint256 underlyingAmount = cTokenAmount * exchangeRate / 1e18;
        _burn(msg.sender, cTokenAmount);
        underlying.transfer(msg.sender, underlyingAmount);
        return underlyingAmount;
    }
    
    // exchangeRate 随时间增长，反映累积利息
    function accrueInterest() public {
        uint256 timeElapsed = block.timestamp - accrualBlockTimestamp;
        if (timeElapsed > 0) {
            uint256 interestFactor = borrowRate * timeElapsed / 365 days;
            uint256 interestAccrued = totalBorrows * interestFactor / 1e18;
            totalBorrows += interestAccrued;
            // 一部分利息给储户（提高 exchangeRate），一部分进储备金
        }
    }
}
```

### 2. 超额抵押与健康因子

```solidity
// 借贷头寸管理
contract LendingPool {
    struct UserPosition {
        uint256 collateral;  // 抵押品价值（USD）
        uint256 debt;        // 借款金额（USD）
    }
    
    mapping(address => UserPosition) public positions;
    
    // 最大 LTV (Loan To Value)：如 75% 表示存 100 只能借 75
    uint256 public constant MAX_LTV = 75;
    // 清算阈值：超过此比例开始清算，如 80%
    uint256 public constant LIQUIDATION_THRESHOLD = 80;
    
    function healthFactor(address user) public view returns (uint256) {
        UserPosition memory pos = positions[user];
        if (pos.debt == 0) return type(uint256).max;
        // HF = (抵押品 * 清算阈值) / 借款
        return pos.collateral * LIQUIDATION_THRESHOLD / pos.debt;
    }
    
    function canBorrow(address user, uint256 amount) public view returns (bool) {
        uint256 newDebt = positions[user].debt + amount;
        return positions[user].collateral * MAX_LTV >= newDebt * 100;
    }
}
```

### 3. 自动清算

```solidity
// 清算逻辑
contract Liquidator {
    // 清算奖励：清算者可获得抵押品的 5%-10% 折扣
    uint256 public constant LIQUIDATION_BONUS = 5; // 5%
    
    function liquidate(
        address borrower,
        uint256 debtToCover
    ) external {
        require(healthFactor(borrower) < 1e18, "not undercollateralized");
        
        // 清算者偿还借款人部分债务
        debtToken.transferFrom(msg.sender, address(this), debtToCover);
        
        // 计算清算者可获得的抵押品价值
        uint256 collateralValue = debtToCover * (100 + LIQUIDATION_BONUS) / 100;
        uint256 collateralAmount = collateralValue * 1e18 / collateralPrice();
        
        // 转交抵押品
        collateralToken.transfer(msg.sender, collateralAmount);
        
        // 更新借款人头寸
        positions[borrower].debt -= debtToCover;
        positions[borrower].collateral -= collateralValue;
    }
}
```

### 4. Morpho — 点对点匹配借贷

```solidity
// Morpho 核心概念：直接在存款方和借款方之间匹配
// 当 Aave 池利率为 3%，Morpho 可在双方都认可 2.5% 时直接匹配
contract MorphoPeer2Peer {
    // 存款方的供应份额在 Morpho 和底层协议之间分配
    // 借款方同理
    
    // 未匹配的部分存回 Aave/Compound
    // 匹配的部分享受更优利率
}
```

### 5. 闪电贷 (Flash Loan)

```solidity
// Aave 闪电贷接口
interface IFlashLoanReceiver {
    function executeOperation(
        address[] calldata assets,
        uint256[] calldata amounts,
        uint256[] calldata premiums,
        address initiator,
        bytes calldata params
    ) external returns (bool);
}

// 使用闪电贷进行套利
contract FlashLoanArbitrage is IFlashLoanReceiver {
    function executeArbitrage(
        address pool,
        address tokenA,
        address tokenB,
        uint256 amount
    ) external {
        address[] memory assets = new address[](1);
        assets[0] = tokenA;
        uint256[] memory amounts = new uint256[](1);
        amounts[0] = amount;
        
        // 借款
        pool.flashLoan(address(this), assets, amounts, abi.encode(tokenB));
    }
    
    function executeOperation(
        address[] calldata assets,
        uint256[] calldata amounts,
        uint256[] calldata premiums,
        address,
        bytes calldata params
    ) external returns (bool) {
        // 1. 在 DEX A 卖出 tokenA 换 tokenB
        // 2. 在 DEX B 卖出 tokenB 换 tokenA
        // 3. 归还本金 + 手续费 (0.09%)
        
        uint256 amountToRepay = amounts[0] + premiums[0];
        // 确保利润 > 0
        return true;
    }
}
```

## 核心原理

### 超额抵押的数学本质

DeFi 借贷的核心是**偿付能力（Solvency）**：任何时刻，协议持有的抵押品价值 ≥ 所有借款价值。

设用户存入抵押品价值 C，借出金额 D，抵押率（LTV）上限为 L：

```
D ≤ C × L
```

例如 LTV = 75%，则存入 $1000 ETH 最多借出 $750 USDC。剩余的 $250 是**安全缓冲**。

```mermaid
stateDiagram-v2
    [*] --> Active: 存入抵押品 + 借款
    Active --> Active: 价格稳定（健康率 > 1）
    Active --> Warning: 价格下跌（健康率 < 1.2）
    Warning --> Liquidation: 健康率 < 1.0（触发清算）
    Warning --> Active: 补充抵押品 / 偿还部分借款
    Liquidation --> Active: 清算完成（偿还借款）
    Liquidation --> BadDebt: 清算失败（坏账）

    note right of Active: 健康率 = 抵押品价值 × LTV / 借款价值
    note right of BadDebt: 协议承担损失
```

### 利率模型的数学

Compound 和 Aave 都使用**利用率驱动的利率模型**：

```
U = 总借款 / 总存款

借款利率 = 基础利率 + U × 乘数利率
存款利率 = 借款利率 × U × (1 - 储备因子)
```

Aave V2 引入**双斜率模型**：当 U > 最优利用率（如 80%），利率斜率陡增，激励借款人还款或存款人存入更多。

```
if U ≤ U_optimal:
    rate = base + U/U_optimal × slope1
else:
    rate = base + slope1 + (U-U_optimal)/(1-U_optimal) × slope2
```

## 面试核心

**Q1: 为什么 DeFi 借贷必须超额抵押？**
> 链上无法强制执行链下信用（无身份、无法律追索）。超额抵押是去信任环境下的风险约束手段——抵押品价值超过借款额，借款人违约动机被经济惩罚覆盖。

**Q2: 清算阈值必须小于 100% 吗？**
> 是的。若清算阈值 = 95%，当抵押品价值跌到借款的 95% 时就启动清算。清算者获得 5% 折扣作为激励。如果清算阈值设为 100%，一旦价格波动导致抵押价值小于借款，清算者将无利可图、没人愿意清算，协议产生坏账。

**Q3: 闪电贷为什么可以无抵押借款？**
> 因为借款和还款在同一笔交易（同一区块）内完成。如果借出 100 ETH 后不能在同一交易结束前归还 100.09 ETH，整个交易（包括借款操作）回滚。对协议而言，资金从未真正离开。

**Q4: Compound 和 Aave 的核心区别？**
> Compound 利率模型线性（利用率越高利率越高），Aave 采用双斜率（超过最优利用率后利率陡升）。Aave 支持更多资产、闪电贷、利率切换（固定/浮动），以及跨链（Aave V3 Portal）。Morpho 在 Compound/Aave 上构建 P2P 匹配层，提高资金效率。

## 参考资料

- [Aave V3 文档](https://docs.aave.com/developers/) — DeFi 领先借贷协议开发者文档
- [Compound V3 文档](https://docs.compound.finance/) — Compound III 借贷协议
- [Euler Finance 文档](https://docs.euler.finance/) — 模块化借贷协议
- [Morpho 蓝皮书](https://docs.morpho.org/) — 点对点借贷优化层
- [EIP-2612: Permit 签名授权](https://eips.ethereum.org/EIPS/eip-2612) — Gasless token approvals
- [MakerDAO Multi-Collateral DAI](https://docs.makerdao.com/) — 超额抵押稳定币借贷系统
