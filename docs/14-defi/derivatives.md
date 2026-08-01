# 衍生品与永续合约

## 技术背景

传统金融衍生品市场规模超过 600 万亿美元（名义价值），涵盖期货、期权、掉期等。然而这些市场高度中心化，由少数交易所和清算所控制。

加密市场天然 24/7 交易、全球参与者、高波动性，对衍生品需求强烈。2016 年 BitMEX 发明了「永续合约」（Perpetual Swap），成为加密市场最重要的衍生品品类——其日均交易量远超现货。

链上衍生品协议（dYdX、GMX、Synthetix）将衍生品交易搬到智能合约层，带来无许可准入、非托管资金、透明清算等优势。

## 解决的痛点

| 痛点 | 传统方案 | 链上方案 |
|------|---------|---------|
| 对手方风险 | 依赖交易所信用 | 智能合约托管资金 |
| 准入限制 | KYC、地域限制 | 无许可 |
| 操纵风险 | 交易所可能作恶 | 链上透明，难以操纵 |
| 清算不透明 | 交易所暗箱操作 | 清算规则公开、自动执行 |

## 核心模块与 Demo 代码

### 1. 永续合约 — 资金费率机制

永续合约无到期日，通过「资金费率」（Funding Rate）维持现货-期货价差。

```solidity
// GMX 式永续合约（简化）
contract PerpetualFutures {
    mapping(address => Position) public positions;
    
    struct Position {
        bool isLong;
        uint256 size;         // 仓位大小（USD）
        uint256 collateral;   // 保证金
        uint256 entryPrice;   // 开仓均价
        uint256 leverage;
    }
    
    // 资金费率：每 8 小时结算一次
    function settleFunding() external {
        int256 fundingRate = getFundingRate();
        // fundingRate > 0: 多头付给空头（期货溢价）
        // fundingRate < 0: 空头付给多头（期货折价）
        
        for (address trader in activeTraders) {
            Position storage pos = positions[trader];
            int256 payment = int256(pos.size) * fundingRate / 1e18;
            
            if (pos.isLong) {
                pos.collateral -= uint256(payment); // 多头付
            } else {
                pos.collateral += uint256(payment); // 空头收
            }
        }
    }
    
    // 资金费率公式：(期货价格 - 现货价格) / 现货价格
    function getFundingRate() public view returns (int256) {
        int256 premium = int256(indexPrice) - int256(markPrice);
        return premium * 1e18 / int256(markPrice) / 8; // 8小时
    }
}
```

### 2. GMX — GLP 流动性池

GMX 不依赖订单簿，而是使用 GLP 池：做市商（GLP 持有者）充当所有交易的对手方。

```solidity
// GMX 核心：一池对手方
contract GLP {
    // GLP = 一篮子资产（BTC, ETH, USDC, USDT 等）
    // 交易者做多 → 从 GLP 池借出资产
    // 交易者做空 → GLP 池获利（如果价格下跌）
    
    mapping(address => uint256) public glpBalance; // 各用户的 GLP 份额
    
    function mintGLP(address token, uint256 amount) external {
        // 用户存入任何白名单资产，获得 GLP
        uint256 glpAmount = calculateGLPAmount(token, amount);
        glpBalance[msg.sender] += glpAmount;
    }
    
    function getPositionPnl(address trader) public view returns (int256) {
        Position memory pos = positions[trader];
        // PnL = (当前价格 - 开仓价格) * 仓位大小
        if (pos.isLong) {
            return int256(pos.size) * (int256(currentPrice) - int256(pos.entryPrice)) 
                   / int256(pos.entryPrice);
        } else {
            return int256(pos.size) * (int256(pos.entryPrice) - int256(currentPrice)) 
                   / int256(pos.entryPrice);
        }
    }
}
```

### 3. 链上期权

```solidity
// 欧式期权（到期才能行权）
contract EuropeanOption {
    struct Option {
        address writer;       // 卖方
        address holder;       // 买方
        uint256 strikePrice;
        uint256 expiry;
        uint256 amount;
        bool exercised;
    }
    
    uint256 public premium; // 期权金
    
    // 购买看涨期权
    function buyCallOption(uint256 strikePrice, uint256 expiry) external payable {
        // 买方付 premium，获得在未来以 strikePrice 买入的权利
        options.push(Option({
            writer: address(0), // 协议作为对手方
            holder: msg.sender,
            strikePrice: strikePrice,
            expiry: expiry,
            amount: msg.value,
            exercised: false
        }));
    }
    
    // 到期行权
    function exercise(uint256 optionId) external {
        Option storage opt = options[optionId];
        require(msg.sender == opt.holder);
        require(block.timestamp <= opt.expiry);
        require(!opt.exercised);
        
        uint256 currentPrice = getOraclePrice();
        require(currentPrice > opt.strikePrice, "out of the money");
        
        uint256 profit = (currentPrice - opt.strikePrice) * opt.amount / currentPrice;
        opt.exercised = true;
        payable(msg.sender).transfer(opt.amount + profit);
    }
}
```

### 4. Synthetix — 合成资产

```solidity
// Synthetix：通过超额抵押 SNX 铸造合成资产（sUSD, sBTC, sETH ...）
contract SynthetixSynth {
    // 所有合成资产的债务由 SNX 抵押者集体承担
    // 全局债务池：所有 sBTC, sETH, sUSD 的总价值
    
    function mintSynth(bytes32 currencyKey, uint256 amount) external {
        // 检查抵押率 >= 400%
        require(getCollateralRatio(msg.sender) >= 400, "ratio too low");
        
        // 铸造合成资产
        synth[currencyKey].mint(msg.sender, amount);
        // 增加用户债务份额
        debtShare[msg.sender] += amount;
    }
    
    // 在 Synthetix 上交易零滑点（不依赖 AMM）
    function exchange(bytes32 sourceKey, uint256 sourceAmount, bytes32 destKey) external {
        // 通过预言机价格直接转换
        uint256 destAmount = sourceAmount * oraclePrice(sourceKey) / oraclePrice(destKey);
        synth[sourceKey].burn(msg.sender, sourceAmount);
        synth[destKey].mint(msg.sender, destAmount);
    }
}
```

### 5. 杠杆与清算引擎

```solidity
// 杠杆和清算核心逻辑
contract LeverageEngine {
    function openPosition(
        bool isLong,
        uint256 margin,     // 保证金
        uint256 leverage   // 杠杆倍数
    ) external {
        uint256 size = margin * leverage;
        require(margin >= minMargin);
        require(leverage <= maxLeverage); // 如 50x
        
        positions[msg.sender] = Position({
            isLong: isLong,
            margin: margin,
            size: size,
            leverage: leverage,
            entryPrice: getOraclePrice(),
            liquidationPrice: calculateLiquidationPrice(size, margin, isLong)
        });
    }
    
    function calculateLiquidationPrice(
        uint256 size,
        uint256 margin,
        bool isLong
    ) internal pure returns (uint256) {
        // 当 PnL = -margin 时触发清算
        // 实际上触发更早：比如亏损达到保证金的 90%
        uint256 maxLoss = margin * 90 / 100;
        if (isLong) {
            // 清算价 = 入场价 * (1 - maxLoss/size)
            return entryPrice * (size - maxLoss) / size;
        } else {
            // 清算价 = 入场价 * (1 + maxLoss/size)
            return entryPrice * (size + maxLoss) / size;
        }
    }
}
```

## 核心原理

### 永续合约的融资费率机制

永续合约（Perpetual）与传统期货的核心区别：**没有到期日**。维持价格锚定的关键是**融资费率（Funding Rate）**：

```
Funding Rate = (标记价格 - 指数价格) / 指数价格
```

- 当 perpetual 价格 > 现货 → funding rate 为正 → 多头付空头 → 激励做空 → 价格回落
- 当 perpetual 价格 < 现货 → funding rate 为负 → 空头付多头 → 激励做多 → 价格回升

```mermaid
sequenceDiagram
    participant PM as 永续合约市场
    participant Oracle as 预言机 (指数价格)
    participant Long as 多头交易者
    participant Short as 空头交易者

    Note over PM: 永续价格 = $2100
    Oracle->>PM: 指数价格 = $2000
    Note over PM: Funding Rate = +5% (正)

    PM->>Long: 支付 funding 给空头
    Note over Long: 持有成本增加，部分平仓
    Long->>PM: 平仓卖出
    Note over PM: 价格回落 → $2020

    Note over PM: --- 每 8 小时结算一次 ---
```

### GMX 的 GLP 池模型

GMX 采用与 order book 和 vAMM 完全不同的模型：**流动性池对手方**。

- 交易者不与订单簿匹配，也不与虚拟 AMM 交易——而是直接与 GLP 池对赌
- GLP 持有者 = 池的 LP = 交易者的对手方
- 交易者赢 → GLP 持有者亏损；交易者亏 → GLP 持有者获利
- GLP 的定价依赖 Chainlink 预言机 + 内部价差

## 面试核心

**Q1: 永续合约如何跟踪现货价格？**
> 核心是资金费率机制。当期货价格高于现货（正溢价），多头付给空头——这会激励更多人做空、平多，差价缩小。反之亦然。另外，标记价格（Mark Price）使用预言机提供的现货指数，而非永续合约上的成交价，防止单一交易所价格被操纵。

**Q2: GMX 和 dYdX 的核心区别？**
> GMX 使用 GLP 流动性池（AMM 式衍生品）——交易对手方是所有 GLP 持有者，无订单簿，对手方承受盈亏。dYdX 使用链下订单簿 + 链上清算（类似 CEX），匹配买卖双方，协议仅做撮合和清算。前者更去中心化但 GLP 承担方向性风险，后者用户体验更好但依赖链下组件。

**Q3: 为什么链上衍生品需要预言机？**
> 衍生品依赖于准确的标的资产价格来结算盈亏和触发清算。如果没有预言机提供独立价格，恶意交易者可以通过操纵 AMM 现货池来人为制造"价格"，触发不公平清算或在合成资产交易中获利。

**Q4: Synthetix「零滑点」交易的代价是什么？**
> 代价是 SNX 抵押者承担全局债务风险。所有合成资产的交易本质上是债务的重新分配——有人持有的 sBTC 涨价了，意味着其他 sUSD 或 sETH 持有者的债务变多了。SNX 抵押者（stakers）最终吸收这些波动。这要求极高的抵押率（400%+）。

## 参考资料

- [Synthetix V3 文档](https://docs.synthetix.io/) — 合成资产和衍生品协议
- [GMX 文档](https://gmxio.gitbook.io/gmx/) — 去中心化永续合约交易所
- [dYdX V4 文档](https://dydx.exchange/blog/v4-deep-dive) — 高性能去中心化衍生品交易所
- [Hyperliquid 文档](https://hyperliquid.gitbook.io/hyperliquid-docs) — 高性能 L1 永续 DEX
- [Gains Network (gTrade)](https://gains-network.gitbook.io/docs/) — 合成杠杆交易平台
- [Perpetual Protocol](https://docs.perp.com/) — 虚拟 AMM 永续合约协议
