# Bug Bounty 流程

## 技术背景

即使通过内部测试、审计工具、人工审计和形式化验证，部署后的智能合约仍可能存在未知漏洞。没有人比整个安全社区的「白帽黑客」更擅长发现这些漏洞。

**Bug Bounty（漏洞赏金）** 是协议方公开悬赏，邀请安全研究人员发现并报告漏洞。不同于传统软件（通常修复即可），Web3 的 Bug Bounty 格外重要——因为漏洞意味着直接的资金损失。

Immunefi 是 Web3 最大的 Bug Bounty 平台，覆盖 $100B+ TVL，支付了超过 $100M 赏金。顶级白帽黑客年收入可达 $1M+。

## 解决的痛点

| 痛点 | Bug Bounty 方案 |
|------|----------------|
| 内部测试覆盖有限 | 全球数千安全专家帮你找 |
| 漏洞在黑市被利用 | 合法渠道 + 高额赏金吸引白帽 |
| 零日漏洞无感知 | 白帽提交后提示修复窗口 |
| 安全事故 PR 灾难 | 提前发现 = 避免公开出丑 |

## 模块与 Demo

### 1. Bug Bounty 平台架构

```
┌────────────────────────────────────────────────────────┐
│                   Immunefi / Hats / Cantina            │
│                                                        │
│  ┌──────────┐   ┌──────────┐   ┌────────────────────┐  │
│  │ Protocol │   │ Security │   │  Bounty Platform   │  │
│  │ (甲方)   │   │ Researcher│   │  (仲裁)            │  │
│  └────┬─────┘   └────┬─────┘   └────────┬───────────┘  │
│       │              │                  │              │
│       ▼              ▼                  ▼              │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Program Lifecycle                     │  │
│  │  1. Protocol creates bounty program               │  │
│  │  2. Sets scope, rewards, rules                    │  │
│  │  3. Researchers submit reports                    │  │
│  │  4. Protocol triages & validates                  │  │
│  │  5. Payment upon confirmed fix                    │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### 2. Bounty Program 设计

```yaml
# immunefi-program.yaml
program:
  name: "MyDeFi Protocol"
  max_bounty: "$1,000,000"
  
  # 资产范围
  scope:
    blockchain:
      - network: ethereum
        address: "0x1234...5678"  # 核心合约
      - network: arbitrum
        address: "0xabcd...ef01"  # L2 部署
    web_app:
      - "https://app.mydefi.io"
      - "https://api.mydefi.io"
  
  # 影响等级与赏金
  impacts:
    - name: "Critical - Direct theft of funds"
      reward: "$50,000 - $1,000,000"
      
    - name: "High - Permanent freezing of funds"
      reward: "$20,000 - $50,000"
      
    - name: "Medium - Theft of unclaimed yield"
      reward: "$5,000 - $20,000"
      
    - name: "Low - Contract fails to deliver promised returns"
      reward: "$1,000 - $5,000"
      
    - name: "Informational - Gas optimizations"
      reward: "$500 - $1,000"

  # 排除范围
  out_of_scope:
    - "Third-party dependencies (OpenZeppelin)"
    - "Already reported issues"
    - "Theoretical vulnerabilities without PoC"
    - "Phishing or social engineering"
    - "UI/UX bugs without fund loss"
```

### 3. 漏洞报告流程

```typescript
// 白帽黑客提交流程（伪代码）
interface BugReport {
  title: string
  severity: 'Critical' | 'High' | 'Medium' | 'Low' | 'Info'
  description: string
  impact: string
  proof_of_concept: string    // PoC 交易或脚本
  suggested_fix?: string
  attachments?: string[]
}

// 报告模板
const report: BugReport = {
  title: "[CRITICAL] Reentrancy in Vault.withdraw() allows full fund drain",
  severity: "Critical",
  description: `
## Summary
The Vault.withdraw() function performs an external call (ETH transfer)
before updating the user's balance, enabling a reentrancy attack.

## Vulnerability Details
In Vault.sol:L45, the \`call{value: balance}("")\` is executed before
\`balances[msg.sender] = 0\` on L47. This violates the CEI pattern.

## Impact
An attacker can drain the entire vault balance (currently ~$5M TVL)
by deploying a malicious contract that re-enters withdraw().

## Proof of Concept
`,
  proof_of_concept: `
\`\`\`solidity
// Attacker contract — deployed and tested on mainnet fork
contract Exploit {
    Vault vault = Vault(0x...);
    
    function attack() external payable {
        vault.deposit{value: 1 ether}();
        vault.withdraw();
    }
    
    receive() external payable {
        if (address(vault).balance >= 1 ether) {
            vault.withdraw();
        }
    }
}
\`\`\`

// Tx on mainnet fork proving the exploit:
// Block: 19234000
// Vault balance before: 500 ETH
// Vault balance after: 0 ETH
`,
  suggested_fix: `
Reorder operations in Vault.withdraw() to follow CEI:
1. Cache balance
2. Set balance to 0
3. Transfer ETH (external call last)

Or add OpenZeppelin's ReentrancyGuard.
`,
}
```

```typescript
// 协议方处理流程
async function handleBugReport(report: BugReport) {
  // 1. 分类（Triage）
  const triage = await triageReport(report)
  
  if (triage.isDuplicate) {
    return { status: 'closed', reason: 'Duplicate of #123' }
  }
  
  if (triage.isOutOfScope) {
    return { status: 'closed', reason: 'Out of scope' }
  }
  
  // 2. 验证（Reproduce）
  const verified = await verifyPoC(report.proof_of_concept)
  if (!verified) {
    return { status: 'needs_info', message: 'Cannot reproduce PoC' }
  }
  
  // 3. 评估严重性（Severity Assessment）
  const severity = await assessSeverity(report, verified)
  
  // 4. 修复（Fix）
  const fixTx = await deployFix(report.suggested_fix)
  
  // 5. 支付赏金（Payout）
  await payBounty(
    report.submitter,
    calculateReward(severity, verified.impact)
  )
  
  // 6. 公开披露（Disclosure，可选）
  if (report.submitterAgreesToDisclosure) {
    await publishAdvisory(report, fixTx)
  }
}
```

### 4. 赏金支付机制

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// 链上 Bug Bounty — 将赏金锁定在合约中
contract OnChainBugBounty {
    address public protocol;
    uint256 public maxBounty;
    uint256 public remainingBounty;
    
    struct Submission {
        address researcher;
        bytes32 reportHash; // 报告内容的哈希
        uint256 requestedBounty;
        bool approved;
        bool paid;
    }
    
    mapping(bytes32 => Submission) public submissions;
    
    constructor() payable {
        protocol = msg.sender;
        maxBounty = msg.value;
        remainingBounty = msg.value;
    }
    
    // 研究者提交报告哈希（不公开内容，防止被抢注）
    function submitReport(
        bytes32 reportHash,
        uint256 requestedBounty
    ) external {
        require(submissions[reportHash].researcher == address(0), "Already submitted");
        submissions[reportHash] = Submission({
            researcher: msg.sender,
            reportHash: reportHash,
            requestedBounty: requestedBounty,
            approved: false,
            paid: false
        });
    }
    
    // 协议方批准并支付
    function approveAndPay(
        bytes32 reportHash,
        uint256 bounty
    ) external {
        require(msg.sender == protocol, "Only protocol");
        Submission storage sub = submissions[reportHash];
        require(!sub.paid, "Already paid");
        require(bounty <= remainingBounty, "Insufficient bounty funds");
        
        sub.approved = true;
        sub.paid = true;
        remainingBounty -= bounty;
        
        payable(sub.researcher).transfer(bounty);
    }
    
    // 协议方可提取剩余赏金
    function withdrawRemaining() external {
        require(msg.sender == protocol, "Only protocol");
        payable(protocol).transfer(remainingBounty);
        remainingBounty = 0;
    }
}
```

### 5. 安全响应时间线（SLA）

```yaml
# 关键安全事件的响应 SLA
response_timeline:
  initial_acknowledgment: "24 hours"
  triage_complete: "48 hours"
  
  critical_vulnerability:
    fix_deployed: "72 hours"
    bounty_paid: "7 days"
    
  high_vulnerability:
    fix_deployed: "7 days"
    bounty_paid: "14 days"
    
  medium_vulnerability:
    fix_deployed: "14 days"
    bounty_paid: "30 days"
    
  post_fix:
    public_disclosure: "After fix confirmed and users migrated"
    retrospective: "Published within 2 weeks"
```

## 核心原理

### Bug Bounty 的经济学设计

Bug Bounty 不是慈善，而是一个**精心设计的非对称信息博弈**：

**核心经济学原理**：

1. **激励相容（Incentive Compatibility）**：赏金必须高于漏洞在黑市的售价，否则白帽无动力报告。一个 Critical 漏洞的黑市价可能 $1M+，赏金若只 $10K 则无人理会。

2. **逆向选择（Adverse Selection）**：如果赏金分级不清晰（Critical / High / Medium），白帽倾向于保留最严重的漏洞等待更高赏金，导致协议暴露在最大风险下。

3. **信号传递（Signaling）**：高额赏金计划本身就是安全信号——告诉社区"我们认真对待安全"。Immunefi 的排行榜是协议的信任背书。

```mermaid
sequenceDiagram
    participant WH as 🎩 白帽黑客
    participant PLAT as 🛡️ Immunefi
    participant PROJ as 🏦 项目方

    WH->>WH: 发现漏洞
    WH->>PLAT: 提交漏洞报告 (加密)
    PLAT->>PLAT: 初步验证
    PLAT->>PROJ: 转发报告 (脱敏)
    
    PROJ->>PROJ: 确认漏洞 + 评估严重性
    alt 确认有效
        PROJ->>PLAT: 锁定赏金 (Vault)
        PROJ->>PROJ: 修复漏洞
        PROJ->>PLAT: 确认修复完成
        PLAT->>WH: 支付赏金 💰
    else 拒绝 (争议)
        PROJ->>PLAT: 说明理由
        PLAT->>PLAT: Immunefi 仲裁
    else 无效
        PROJ->>PLAT: 驳回
    end
```

### 赏金定价的博弈

Immunefi 的定价参考：
- **Critical**（直接资金损失 > $100K）：$50K - $1M+（通常为损失上限的 10%）
- **High**（间接损失 / 数据泄露）：$10K - $50K
- **Medium**（DoS / Gas griefing）：$1K - $10K

关键原则：赏金 = max(漏洞市场价, 协议风险的 10%)——确保白帽的最优策略是报告而非利用。

## 面试核心

### Q1: Bug Bounty 的赏金如何定价？
基于 **CVSS（Common Vulnerability Scoring System）** 的 Web3 定制版本：
- **Critical**（$50k-$1M+）：直接盗窃资金、无限增发、接管治理
- **High**（$10k-$50k）：永久冻结资金、价格操纵、未授权升级
- **Medium**（$2k-$10k）：临时冻结、收益损失、Gas 浪费
- **Low/Info**（$100-$2k）：非关键合约的漏洞、Gas 优化

定价参考：TVL 的 0.1% - 10%，取决于漏洞的利用难度和影响范围。

### Q2: 白帽黑客如何保护自己的发现不被抢注？
1. **提交报告哈希**而不公开内容（仅提交 keccak256 哈希）
2. **在安全平台提交**（Immunefi 有时间戳记录）
3. **不公开讨论**发现，直到协议确认修复
4. **遵循平台仲裁流程**，如果协议赖账平台可介入

### Q3: 收到 Critical 漏洞报告后，协议方的正确处理步骤？
1. **确认收到**（24h 内）：感谢研究者，确认已收到
2. **验证 PoC**（48h 内）：在分叉环境重现漏洞
3. **分类定级**：确认严重性
4. **紧急修复**（72h 内）：如果是可被利用的 Critical
5. **联系交易所/桥**：如果涉及跨链资产，通知相关方暂停
6. **支付赏金**：修复后 7 天内付款
7. **事后复盘**：发布 Post-mortem

### Q4: Immunefi 和传统 HackerOne 的区别？
Immunefi 专注于 Web3：
- 赏金用加密货币支付
- 支持链上 Proof of Concept 验证
- 协议方可以创建「Vault」锁定赏金
- 白帽可以匿名提交（仅需 ETH 地址）
- 有专门的 Smart Contract 和 Blockchain 分类

## 参考资料

- [Immunefi: Web3 漏洞赏金平台](https://immunefi.com/) — 最大的 Web3 安全漏洞赏金平台
- [HackerOne](https://www.hackerone.com/) — 全球领先的漏洞赏金和渗透测试平台
- [Code4rena](https://code4rena.com/) — 社区驱动的智能合约审计竞赛平台
- [Sherlock: 智能合约审计](https://www.sherlock.xyz/) — DeFi 协议安全审计和保险平台
- [Cantina: Web3 安全市场](https://cantina.xyz/) — Web3 安全研究人员和审计竞赛平台
- [OpenZeppelin 审计披露](https://blog.openzeppelin.com/security-audits/) — OpenZeppelin 公开审计报告库
