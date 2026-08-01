# 投票机制（代币投票 / 委托 / 二次方投票 / 信念投票）

## 背景与痛点

"一人一票"在 Web3 中被"一币一票"取代——这带来了资本效率但也引入了寡头统治的风险。如何设计投票机制既公平又能防止被巨鲸操控，是 DAO 治理的核心难题。

核心痛点：**(1) 巨鲸统治**——大户持有 51% 代币就可以通过任何提案，"民主"沦为"财阀政治"；**(2) 女巫攻击**——1 个实体创建 1000 个地址，每个地址持少量代币，在一人一票的系统中获得不对称影响力；**(3) 投票表达力不足**——简单的 For/Against 二元投票无法表达"我支持但需要修改条件"的细微偏好；**(4) 投票者理性问题**——多数散户投完票就不管了（no skin in the game），而巨鲸有动力深入分析。

## 核心模块

### 1. 代币加权投票（Token-Weighted Voting）

```solidity
// 最基础的治理模式: 1 token = 1 vote
contract SimpleVoting {
    IERC20Votes public token;
    
    struct Proposal {
        string description;
        uint256 forVotes;
        uint256 againstVotes;
        uint256 abstainVotes;
        uint256 startBlock;
        uint256 endBlock;
        mapping(address => bool) hasVoted;
    }
    
    function castVote(uint256 proposalId, uint8 support) external {
        Proposal storage p = proposals[proposalId];
        require(!p.hasVoted[msg.sender], "already voted");
        require(block.number >= p.startBlock && block.number <= p.endBlock, "not voting period");
        
        uint256 weight = token.getPastVotes(msg.sender, p.startBlock);
        require(weight > 0, "no voting power");
        
        p.hasVoted[msg.sender] = true;
        
        if (support == 0) p.againstVotes += weight;
        else if (support == 1) p.forVotes += weight;
        else p.abstainVotes += weight;
    }
}
```

### 2. 委托投票（Liquid Democracy）

```solidity
// 代币持有者委托给专家/代表
contract DelegableVoting {
    mapping(address => address) public delegation;  // delegator → delegate
    
    function delegate(address to) external {
        require(to != msg.sender, "cannot self-delegate");
        address oldDelegate = delegation[msg.sender];
        delegation[msg.sender] = to;
        
        // 更新委托链的投票权重
        _updateVotingPower(msg.sender);
        if (oldDelegate != address(0)) _updateVotingPower(oldDelegate);
        if (to != address(0)) _updateVotingPower(to);
        
        emit DelegationChanged(msg.sender, oldDelegate, to);
    }
    
    function getVotingPower(address account) public view returns (uint256) {
        // 递归计算：自己的余额 + 所有委托给你的余额
        return token.balanceOf(account) + _delegatedToYou(account);
    }
    
    // 委托链检测（防止循环委托）
    function _validateDelegation(address delegator, address delegate) internal {
        address current = delegate;
        while (current != address(0)) {
            require(current != delegator, "circular delegation detected");
            current = delegation[current];
        }
    }
}
```

### 3. 二次方投票（Quadratic Voting）

```solidity
// 二次方投票：成本 = vote_count² 而非 vote_count
// 防止巨鲸碾压：投 1 票 = 1 token, 投 10 票 = 100 tokens
contract QuadraticVoting {
    mapping(uint256 => mapping(address => uint256)) public votesCast;
    mapping(uint256 => mapping(address => uint256)) public creditsSpent;
    
    function castVote(uint256 proposalId, uint256 numVotes) external {
        uint256 creditCost = numVotes * numVotes;  // Quadratic!
        require(
            token.balanceOf(msg.sender) >= creditCost,
            "insufficient voting credits"
        );
        
        votesCast[proposalId][msg.sender] += numVotes;
        creditsSpent[proposalId][msg.sender] += creditCost;
    }
    
    function tallyVotes(uint256 proposalId) external view returns (uint256) {
        // 总票数 = Σ votesCast（每次投票的平方根和）
        uint256 total = 0;
        // 遍历所有投票者并计算 sqrt
        return total;
    }
}
```

**二次方投票效果**：
| 投票者 | 投入 Credits | 投票数 | 每票成本 |
|--------|-------------|--------|----------|
| 小户 A | 4 | 2 | 2 |
| 中户 B | 36 | 6 | 6 |
| 巨鲸 C | 100 | 10 | 10 |

巨鲸投入 25 倍资金，只获得 5 倍票数——放大了小户声音。

### 4. 信念投票（Conviction Voting）

```solidity
// 信念投票：票数随时间积累，提案通过需要"信念"超过阈值
contract ConvictionVoting {
    struct Proposal {
        uint256 requestedAmount;
        uint256 conviction;          // 累计信念
        uint256 startTime;
    }
    
    mapping(uint256 => mapping(address => uint256)) public staked;
    
    function stake(uint256 proposalId, uint256 amount) external {
        // 锁定代币到该提案
        token.transferFrom(msg.sender, address(this), amount);
        staked[proposalId][msg.sender] += amount;
    }
    
    function conviction(uint256 proposalId) public view returns (uint256) {
        // conviction = staked_amount * time_passed
        // α 衰减参数防止无限积累
        uint256 total = 0;
        for (/* 每个 staker */) {
            total += staked[proposalId][staker] * 
                     (1 - Math.exp(-alpha * timePassed));
        }
        return total;
    }
    
    function execute(uint256 proposalId) external {
        Proposal storage p = proposals[proposalId];
        // 信念超过阈值 → 可以执行
        require(conviction(proposalId) >= p.requestedAmount * threshold, "not enough conviction");
        // 释放资金
    }
}
```

### 5. 投票机制对比

| 机制 | 适合场景 | 优点 | 缺点 |
|------|---------|------|------|
| Token-Weighted | 通用 DAO | 简单、成熟 | 巨鲸主导 |
| Delegation | 大型 DAO | 专业化 | 委托集中 |
| Quadratic | 公共物品资金分配 | 保护少数 | 女巫攻击风险 |
| Conviction | 持续资金流 | 给好想法时间沉淀 | 大户仍占优 |

## 核心原理

### 投票机制的博弈论

所有投票机制都在解决同一个博弈论问题：**如何聚合个体偏好为集体决策，同时防止操纵**。

**四种投票机制的数学比较**：

| 机制 | 公式 | Sybil 抗性 | 少数派保护 | 资本效率 |
|------|------|-----------|-----------|---------|
| Token-Weighted | vote = balance | ✅ (余额证明) | ❌ | 高 |
| Quadratic | vote = √(balance) | 弱 | ✅ | 中 |
| Time-Weighted | vote = balance × time | ✅ | 部分 | 高 |
| Conviction | vote = balance × (1-e^(-time)) | ✅ | ✅ | 高 |

```mermaid
graph TD
    subgraph "Quadratic Voting: 投票权重 = √(tokens)"
        A["🐳 鲸鱼: 100 票<br/>实际权重: √100 = 10"] --> RESULT["结果"]
        B["🐟 散户 × 100<br/>各 1 票: 100 × √1 = 100"] --> RESULT
    end

    subgraph "Token-Weighted Voting: 投票权重 = tokens"
        C["🐳 鲸鱼: 100 票<br/>实际权重: 100"] --> RESULT2["结果: 鲸鱼主导"]
        D["🐟 散户 × 100<br/>各 1 票: 100"] --> RESULT2
    end

    style A fill:#f87171,color:#000
    style B fill:#4ade80,color:#000
    style C fill:#f87171,color:#000
    style D fill:#fbbf24,color:#000
```

### 委托民主（Liquid Democracy）

核心思想：**你可以自己投票，也可以把投票权委托给你信任的专家**。

这是代议制民主（固定代表）和直接民主（人人投票）之间的连续谱——委托可以随时撤销，也可以层层传递（A 委托给 B，B 委托给 C）。

## 面试痛点与核心逻辑

**Q: Token-Weighted vs Quadratic Voting 的核心差异？**
- 需要身份验证（Worldcoin、BrightID、Gitcoin Passport）
- 在二次方投票中，1000 个假账户各投 1 票的成本 = 1000（线性），而 1 个真人投 32 票的成本 = 1024
- 女巫分割成本没有优势，但如果没有身份验证则仍有问题

**Q: Conviction Voting 的 α 参数如何设定？**
- α 决定信念积累的速度
- α 太小：提案通过太慢（资金永远出不去）
- α 太大：退化为即时投票（信念积累没意义）
- 典型值：α = ln(2) / half_life_seconds

**Q: 什么时候用链下投票（Snapshot）vs 链上投票（Governor）？**
- 链下（Snapshot）：免费、快、适合温度检查、信号投票
- 链上（Governor）：安全、不可篡改、适合资金分配、合约升级
- 混合：Snapshot 做温度检查 → 通过后在 Governor 上正式投票

**核心逻辑**：没有"完美"的投票机制——你的选择取决于社区的价值观：效率（Token-Weighted）vs 公平（Quadratic）vs 专业（Delegation）vs 耐心（Conviction）。

## 参考资料

- [Snapshot 文档](https://docs.snapshot.org/) — 链下投票和治理平台
- [Tally 文档](https://docs.tally.xyz/) — 链上治理和投票工具
- [EIP-4824: DAO 元数据](https://eips.ethereum.org/EIPS/eip-4824) — DAO 公共接口标准
- [Snapshot Strategies](https://docs.snapshot.org/user-guides/strategies/what-is-a-strategy) — 投票权重计算策略
- [Quadratic Voting (二次方投票)](https://vitalik.eth.limo/general/2019/12/07/quadratic.html) — Vitalik 的二次方投票机制分析
- [Vocdoni: 去中心化投票](https://docs.vocdoni.io/) — 去中心化投票基础设施
