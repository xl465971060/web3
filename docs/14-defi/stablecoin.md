# 稳定币机制 (抵押型/算法型)

## 技术背景

加密货币的剧烈价格波动是其作为支付媒介和记账单位的主要障碍。2014 年 BitUSD（基于 BitShares）首次尝试链上稳定币，但真正引爆市场的是 2018 年后的一系列创新。

稳定币的需求来自两个方向：(1) 交易需求——加密市场需要一个不波动的计价单位和避险工具；(2) DeFi 需求——借贷和交易需要稳定的抵押品和计价资产。

USDT（2014）和 USDC（2018）代表了链下抵押模式，DAI（2017）开创了链上超额抵押的去中心化稳定币，而 UST/Luna（2020-2022）的崩盘则是算法稳定币血淋淋的教训。

## 解决的痛点

| 痛点 | 说明 |
|------|------|
| 价格波动 | 比特币/以太坊不适合作为日常支付单位 |
| 法币出入金 | 传统金融与 crypto 之间的桥接需求 |
| DeFi 计价 | 借贷、衍生品需要稳定的计价单位 |
| 抗审查 | 中心化稳定币可被冻结（USDC 冻结过 Tornado Cash 地址） |

## 核心模块与 Demo 代码

### 1. 法币抵押型 (USDC/USDT)

最简单的模式：每发行 1 个链上代币，在银行账户持有 1 美元。

```solidity
// USDC 简化实现
contract FiatBackedStablecoin is ERC20, AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    bytes32 public constant BLACKLISTER_ROLE = keccak256("BLACKLISTER_ROLE");
    
    mapping(address => bool) public blacklisted;
    
    // 只有授权铸币者才能发行（由 Circle 的链下系统控制）
    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        require(!blacklisted[to], "recipient is blacklisted");
        _mint(to, amount);
    }
    
    // 销毁（赎回流程）
    function burn(uint256 amount) external {
        _burn(msg.sender, amount);
    }
    
    // 黑名单：合规/监管需求
    function blacklist(address account) external onlyRole(BLACKLISTER_ROLE) {
        blacklisted[account] = true;
    }
    
    function _beforeTokenTransfer(address from, address to, uint256) internal view override {
        require(!blacklisted[from] && !blacklisted[to], "blacklisted");
    }
}
```

### 2. 超额抵押型 (DAI/MakerDAO)

用户存入 ETH 等波动资产作为抵押品，铸造 DAI（1 DAI = $1）。必须超额抵押（如 150%），价格下跌时启动清算。

```solidity
// MakerDAO Vault (CDP) 简化实现
contract MakerVault {
    struct CDP {
        uint256 collateral;     // 抵押的 ETH（wei）
        uint256 debt;           // 铸造的 DAI
    }
    
    mapping(address => CDP) public cdps;
    uint256 public liquidationRatio = 150; // 150%
    uint256 public stabilityFee = 5;       // 年化 5% 稳定费
    
    // 存入 ETH 铸造 DAI
    function openCDP(uint256 daiAmount) external payable {
        uint256 minCollateral = daiAmount * liquidationRatio / 100;
        require(msg.value >= minCollateral, "insufficient collateral");
        
        CDP storage cdp = cdps[msg.sender];
        cdp.collateral += msg.value;
        cdp.debt += daiAmount;
        
        dai.mint(msg.sender, daiAmount);
    }
    
    // 归还 DAI 取回 ETH
    function closeCDP(uint256 daiAmount) external {
        CDP storage cdp = cdps[msg.sender];
        require(cdp.debt >= daiAmount, "debt too low");
        
        uint256 collateralToReturn = daiAmount * liquidationRatio / 100;
        cdp.collateral -= collateralToReturn;
        cdp.debt -= daiAmount;
        
        dai.burnFrom(msg.sender, daiAmount);
        payable(msg.sender).transfer(collateralToReturn);
    }
    
    // 清算：当抵押率 < 150%
    function liquidate(address user) external {
        CDP storage cdp = cdps[user];
        uint256 collateralValue = getEthPrice() * cdp.collateral / 1e18;
        require(collateralValue * 100 < cdp.debt * liquidationRatio, "safe");
        
        // 清算者可获得 13% 的抵押品折扣
        uint256 collateralPenalty = cdp.collateral * 13 / 100;
        // ... 执行清算逻辑
    }
}
```

### 3. 算法稳定币 — 铸币税模式 (UST/Luna)

UST 通过套利机制维持锚定：1 UST 始终可兑换 $1 的 LUNA。

```solidity
// Terra 式铸币税稳定币（简化，仅作教学用途）
// ⚠️ 注意：这种模式已被证明有死亡螺旋风险
contract SeigniorageStablecoin {
    IERC20 public shareToken; // LUNA 等价物
    
    // 1 个 UST 永远能烧掉换取 $1 的 shareToken
    function swapUSTForShares(uint256 ustAmount) external {
        uint256 shareAmount = ustAmount * 1e18 / shareTokenPrice();
        stablecoin.burnFrom(msg.sender, ustAmount);
        shareToken.mint(msg.sender, shareAmount);
        // UST < $1 → 人们烧 UST 换 LUNA → UST 供应减少 → 价格回升
    }
    
    // $1 的 shareToken 永远能烧掉换取 1 UST
    function swapSharesForUST(uint256 shareAmount) external {
        uint256 ustAmount = shareAmount * shareTokenPrice() / 1e18;
        shareToken.burnFrom(msg.sender, shareAmount);
        stablecoin.mint(msg.sender, ustAmount);
        // UST > $1 → 人们烧 LUNA 换 UST → UST 供应增加 → 价格回落
    }
}
```

### 4. 部分抵押型 (Frax)

```solidity
// Frax 模式：CR (Collateral Ratio) 动态调整
contract FraxStablecoin {
    uint256 public collateralRatio = 85; // 85% 抵押 + 15% 算法
    
    // CR 动态调整规则：
    // FRAX > $1 → 降低 CR → 需要更少抵押品 → 更多算法部分
    // FRAX < $1 → 提高 CR → 需要更多抵押品 → 更保守
    
    function adjustCR() external {
        if (fraxPrice() > 1.01e18) {
            collateralRatio -= 25; // 每步降低 0.25%
        } else if (fraxPrice() < 0.99e18) {
            collateralRatio += 25;
        }
    }
}
```

### 5. Ethena — 合成美元 (Delta 中性)

```typescript
// Ethena USDe：持有现货 ETH + 做空等量 ETH 永续合约
// Delta 中性：ETH 涨跌不影响 USDe 价值
interface EthenaMechanism {
  // 1. 用户存入 stETH (生息 ETH)
  // 2. 协议在 CEX/DEX 上开设等量 ETH 空头头寸
  // 3. 持有 stETH 获得 ~4% 质押收益
  // 4. 做空获取资金费率收益 (~5-20% when positive)
  // 5. 总收益 = 质押收益 + 资金费率
  // 6. 风险：资金费率长期为负、交易所风险、智能合约风险
}
```

## 核心原理

### DAI 的稳定机制：超额抵押 + 清算

DAI 是 MakerDAO 的去中心化稳定币，其锚定机制依赖**三层防护**：

```mermaid
graph TD
    subgraph "第一层: 超额抵押"
        CDP["Vault (CDP)<br/>存入 $150 ETH → 铸造 100 DAI"]
    end
    
    subgraph "第二层: 自动清算"
        LIQ["价格下跌 → LTV > 上限<br/>→ 清算者偿还 DAI / 获得抵押品"]
    end
    
    subgraph "第三层: 目标利率"
        RATE["DAI 储蓄利率 (DSR)<br/>→ 调节 DAI 供需"]
        SF["稳定费 (Stability Fee)<br/>→ 调节 DAI 供给"]
    end

    CDP -->|"ETH 跌至 $120"| LIQ
    RATE -->|"增加 DAI 需求<br/>→ DAI 回到 $1"| PEG["DAI = $1"]
    SF -->|"减少 DAI 供给<br/>→ DAI 回到 $1"| PEG

    style CDP fill:#60a5fa,color:#000
    style LIQ fill:#f87171,color:#000
    style PEG fill:#4ade80,color:#000
```

### 各稳定币模式对比

| 模式 | 代表 | 机制 | 资本效率 | 去中心化 |
|------|------|------|----------|----------|
| 法币抵押 | USDC | 1:1 USD 储备 | 高 | ❌ |
| 超额抵押 | DAI | ETH/USDC 抵押 | 低（需锁仓） | ✅ |
| 算法型 | UST (已崩) | 套利 + 铸币税 | 极高 | ✅（但脆弱） |
| 合成型 | sUSD | SNX 超额抵押 | 极低（600%+） | ✅ |

法币抵押型用中心化换稳定性，超额抵押型用资本效率换去中心化，算法型用高风险换高效率——UST 的崩溃证明"纯算法型"在无外部资产支撑时不可持续。

## 面试核心

**Q1: 为什么 DAI 能维持 1 美元锚定？**
> 三重机制：(1) 超额抵押 + 清算保证 DAI 有足额资产支撑；(2) 稳定费（借款利率）调节供需：DAI > $1 时降低稳定费鼓励铸造更多 DAI；(3) DSR (DAI Savings Rate) 调节：DAI < $1 时提高存款利率吸收市场上多余的 DAI；(4) PSM (Peg Stability Module) 允许 1:1 兑换 USDC，提供硬锚定。

**Q2: UST 为什么崩盘？**
> 死亡螺旋：(1) 市场恐慌 → UST 大量抛售 → UST < $1；(2) 套利者买入 UST 铸造 LUNA 卖出 → LUNA 价格暴跌；(3) LUNA 越跌，支撑 UST 的能力越弱 → 信心进一步崩塌；(4) 纯算法无抵押 → 进入负螺旋。核心问题是 LUNA 的市值本质上不可信作为稳定币的全部支撑。

**Q3: 为什么需要超额抵押而不是 100% 抵押？**
> 超额抵押提供缓冲空间。若 LTV 为 100%，ETH 价格下跌 1% 就会产生坏账（抵押品不够覆盖借款）。150% LTV 意味着 ETH 可跌 ~33% 才触及清算线。

**Q4: 各稳定币模式的取舍？**
> 法币抵押（USDC）= 最稳定但中心化；超额抵押（DAI）= 去中心化但资本效率低（锁仓）；算法型（已死）= 资本效率最高但脆弱；部分抵押 = 折衷；Delta 中性（USDe）= 资本效率 + 收益，但依赖 CEX 对手方风险。

## 参考资料

- [MakerDAO 白皮书](https://makerdao.com/whitepaper/) — DAI 去中心化稳定币系统
- [Frax Finance 文档](https://docs.frax.finance/) — 部分算法稳定币协议
- [Liquity 文档](https://docs.liquity.org/) — 无息借贷和 LUSD 稳定币
- [Ethena 文档](https://docs.ethena.fi/) — 合成美元 USDe 协议
- [Curve 稳定币 (crvUSD)](https://docs.curve.fi/crvUSD/) — Curve 超额抵押稳定币
- [Circle USDC 文档](https://developers.circle.com/) — USDC 法定抵押稳定币开发者指南
