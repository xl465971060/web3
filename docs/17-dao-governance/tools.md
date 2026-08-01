# DAO 工具（Snapshot / Tally / Syndicate / Aragon / JokeDAO）

## 背景与痛点

DAO 工具栈是 Web3 治理的基础设施层，涵盖从社区讨论到链上执行的全链路。选择合适的工具组合直接影响 DAO 的运营效率和去中心化程度。

核心痛点：**(1) 工具碎片化**——讨论在 Discourse，温度检查在 Snapshot，正式投票在 Tally，执行在 Safe——5 个平台间切换；**(2) 成本问题**——每个链上投票需要 gas，活跃的 DAO 一个月光投票 gas 可能上万美元（主网）；**(3) 治理安全性**——链下投票（Snapshot）的结果如何安全地转化为链上执行（Safe）？如果中间人篡改怎么办？**(4) 合规性**——DAO 的法律实体在哪？成员 KYC 吗？税收如何处理？

## 核心模块

### 1. Snapshot —— 链下投票

```typescript
// Snapshot: 链下签名投票（免费、快）
// 投票权重基于某个 block 的余额快照

// 创建提案
const proposal = {
  space: 'my-dao.eth',      // ENS 空间
  title: 'Treasury Diversification Plan',
  body: 'Diversify 20% of governance tokens into ETH...',
  choices: ['Yes', 'No', 'Abstain'],
  start: Math.floor(Date.now() / 1000),
  end: Math.floor(Date.now() / 1000) + 86400 * 5, // 5 days
  snapshot: 19000000,       // 以此区块的余额计算投票权重
  type: 'single-choice',    // single-choice / weighted / quadratic / ranked
}

// 投票（用户通过钱包签名，不上链）
// client.vote(proposalId, choice)
```

```typescript
// Snapshot 策略配置（space.json）
{
  "strategies": [
    {
      "name": "erc20-balance-of",
      "params": {
        "address": "0xGovernanceToken",
        "symbol": "DAO",
        "decimals": 18
      }
    },
    {
      "name": "staking-balance",
      "params": {
        "address": "0xStakingContract",
        "symbol": "veDAO"
      }
    }
  ]
}
```

### 2. Tally —— 链上治理界面

```typescript
// Tally: 前端治理仪表板 + API
// 提供：
// - 提案浏览器（过去/现在/未来）
// - 委托管理面板
// - 投票界面（连接钱包直接投票）

// Tally API 查询活跃提案
const query = `
  query ActiveProposals {
    proposals(
      first: 10,
      where: { status: "ACTIVE" }
    ) {
      id
      title
      description
      forVotes
      againstVotes
      quorum
      endsAt
    }
  }
`
```

### 3. Syndicate —— DAO 法律实体 + 银行账户

```typescript
// Syndicate: 为 DAO 提供法律包装 + 法币出入金

// 功能:
// - DAO LLC / Foundation 注册（Wyoming DAO LLC, Cayman Foundation）
// - 法币银行账户（通过 Mercury / Brex）
// - 合规 KYC/AML
// - 税务申报自动化
// - 投资组合追踪

// API 创建 DAO 实体
const dao = await syndicate.createDAO({
  name: 'MyDAO',
  jurisdiction: 'wyoming-llc',
  members: [
    { address: '0x...', role: 'admin' },
    { address: '0x...', role: 'member' },
  ],
  bankConnection: 'mercury',
})
```

### 4. Aragon —— 模块化 DAO 框架

```solidity
// Aragon OSx: 模块化 DAO 协议
// DAO = Plugin1 + Plugin2 + Plugin3
// 每个 Plugin 提供一种治理功能

// 安装 Token Voting Plugin
function installTokenVoting() {
    // 1. Prepare installation params
    TokenVotingSetupParams({
        votingSettings: VotingSettings({
            supportThreshold: 50,   // >50% 支持通过
            minParticipation: 15,   // 最少 15% 参与
            minDuration: 3600,      // 最少 1h 投票
        }),
        token: governanceToken,
    })
    
    // 2. Propose plugin installation
    dao.applyInstallation(tokenVotingPlugin)
}

// 可安装的 Plugin:
// - Token Voting (代币投票)
// - Multisig (多签)
// - Admin (紧急管理)
// - Membership (基于 NFT/SBT 的治理)
```

### 5. JokeDAO —— 趣味投票

```typescript
// JokeDAO: 简单快速的链上投票（适合 hackathon/竞赛/趣味投票）
import { JokeDAO } from '@jokedao/sdk'

const contest = await JokeDAO.createContest({
  name: 'Best Hackathon Project',
  choices: ['Project A', 'Project B', 'Project C'],
  votingPeriod: 3600,  // 1 hour
  token: '0x...',       // 投票 token（可选）
})

// 简洁、轻量、免费
```

### 6. 工具栈对比

| 工具 | 用途 | 链上/链下 | 成本 |
|------|------|----------|------|
| Discourse | 治理讨论 | 链下 | 免费 |
| Snapshot | 信号/温度检查投票 | 链下签名 | 免费 |
| Tally | 链上正式投票 | 链上 | Gas |
| Safe | 金库多签 | 链上 | Gas |
| Aragon | 完整 DAO 框架 | 链上 | 部署 Gas |
| Syndicate | 法律实体 + 银行 | 链下 | 月费 |
| JokeDAO | 轻量链上投票 | 链上 | Gas |
| Coordinape | 贡献者报酬分配 | 链下 | 免费 |

## 核心原理

### DAO 工具栈的六层架构

现代 DAO 依赖一套完整的软件栈，每层解决特定的治理问题：

```mermaid
graph TD
    subgraph "DAO 操作系统"
        L1["📢 讨论层: Discourse / Discord<br/>提案前讨论 + 社区共识"]
        L2["📊 温度检查: Snapshot<br/>链下投票 (免费, Gasless)"]
        L3["🗳️ 正式投票: Governor / Tally<br/>链上投票 (绑定 + 可执行)"]
        L4["🔒 执行层: Safe (多签) + Timelock<br/>金库操作 + 延迟执行"]
        L5["💰 支付层: Coordinape / Sablier<br/>贡献者酬劳 + 流支付"]
        L6["⚖️ 法律层: Syndicate / 注册实体<br/>法律包装 + 税务合规"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> L6

    style L1 fill:#e2e8f0,color:#000
    style L3 fill:#60a5fa,color:#000
    style L4 fill:#f87171,color:#000
    style L6 fill:#4ade80,color:#000
```

### 链下 vs 链上投票的分工

| 维度 | 链下 (Snapshot) | 链上 (Governor) |
|------|----------------|-----------------|
| Gas 成本 | 免费 | ~$5-50（投票者自付） |
| 约束力 | 信号 | 绑定（自动执行） |
| 安全性 | 依赖 Snapshot 服务 | 以太坊共识安全 |
| 适用场景 | 温度检查、社区信号 | 金库分配、合约升级 |
| 抗 Sybil | 弱（可用策略增强） | 强（余额证明） |

## 面试痛点与核心逻辑

**Q: DAO 工具栈的核心组件？Snapshot vs 链上投票的分工？**
- Snapshot: 链下、免费、快速，适合温度检查和非约束性投票
- Tally: 链上、支付 gas、不可篡改，适合资金分配和合约升级
- 典型流程：Discourse 讨论 → Snapshot 温度检查 → Tally 正式链上投票

**Q: Aragon 和 OpenZeppelin Governor 的区别？**
- OZ Governor: 单一治理合约，适合简单需求
- Aragon OSx: 模块化 DAO 框架，可安装/卸载 Plugin
- Aragon 更灵活但更复杂，OZ Governor 更简单但功能固定

**Q: DAO 为什么要法律实体（Syndicate）？**
- 保护成员免受个人责任（如果 DAO 被诉）
- 签订合同（服务提供商、合作伙伴）需要法律实体
- 法币出入金需要银行账户
- 税务合规（DAO 代币激励对不同国家成员有不同税务处理）

**核心逻辑**：DAO 工具 = 讨论（Discourse）+ 投票（Snapshot + Tally）+ 金库（Safe）+ 法律（Syndicate）+ 支付（Coordinape/Streaming）——形成完整的去中心化组织操作系统。

## 参考资料

- [Aragon 文档](https://docs.aragon.org/) — DAO 创建和管理平台
- [DAOhaus (Moloch DAO)](https://daohaus.club/docs) — Moloch DAO 框架和工具
- [Syndicate 文档](https://docs.syndicate.io/) — DAO 投资基础设施
- [XDAO: 多链 DAO 构建器](https://docs.xdao.app/) — 无代码多链 DAO 创建工具
- [Govrn: 贡献追踪](https://docs.govrn.io/) — DAO 贡献者激励和追踪
- [DAOlens: DAO 分析](https://www.daolens.com/) — DAO 数据分析和管理看板
