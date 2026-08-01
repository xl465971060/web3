# Tokenomics（通胀 / 通缩 / 质押 / 燃烧 / veToken / Curve 战争）

## 背景与痛点

Tokenomics（代币经济学）是 Web3 协议价值捕获的核心——一个好的代币设计可以让协议飞轮旋转（增长 -> 代币价值上升 -> 更多用户 -> 更多增长），而不好的设计会导致"挖提卖"的死亡螺旋。

核心痛点：**(1) 通胀率设计**——太高的通胀导致代币不断贬值（矿工/质押者无限抛售），太低的通胀无法激励早期参与者；**(2) 实用性和投机性的平衡**——如果代币只有治理权没有收益权（协议费用分成），持有者只有在想改变协议时才需要它——平时就卖掉；**(3) veToken 模型的理解和实现复杂度**——Curve 的 ve 模型是最被模仿但也最被误解的机制，锁仓换治理权和收益加成看似简单但参数设计很微妙；**(4) 价值捕获的不确定性**——协议赚了 100M 美元手续费，这些钱如何流向代币持有者？如果没有明确机制，代币只是 meme。

## 核心模块

### 1. 通胀与通缩机制

```solidity
// 通胀代币：随时间增发
contract InflationaryToken is ERC20 {
    uint256 public constant INFLATION_RATE = 2;  // 2% per year
    uint256 public constant RATE_DECAY = 0.1;    // rate decreases 0.1% per year
    uint256 public lastMint;
    
    function mintInflation() external {
        require(block.timestamp >= lastMint + 365 days, "too early");
        
        uint256 supply = totalSupply();
        uint256 year = (block.timestamp - startTime) / 365 days;
        uint256 currentRate = INFLATION_RATE - (year * RATE_DECAY); // 逐渐递减
        
        uint256 mintAmount = supply * currentRate / 100;
        
        // 分配：
        // 40% -> Stakers
        // 30% -> Treasury
        // 20% -> Dev fund
        // 10% -> Liquidity
        _mint(stakingContract, mintAmount * 40 / 100);
        _mint(treasury, mintAmount * 30 / 100);
        _mint(devFund, mintAmount * 20 / 100);
        _mint(lpRewards, mintAmount * 10 / 100);
        
        lastMint = block.timestamp;
    }
}
```

```solidity
// 通缩代币：销毁机制
contract DeflationaryToken is ERC20 {
    uint256 public burnRate = 50; // 0.5% per transaction
    
    function _transfer(address from, address to, uint256 amount) internal override {
        uint256 burnAmount = amount * burnRate / 10000;
        uint256 sendAmount = amount - burnAmount;
        
        _burn(from, burnAmount);           // 销毁部分
        super._transfer(from, to, sendAmount);
        
        // 每次交易都在减少总供应量
        // 如果需求不变 -> price = market_cap / supply -> 价格上涨
    }
}
```

### 2. veToken 模型（Curve 战争）

```solidity
// veToken（Vote-Escrowed Token）: 锁仓获得治理权
contract VeToken is ERC20 {
    struct Lock {
        uint256 amount;
        uint256 end;  // 解锁时间
    }
    
    mapping(address => Lock) public locks;
    uint256 public constant MAX_LOCK_TIME = 4 * 365 days; // 4 years
    
    function createLock(uint256 amount, uint256 unlockTime) external {
        require(unlockTime <= block.timestamp + MAX_LOCK_TIME, "max 4 years");
        require(unlockTime > block.timestamp, "must lock");
        require(locks[msg.sender].amount == 0, "withdraw first");
        
        // Transfer tokens to contract
        token.transferFrom(msg.sender, address(this), amount);
        
        locks[msg.sender] = Lock(amount, unlockTime);
        
        // veToken balance = amount * (time_left / max_time)
        uint256 veBalance = amount * (unlockTime - block.timestamp) / MAX_LOCK_TIME;
        _mint(msg.sender, veBalance);
    }
    
    function increaseAmount(uint256 additionalAmount) external {
        // 增加锁仓量，延长锁仓时间
    }
    
    function increaseUnlockTime(uint256 newUnlockTime) external {
        // 延长锁仓时间，ve 权重增大
    }
    
    function withdraw() external {
        require(block.timestamp >= locks[msg.sender].end, "still locked");
        uint256 amount = locks[msg.sender].amount;
        delete locks[msg.sender];
        _burn(msg.sender, balanceOf(msg.sender));
        token.transfer(msg.sender, amount);
    }
    
    // veToken 持有者的权益：
    // 1. 治理投票权（Gauge weight 决定哪个池获得更多 CRV 排放）
    // 2. 协议费用分成（swap fees 的 50%）
    // 3. 流动性提供者的 boost（最多 2.5x）
}
```

### 3. 质押与收益分配

```solidity
contract StakingRewards {
    IERC20 public stakingToken;   // LP token
    IERC20 public rewardsToken;   // 治理代币
    
    uint256 public rewardRate;          // 每秒释放量
    uint256 public periodFinish;
    uint256 public lastUpdateTime;
    uint256 public rewardPerTokenStored;
    
    mapping(address => uint256) public userRewardPerTokenPaid;
    mapping(address => uint256) public rewards;
    uint256 public totalSupply;  // 总质押量
    
    function stake(uint256 amount) external updateReward(msg.sender) {
        totalSupply += amount;
        balanceOf[msg.sender] += amount;
        stakingToken.transferFrom(msg.sender, address(this), amount);
    }
    
    function getReward() external updateReward(msg.sender) {
        uint256 reward = rewards[msg.sender];
        if (reward > 0) {
            rewards[msg.sender] = 0;
            rewardsToken.transfer(msg.sender, reward);
        }
    }
    
    modifier updateReward(address account) {
        rewardPerTokenStored = rewardPerToken();
        lastUpdateTime = lastTimeRewardApplicable();
        if (account != address(0)) {
            rewards[account] = earned(account);
            userRewardPerTokenPaid[account] = rewardPerTokenStored;
        }
        _;
    }
}
```

### 4. 代币经济模型对比

| 模型 | 代表 | 通胀 | 价值捕获 | 适用场景 |
|------|------|------|---------|---------|
| 纯治理 | UNI (v1) | 固定供应 | 无 | 简单治理 |
| veToken | CRV | 锁仓换权 | 费用分成 + 治理 | DeFi 协议 |
| 回购销毁 | BNB | 通缩 | 协议收入回购 | 交易所代币 |
| 质押分红 | GMX | 30% 通胀 | 30% 协议收入 + esGMX | 衍生品 |
| 双代币 | ve(3,3) | 高通胀 | 锁定 = 收益 | Solidly forks |

## 核心原理

### Tokenomics 的供需框架

Tokenomics（代币经济学）的核心是回答三个问题：

1. **供给端**：代币如何产生？总量多少？释放曲线怎样？
2. **需求端**：为什么人们需要这个代币？它有什么用途？
3. **价值捕获**：代币持有者如何从协议增长中获益？

```mermaid
graph TD
    subgraph "供给端"
        MINT["🪙 初始分配<br/>(团队/投资人/社区/金库)"]
        VEST["⏳ 释放曲线<br/>(线性/悬崖/里程碑)"]
        INFLATION["📈 通胀率<br/>(增发/回购销毁)"]
    end

    subgraph "需求端"
        UTILITY["🔧 实用价值<br/>(Gas/治理/质押/访问)"]
        SPECULATION["📊 投机需求<br/>(预期升值)"]
        NETWORK["🌐 网络效应<br/>(用户越多越有价值)"]
    end

    subgraph "价值捕获"
        FEES["💸 协议费用<br/>(交易费/借贷利差)"]
        BURN["🔥 回购销毁<br/>(减少供给)"]
        STAKE["💰 质押收益<br/>(分享协议收入)"]
    end

    MINT --> VEST
    VEST --> INFLATION
    UTILITY --> SPECULATION
    SPECULATION --> NETWORK
    
    FEES --> BURN
    FEES --> STAKE

    style MINT fill:#60a5fa,color:#000
    style UTILITY fill:#fbbf24,color:#000
    style FEES fill:#4ade80,color:#000
```

### 代币价值模型

代币的长期价值 = 协议产生的现金流 / 代币流通量。核心公式：

```
Token Value = (Protocol Revenue × Value Capture Ratio) / Circulating Supply
```

举例：
- Uniswap：$500M 年交易费，0% 流向 UNI 持有者 → UNI 价值低
- GMX：$100M 年交易费，30% 流向 GLP + GMX 质押者 → 代币有实际价值

**代币必须有价值捕获机制**，否则只是治理投票权——投票权本身不足以支撑市值。

## 面试痛点与核心逻辑

**Q: Tokenomics 的核心要素是什么？**
- veCRV 持有者投票决定 CRV 排放到哪个池子
- 协议想吸引流动性 -> 需要 CRV 排放 -> 需要 veCRV 投票权 -> 购买/贿赂 veCRV 持有者
- 这创造了 veCRV 的持续买压（不是卖出而是锁仓获取更大权力）

**Q: 为什么单纯的治理代币（无收益权）很难维持价值？**
- 治理参与率通常 < 10%（选民冷漠）
- 代币持有者没有"被动收入"的持有理由
- 只有治理权 = 只有想改变协议时才需要 = 平时卖出
- 解决：加费用分成（sUSDe 的 staking）、加投票激励（ve 模型）

**Q: 通胀率怎么设计？**
- 头 1-2 年：高通胀（10-20%）吸引早期流动性
- 3-5 年：中等通胀（5-10%）维持增长
- 5 年后：低通胀（1-2%）或通缩（回购销毁）
- 关键：通胀必须流向贡献者（LP/质押者）而非投机者

**核心逻辑**：Tokenomics = 谁获得代币 + 代币有什么用 + 为什么持有——三个问题的答案决定了代币是"生产性资产"还是"投机彩票"。

## 参考资料

- [Token Engineering Commons](https://tecommons.org/) — 代币工程社区和工具
- [veToken 模型分析](https://curve.readthedocs.io/dao-vecrv.html) — Curve veCRV 代币经济学设计
- [Tokemak 文档](https://docs.tokemak.xyz/) — 流动性引导和代币经济协议
- [a16z Token Launch Guide](https://a16zcrypto.com/posts/article/token-launch-playbook/) — a16z 代币发行框架
- [Messari Token Economics](https://messari.io/) — 代币数据分析和研究
- [Token Terminal](https://tokenterminal.com/) — 代币经济数据看板平台
