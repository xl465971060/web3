# GTM 增长策略（空投 / 积分 / 社交传播 / 代币激励）

## 背景与痛点

Web3 的增长策略（Go-to-Market, GTM）与传统 Web2 有本质区别：Web3 可以用代币作为增长的燃料——通过空投、积分系统、推荐奖励直接激励早期用户。但这也是双刃剑：错误的激励设计会把产品变成"撸毛党"的提款机。

核心痛点：**(1) 空投的 Sybil 攻击**——一个实体创建 10,000 个地址刷交互量，真正的用户占比不到 5%；**(2) 积分系统的通胀陷阱**——积分总量无限膨胀，用户预期破灭后抛售代币；**(3) 增长与留存的不匹配**——空投吸引了 100 万用户，第二天只剩下 5000 DAU；**(4) 监管风险**——空投在某些司法管辖区可能被视为证券分发（Howey 测试——资金投入 + 期望获利 + 来自他人努力）。

## 核心模块

### 1. 空投设计（Airdrop）

```solidity
// Merkle 空投：基于链上行为的可验证空投
contract MerkleAirdrop {
    bytes32 public merkleRoot;
    IERC20 public token;
    mapping(address => bool) public claimed;
    
    constructor(bytes32 _merkleRoot, address _token) {
        merkleRoot = _merkleRoot;
        token = IERC20(_token);
    }
    
    function claim(
        uint256 amount,
        bytes32[] calldata merkleProof
    ) external {
        require(!claimed[msg.sender], "already claimed");
        
        // 验证用户是否在 Merkle tree 中
        bytes32 leaf = keccak256(abi.encodePacked(msg.sender, amount));
        require(
            MerkleProof.verify(merkleProof, merkleRoot, leaf),
            "invalid proof"
        );
        
        claimed[msg.sender] = true;
        token.transfer(msg.sender, amount);
    }
}
```

```python
# 空投标准设计流程
# 1. 快照时间点（防止"看到规则后刷量"）
SNAPSHOT_BLOCK = 19000000

# 2. 资格条件
eligibility = {
    'early_user': {  # 早期用户：空投前 6 个月就交互过
        'condition': lambda tx: tx.block_number < SNAPSHOT_BLOCK - 6 * 30 * 24 * 7200,
        'multiplier': 3.0,
    },
    'active_user': {  # 活跃用户：快照前 3 个月有 ≥ 10 次交互
        'condition': lambda tx: tx_count >= 10,
        'multiplier': 1.0,
    },
    'power_user': {   # 高净值用户：交易量 > $10K
        'condition': lambda tx: tx.total_volume > 10_000,
        'multiplier': 2.0,
    },
    'builder': {      # 建设者：部署过合约
        'condition': lambda addr: is_contract_deployer(addr),
        'multiplier': 5.0,
    },
}

# 3. 线性 + 幂函数结合（防止巨鲸碾压）
base_amount = 1000  # 基础数量
final_amount = base_amount * eligibility_multiplier * sqrt(tx_count)

# 4. 女巫检测
# - 资金来源分析：所有地址来自同一个 CEX 提现 = 女巫
# - 交互模式分析：同时间段、同合约、同金额 = 机器人
# - 链上聚类（如使用 Nansen/Gitcoin 的 Sybil 检测）
```

### 2. 积分系统（Points System）

```solidity
// 链上积分系统
contract PointsSystem {
    mapping(address => uint256) public points;
    mapping(address => uint256) public boostMultiplier; // NFT 加成
    
    event PointsEarned(address indexed user, uint256 amount, string action);
    
    function earnPoints(
        address user,
        uint256 amount,
        string calldata action
    ) external onlyAuthorized {
        uint256 multiplier = boostMultiplier[user] > 0 
            ? boostMultiplier[user] : 100;  // 1x default
        
        uint256 earned = amount * multiplier / 100;
        points[user] += earned;
        
        emit PointsEarned(user, earned, action);
    }
    
    // 积分兑换（积分 -> 代币）
    function redeemPoints(uint256 pointAmount) external {
        require(points[msg.sender] >= pointAmount, "insufficient");
        
        uint256 tokenAmount = pointAmount * REDEMPTION_RATE;
        points[msg.sender] -= pointAmount;
        
        token.mint(msg.sender, tokenAmount);
    }
}

// 积分经济设计原则：
// 1. 积分的总上限（防止无限通胀）
// 2. 积分获取难度递增（越后面越难）
// 3. 积分会过期（防止无限囤积）
// 4. 明确兑换比例（不玩模糊游戏）
```

### 3. 推荐奖励

```solidity
contract ReferralSystem {
    mapping(address => address) public referrer;     // 被推荐者 -> 推荐者
    mapping(address => uint256) public referralCount; // 推荐人数
    mapping(address => uint256) public referralEarnings;
    
    function registerWithReferral(address _referrer) external {
        require(referrer[msg.sender] == address(0), "already registered");
        require(_referrer != msg.sender, "cannot self-refer");
        
        referrer[msg.sender] = _referrer;
        referralCount[_referrer] += 1;
    }
    
    // 被推荐者每次交易，推荐者获得手续费分成
    function distributeFee(address user, uint256 fee) internal {
        address ref = referrer[user];
        if (ref != address(0)) {
            uint256 refReward = fee * 20 / 100;  // 20% 手续费返佣
            referralEarnings[ref] += refReward;
            
            // 多级推荐（最多 2 级，防止庞氏）
            address ref2 = referrer[ref];
            if (ref2 != address(0)) {
                referralEarnings[ref2] += fee * 5 / 100; // 5% 二级
            }
        }
    }
}
```

### 4. 增长策略对比

| 策略 | 成本 | 留存率 | 风险 |
|------|------|--------|------|
| 空投 | 高（代币稀释） | 低（5-15%） | 女巫、监管 |
| 积分 | 中 | 中（20-40%） | 通胀预期 |
| 推荐奖励 | 中 | 高（30-50%） | 庞氏风险 |
| 内容/社区 | 低 | 极高（50%+） | 增长慢 |
| 流动性挖矿 | 高 | 极低（<5%） | "挖提卖" |

## 核心原理

### Web3 GTM 的飞轮模型

Web3 的增长与传统 Web2 有本质区别——代币激励改变了用户获取和留存的动力学：

```mermaid
graph TD
    PRODUCT["🛠️ 产品<br/>(协议/dApp)"] --> USERS["👥 用户增长"]
    USERS --> TVL["💰 TVL/交易量增长"]
    TVL --> REVENUE["📈 协议收入增长"]
    REVENUE --> TOKEN["🪙 代币升值"]
    TOKEN --> INCENTIVE["🎁 激励更多用户"]
    INCENTIVE --> USERS

    REVENUE --> INVEST["🔬 再投资产品"]
    INVEST --> PRODUCT

    style PRODUCT fill:#60a5fa,color:#000
    style TOKEN fill:#fbbf24,color:#000
    style USERS fill:#4ade80,color:#000
```

### 空投策略的博弈

空投（Airdrop）是 Web3 特有的增长工具，但设计不当会导致反效果：

| 策略 | 先例 | 效果 | 问题 |
|------|------|------|------|
| 追溯空投 | Uniswap (2020) | 奖励早期用户 ✅ | 无法预测，无增长效应 |
| 女巫攻击 | Arbitrum (2023) | 被批量账号薅羊毛 | 空投给了机器人 |
| 线性释放 | Optimism (多轮) | 留存有所改善 | 释放期过后仍流失 |
| 行为空投 | EigenLayer Points | 激励特定行为 | 演变成"刷分"游戏 |

核心教训：空投吸引"猎人"，产品留住"用户"。空投只是获客的开始，不是终点。

## 面试痛点与核心逻辑

**Q: Web3 增长和 Web2 增长的本质区别？**
- 多维度加权（交易次数 + 金额 + 时间跨度 + 合约交互多样性）
- 非线性分配（用 sqrt/log 函数，防止巨鲸碾压）
- 链上聚类分析（Nansen labels, 资金来源分析）
- Gitcoin Passport 或其他身份证明

**Q: 积分系统 vs 直接发代币？**
- 积分：灵活、可调整、不立即稀释、可以过期
- 代币：有市场价格、不可逆、监管风险更高
- 推荐：先积分（产品市场契合期）-> 确认 PMF 后转代币

**Q: 空投后的留存率为什么这么低？**
- 空投吸引的是"猎人"而非"用户"
- 解决方案：线性释放（12 个月内逐步解锁）+ 使用才能获得更多
- 空投应该奖励行为而不是地址

**核心逻辑**：Web3 增长 = 找到真实用户 + 用代币激励留存（而非一次性吸引）——空投只是获客的开始，不是终点。

## 参考资料

- [Galxe (原 Project Galaxy) 文档](https://docs.galxe.com/) — Web3 用户获取和营销平台
- [Zealy (原 Crew3) 文档](https://docs.zealy.io/) — Web3 社区任务和增长平台
- [Web3 Marketing 指南 (a16z)](https://a16zcrypto.com/posts/article/web3-go-to-market/) — a16z Web3 市场进入策略
- [QuestN: Web3 增长工具](https://docs.questn.com/) — Web3 任务和增长营销
- [Layer3 文档](https://docs.layer3.xyz/) — Web3 用户教育和增长平台
- [Commonwealth: Web3 社区建设](https://commonwealth.im/) — 去中心化社区讨论和治理平台
