# Governor 框架（proposal / vote / execute / timelock / 紧急）

## 背景与痛点

Governor 框架（由 OpenZeppelin 实现）是以太坊 DAO 治理的事实标准。它为代币持有者提供了链上提案、投票和执行的能力——让协议管理从"多签说了算"演进到"社区说了算"。

核心痛点：**(1) 治理攻击**——攻击者通过闪电贷借大量代币 → 提案 → 投票通过 → 执行恶意提案 → 归还代币。防御需要 snapshot 机制（投票权重在提案创建时确定）；**(2) 投票冷漠**——大多数代币持有者不愿意花 gas 去投票，导致少数大户控制提案结果。需要委托投票和 gasless 投票方案；**(3) Timelock 的两难**——Timelock 太长（48h）影响紧急响应，太短（1h）起不到保护作用；**(4) 升级 vs 治理的权限划分**——哪些变更需要全票通过（Governor），哪些可以由多签快速执行（Ops）？没有清晰边界会导致治理混乱。

## 核心模块

### 1. Governor 合约架构

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/governance/Governor.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorCountingSimple.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorVotes.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorVotesQuorumFraction.sol";
import "@openzeppelin/contracts/governance/extensions/GovernorTimelockControl.sol";

contract MyDAOGovernor is 
    Governor, 
    GovernorCountingSimple,    // 简单计数：For/Against/Abstain
    GovernorVotes,             // 使用 ERC20Votes 作为投票权重
    GovernorVotesQuorumFraction, // 法定人数（如 4% 总供应量）
    GovernorTimelockControl    // 执行前 Timelock 延迟
{
    constructor(
        IVotes _token,         // 治理代币
        TimelockController _timelock
    ) Governor("MyDAO Governor") {
        // ...
    }
    
    // 投票延迟（提案创建后多久开始投票）
    function votingDelay() public pure override returns (uint256) {
        return 7200; // ~1 天 (7200 blocks @ 12s)
    }
    
    // 投票周期
    function votingPeriod() public pure override returns (uint256) {
        return 50400; // ~7 天
    }
    
    // 法定人数
    function quorum(uint256 blockNumber) public pure override returns (uint256) {
        return 400_000e18; // 4% of 10M total supply
    }
    
    // 提案阈值：需要多少代币才能发起提案
    function proposalThreshold() public pure override returns (uint256) {
        return 10_000e18; // 持有 10k 代币才能提案
    }
}
```

### 2. 创建和执行提案

```solidity
// 前端调用示例
async function createProposal(
    governor: GovernorContract,
    targets: string[],
    values: bigint[],
    calldatas: string[],
    description: string
) {
    // 1. 生成提案描述哈希
    const descriptionHash = keccak256(toUtf8Bytes(description))
    
    // 2. 提交提案（需要持有 >= proposalThreshold 的代币）
    const tx = await governor.propose(
        targets,
        values,
        calldatas,
        description
    )
    
    // 3. 等待提案创建 → votingDelay 后开始投票
    const receipt = await tx.wait()
    const proposalId = receipt.events[0].args.proposalId
    
    return proposalId
}

// 投票
async function vote(proposalId: bigint, support: 0 | 1 | 2) {
    // 0 = Against, 1 = For, 2 = Abstain
    await governor.castVote(proposalId, support)
}

// 委托投票（一次设置，持续有效）
await token.delegate(chosenDelegate)
```

```solidity
// Timelock 强制执行延迟
contract TimelockController {
    function schedule(
        address target, uint256 value, bytes calldata data,
        bytes32 predecessor, bytes32 salt, uint256 delay
    ) external onlyRole(PROPOSER_ROLE) {
        // 注册执行时间 = now + delay
    }
    
    function execute(
        address target, uint256 value, bytes calldata data,
        bytes32 predecessor, bytes32 salt
    ) external payable onlyRole(EXECUTOR_ROLE) {
        // 延迟过了才能执行
    }
}
```

### 3. 紧急响应机制

```solidity
contract EmergencyGovernor is Governor {
    // 标准提案: 需要 votingDelay + votingPeriod + timelock
    // 紧急提案: 缩短延迟，提高法定人数
    
    // 紧急提案阈值（更高）
    function proposalThreshold() public pure override returns (uint256) {
        return 100_000e18; // 10x normal
    }
    
    // 紧急提案的投票周期（24h instead of 7d）
    function votingPeriod() public pure override returns (uint256) {
        if (isEmergency()) return 7200;  // 1 day
        return 50400;                     // 7 days
    }
    
    // 紧急提案判定
    function isEmergency() internal view returns (bool) {
        // 检查提案标题是否包含 "EMERGENCY"
        return bytes(proposalDescription).length > 0;
    }
    
    // 紧急提案的 quorum 要求更高
    function quorum(uint256) public pure override returns (uint256) {
        if (isEmergency()) return 800_000e18;  // 8%
        return 400_000e18;                      // 4%
    }
}
```

### 4. 委托投票机制

```solidity
// ERC20Votes: 代币持有者可以委托投票权
contract GovernanceToken is ERC20, ERC20Permit, ERC20Votes {
    constructor() ERC20("MyDAO Token", "DAO") ERC20Permit("MyDAO Token") {
        _mint(msg.sender, 10_000_000 * 10 ** decimals());
    }
    
    // 以下 override 是必须的
    function _update(address from, address to, uint256 value)
        internal override(ERC20, ERC20Votes)
    {
        super._update(from, to, value);
    }
    
    function nonces(address owner)
        public view override(ERC20Permit, Nonces)
        returns (uint256)
    {
        return super.nonces(owner);
    }
}
```

## 核心原理

### Governor 合约的三权分立

OpenZeppelin Governor 将治理拆解为三个正交维度：

1. **提案权（Proposal Threshold）**：需要持有多少代币才能发起提案
2. **投票权（Voting Power）**：每个地址的投票权重（通常是代币数量 × 时间加权）
3. **执行权（Execution）**：通过后的提案如何执行（Timelock 延迟执行）

```mermaid
stateDiagram-v2
    [*] --> Pending: 提交提案<br/>(需达到提案门槛)
    Pending --> Active: 投票延迟期结束<br/>(~1 day)
    Active --> Defeated: 投票期结束<br/>反对 > 赞成
    Active --> Succeeded: 投票期结束<br/>赞成 > 反对 + 达到法定人数
    Succeeded --> Queued: 提案进入 Timelock 队列
    Queued --> Executed: Timelock 延迟到期<br/>(~2 days)
    Queued --> Expired: 超时未执行
    Executed --> [*]

    note right of Active: 投票期: 3-7 天<br/>法定人数: 4-10% 总供应量
    note right of Queued: Timelock 延迟<br/>给用户时间退出
```

### 时间锁的经济安全

Timelock 的核心目的不是"延迟"，而是**给利益相关者反应时间**：

- 如果恶意提案通过（如将金库转移到攻击者地址），用户有 2 天时间撤出资金
- 治理攻击（通过闪电贷购买治理代币投票）在 Timelock 期间可以被发现和阻止
- 这是"代码即法律"世界的紧急出口

## 面试痛点与核心逻辑

**Q: Governor 的生命周期？提案从创建到执行需要多久？**
- 使用 `GovernorVotes` 的 checkpoint 机制：投票权重 = `getPastVotes(account, proposalSnapshot)`
- proposalSnapshot 是提案创建时的区块，攻击者无法提前知道区块号
- 闪电贷必须同一交易内还回 → 无法跨越区块 → 无法影响 snapshot

**Q: Timelock 的最佳实践？**
- 标准提案: 48 小时
- 紧急提案: 0-4 小时（但需要更高投票门槛）
- 关键参数变更：7 天（给社区充分反应时间）
- 执行者角色：Executor 应分配给所有人（execute 只是执行已通过的提案）

**Q: 如何解决投票冷漠？**
- Gasless 投票：使用 ERC-4337 Paymaster 赞助投票 gas
- 链下投票 + 链上执行：Snapshot（链下投票）+ SafeSnap（链上执行）
- 投票激励：投票者获得协议费用分成
- 委托：允许专家/代表替你投票（Liquid Democracy）

**核心逻辑**：Governor = 提案权（代币门槛）+ 投票权（代币权重 + 委托）+ 执行权（时间锁延迟）——三个维度的平衡决定了治理的去中心化程度和效率。

## 参考资料

- [OpenZeppelin Governor 文档](https://docs.openzeppelin.com/contracts/5.x/governance) — Solidity 治理合约框架
- [Compound Governor 文档](https://docs.compound.finance/governance/) — Compound 治理协议设计
- [OpenZeppelin Governor Guide](https://blog.openzeppelin.com/governor-smart-contract-guide/) — Governor 合约开发指南
- [Tally 文档](https://docs.tally.xyz/) — DAO 治理前端和工具
- [EIP-6372: Contract Clock](https://eips.ethereum.org/EIPS/eip-6372) — 治理合约时钟标准
- [L2 Governor 最佳实践](https://docs.openzeppelin.com/contracts/5.x/governance#cross_chain) — 跨链治理实现指南
