# 金库管理（Safe 多签 / 流支付 / 资金多元化 / 预算）

## 背景与痛点

DAO 金库持有协议的核心资产——治理代币、稳定币、ETH/LP tokens、NFT——是协议的财务发动机。不当的金库管理（如把 100% 资金放在单一资产、无成本控制、缺乏收入来源）会导致协议在熊市资金耗尽而死亡。

核心痛点：**(1) 资产集中风险**——如果金库 80% 是本协议的治理代币，代币暴跌时金库价值崩盘，协议丧失运营能力；**(2) 支出不可持续**——每月固定支出（开发 + 运营 + 安全）但收入不稳定（仅靠交易手续费），烧钱速度 > 收入 → 死亡螺旋；**(3) 执行风险**——金库资金由 3/5 多签管理，但每笔付款都需要手动签名，运营效率极低；**(4) 透明度缺失**——社区不知道金库每个月花在哪、花了多少、还剩多少。

## 核心模块

### 1. Safe 多签金库

```typescript
import Safe, { SafeFactory } from '@safe-global/protocol-kit'
import { SafeTransactionDataPartial } from '@safe-global/safe-core-sdk-types'

// 金库配置
const safeConfig = {
  owners: [
    '0xLead1...',   // Tech Lead
    '0xLead2...',   // Product Lead
    '0xLead3...',   // Treasury Lead
    '0xLead4...',   // Community Lead
    '0xLead5...',   // DAO Delegate
  ],
  threshold: 3,  // 3/5 多签
}

// 创建转账提案
async function proposePayment(recipient: string, amount: string, token: string) {
  const safe = await Safe.create({ ethAdapter })
  
  const tx: SafeTransactionDataPartial = {
    to: token,
    value: '0',
    data: encodeTransferData(recipient, amount),
  }
  
  const safeTx = await safe.createTransaction({ transactions: [tx] })
  await safe.signTransaction(safeTx)
  
  // 广播给其他 signers
  return safeTx
}
```

### 2. 流支付（Streaming Payments）

```solidity
// Sablier / Superfluid 风格的流支付
contract StreamingPayroll {
    mapping(address => Stream) public streams;
    
    struct Stream {
        address token;
        uint256 ratePerSecond;  // token/sec
        uint256 balance;
        uint256 lastUpdate;
    }
    
    function createStream(
        address recipient, 
        address token, 
        uint256 ratePerSecond, 
        uint256 duration
    ) external onlyTreasury {
        // duration 秒内每秒解锁 ratePerSecond tokens
        uint256 total = ratePerSecond * duration;
        require(
            IERC20(token).balanceOf(address(this)) >= total,
            "insufficient balance"
        );
        
        streams[recipient] = Stream(token, ratePerSecond, total, block.timestamp);
    }
    
    function withdraw() external {
        Stream storage s = streams[msg.sender];
        uint256 elapsed = block.timestamp - s.lastUpdate;
        uint256 amount = elapsed * s.ratePerSecond;
        
        require(amount <= s.balance, "stream depleted");
        
        s.balance -= amount;
        s.lastUpdate = block.timestamp;
        
        IERC20(s.token).transfer(msg.sender, amount);
    }
}
```

```solidity
// 使用 Superfluid 实现更高级的流支付
// 部署后自动流式支付，无需主动 withdraw
import { ISuperToken, ISuperfluid } from '@superfluid-finance/ethereum-contracts'

async function setupDAOStreams(superToken: ISuperToken) {
    // Core Dev: 5000 USDCx/month
    await superToken.createFlow(
        devAddress,
        perMonthToPerSecond(5000),
        '0x' // no userData
    ).exec(signer)
    
    // Community Manager: 2000 USDCx/month
    await superToken.createFlow(
        cmAddress,
        perMonthToPerSecond(2000),
        '0x'
    ).exec(signer)
    
    // Audit Reserve
    await superToken.createFlow(
        auditReserveAddress,
        perMonthToPerSecond(3000),
        '0x'
    ).exec(signer)
}

function perMonthToPerSecond(monthlyUSD: number): string {
    // ~2629800 seconds per month
    return (monthlyUSD * 1e18 / 2629800).toFixed(0)
}
```

### 3. 资金多元化策略

```solidity
// 金库资金分配策略
contract TreasuryStrategy {
    // 假设金库总资产: $10M
    // 
    // 资金分配:
    // 40% ($4M) → 稳定币 (USDC/DAI) —— 运营支出
    // 30% ($3M) → ETH/stETH —— 长期持有，生息
    // 15% ($1.5M) → Blue chip DeFi (AAVE/UNI LP) —— 赚取收益
    // 10% ($1M) → 原生代币 —— 生态激励
    // 5% ($0.5M) → 高风险/高回报 —— 战略投资
    
    struct Allocation {
        address asset;
        uint256 targetPct;    // 目标占比 (basis points: 10000 = 100%)
        uint256 rebalanceThreshold; // 偏离阈值
    }
    
    mapping(uint256 => Allocation) public allocations;
    
    function rebalance() external onlyTreasury {
        for (uint i = 0; i < numAllocations; i++) {
            Allocation memory alloc = allocations[i];
            uint256 current = totalValue * alloc.targetPct / 10000;
            uint256 actual = getBalance(alloc.asset);
            
            int256 diff = int256(current) - int256(actual);
            if (abs(diff) > alloc.rebalanceThreshold) {
                _executeSwap(alloc.asset, diff);
            }
        }
    }
}
```

### 4. 金库多签操作 SOP

```
金库支付流程:

1. 提案阶段
   - 在治理论坛发帖：金额、用途、时间线
   - 社区反馈 3-7 天

2. 多签阶段
   - Treasury Lead 创建 Safe 交易
   - 验证：金额、接收地址、用途是否符合提案
   - 至少 1 天冷却期（反社会工程攻击）

3. 执行阶段
   - 3/5 签名通过 → 自动执行
   - 交易哈希记录到 DAO 透明账本

4. 事后阶段
   - 接收方提交 Deliverables
   - 公开月度 Treasury Report
```

## 核心原理

### DAO 金库的资产配置框架

DAO 金库管理的核心与 TradFi 组合管理相似，但多了一个维度：**代币治理风险**。

```mermaid
graph TD
    TREASURY["🏦 DAO 金库<br/>$50M"] --> STABLE["💵 稳定币<br/>40% ($20M)<br/>运营 + 支付"]
    TREASURY --> BLUE["🔷 蓝筹<br/>30% ($15M)<br/>ETH/BTC"]
    TREASURY --> GOV["🏛️ 治理代币<br/>20% ($10M)<br/>生态项目代币"]
    TREASURY --> YIELD["📈 收益生成<br/>10% ($5M)<br/>LP / 借贷 / 策略"]

    STABLE --> OPS["员工工资<br/>服务商支付<br/>安全审计"]
    STABLE --> RUNWAY["Runway 计算<br/>余额 / 月支出<br/>= 还能活多久"]

    style TREASURY fill:#60a5fa,color:#000
    style STABLE fill:#4ade80,color:#000
    style RUNWAY fill:#fbbf24,color:#000
```

### 多元化 vs 代币忠诚度

DAO 金库的独特矛盾：
- **金融逻辑**：多元化为稳定资产，降低波动风险
- **治理逻辑**：持有生态代币是对项目的"skin in the game"

很多 DAO 金库严重超配自己的治理代币（>80%），这在牛市中看起来很好，熊市中则面临偿付危机。解决方案：**DCA 卖出**（定期定额卖出治理代币换稳定币）。

### Streaming 支付的原理

Superfluid / Sablier 的流支付基于**每秒累积**的数学：

```
已归属金额 = 总金额 × (当前时间 - 开始时间) / (结束时间 - 开始时间)
```

不是"每 1 秒发一笔交易"，而是链下计算归属量，提款时一次性 mint。这与传统"按月支付"相比，提供了无限细粒度的现金流。

## 面试痛点与核心逻辑

**Q: DAO 金库的资产配置策略？**
- 治理代币价格与项目基本面高度相关
- 熊市时代币暴跌 → 金库价值归零 → 无法发工资 → 团队解散
- 目标：至少 50% 金库是稳定币/蓝筹资产

**Q: 流支付 vs 批量支付？**
- 流支付：持续的、实时的、可随时取消（降低信任成本）
- 批量支付：一次性的、手续低 gas、但需要等待月末
- 推荐：核心团队用流支付（月薪），一次性项目用批量支付

**Q: 如何建立金库透明性？**
- 月度 Treasury Report（持有资产、收支、burn rate）
- 使用 Zapper/Zerion 公开金库 dashboard
- 所有支出在治理论坛公示
- Runway 计算：金库余额 / 月均支出 = 还能活几个月

**核心逻辑**：金库管理 = 存活（diversification）+ 效率（streaming）+ 透明（reporting）——DAO 要活到下一个牛市。

## 参考资料

- [Safe (原 Gnosis Safe) 文档](https://docs.safe.global/) — 多签金库和资产管理
- [Juicebox 文档](https://docs.juicebox.money/) — 可编程资金管理协议
- [Llama (LlamaPay)](https://llamapay.io/) — 自动化薪资和资金流协议
- [Coinshift: DAO 财务管理](https://docs.coinshift.com/) — DAO 资金管理平台
- [Squads: Solana 多签](https://docs.squads.so/) — Solana 多签金库管理
- [OpenZeppelin TimelockController](https://docs.openzeppelin.com/contracts/5.x/api/governance#TimelockController) — 时间锁控制器实现
