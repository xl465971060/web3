# Optimistic Rollup（欺诈证明 / 挑战期 / OP Stack）

## 背景与痛点

Optimistic Rollup 是以太坊最重要的扩容方案之一，代表项目包括 Optimism（OP Mainnet）、Arbitrum、Base（基于 OP Stack）。它的核心思想是"乐观执行"——默认假设所有交易都是有效的，只有被挑战时才进行验证。

核心痛点：**(1) 挑战期（7 天）**——用户从 L2 提款回 L1 需要等 7 天（挑战期），这对 UX 是巨大障碍；**(2) 欺诈证明复杂性**——实现正确的欺诈证明需要精确模拟 L2 执行环境，Arbitrum 花了一年多才实现无许可欺诈证明；**(3) 定序器中心化**——目前所有主流 OP Rollup 的 sequencer 都是单一实体运行，存在审查和 downtime 风险；**(4) 跨链消息传递**——L1→L2 和 L2→L1 消息传递的延迟和可靠性。

## 核心模块

### 1. OP Stack 架构

```
┌──────────────────────────────┐
│         L2 (OP Mainnet)      │
│  ┌──────────┐ ┌────────────┐ │
│  │Sequencer │ │   Batcher   │ │
│  │(执行交易)│ │(提交batch到L1)│ │
│  └──────────┘ └────────────┘ │
│  ┌──────────────────────────┐ │
│  │    op-geth (执行引擎)     │ │
│  └──────────────────────────┘ │
└──────────────────────────────┘
              ↓ batch tx data (calldata)
┌──────────────────────────────┐
│    L1 (Ethereum Mainnet)     │
│  ┌──────────────────────────┐ │
│  │  OptimismPortal          │ │ ← 存款/提款入口
│  │  L1CrossDomainMessenger  │ │ ← 跨链消息
│  │  L1StandardBridge        │ │ ← ETH/ERC20 桥
│  │  L2OutputOracle          │ │ ← L2 状态根
│  │  DisputeGameFactory      │ │ ← 欺诈证明
│  └──────────────────────────┘ │
└──────────────────────────────┘
```

### 2. 存款和提款流程

```solidity
// L1 上存款到 L2
contract OptimismPortal {
    function depositTransaction(
        address _to,
        uint256 _value,
        uint64 _gasLimit,
        bool _isCreation,
        bytes memory _data
    ) external payable {
        // 1. 将交易加入队列
        // 2. Sequencer 看到后会在 L2 上执行
        // 3. 存款通常在几分钟内确认
    }
}
```

```
提款（7 天流程）:
L2: initiateWithdraw() → L2→L1 消息
     ↓ (等待 L2 状态根提交到 L1，约 30 分钟)
L1: proveWithdrawal() → 提交提款证明
     ↓ (等待 7 天挑战期)
L1: finalizeWithdrawal() → 资金到账
```

### 3. 欺诈证明机制

```python
# 简化版欺诈证明流程
def fraud_proof(challenger, assertion):
    # 1. Sequencer 提交 L2 状态根到 L1
    # 2. Challenger 认为该状态根是错误的
    
    # 3. 二分查找争议点（Bisection）
    #    将执行过程分成多段，逐段缩小范围
    lo, hi = 0, len(assertion.steps)
    while hi - lo > 1:
        mid = (lo + hi) // 2
        # 在 L1 上执行单步验证
        if simulate_step(mid) != assertion.steps[mid]:
            hi = mid
        else:
            lo = mid
    
    # 4. 在 L1 上执行争议的单步操作
    #    如果 challenger 正确 → sequencer 被惩罚
    #    如果 challenger 错误 → challenger 被惩罚
```

### 4. OP Stack 自定义链

```toml
# deploy-config.toml —— 使用 OP Stack 启动自己的 L2
[chain]
name = "My L2 Chain"
chain_id = 42069

[l1]
chain_id = 11155111  # Sepolia
rpc_url = "https://sepolia.infura.io/v3/YOUR_KEY"

[sequencer]
batch_inbox_address = "0xff00000000000000000000000000000000042069"

[gas]
l2_genesis_block_gas_limit = 30000000
```

```bash
# 部署 L1 合约
forge script scripts/Deploy.s.sol   --rpc-url $L1_RPC   --private-key $DEPLOYER_KEY   --broadcast

# 启动 L2 节点
./op-node   --l1=$L1_RPC   --l2=http://localhost:8551   --l2.jwt-secret=./jwt.txt   --sequencer.enabled   --verifier.l1-confs=4

# 启动执行引擎
./op-geth   --datadir=./datadir   --http   --http.port=8545   --authrpc.jwtsecret=./jwt.txt
```

### 5. 主流 OP Rollup 对比

| 特性 | Optimism | Arbitrum | Base |
|------|----------|----------|------|
| 欺诈证明 | Cannon (MIPS) | Arbitrum BOLD | Cannon (OP Stack) |
| 证明系统 | 单步 MIPS | 交互式 + 单步 WASM | 同 Optimism |
| 挑战期 | 7 天 | 7 天 | 7 天 |
| Sequencer | 中心化 | 中心化 | 中心化 |
| 治理代币 | OP | ARB | 无 |
| 生态定位 | 通用 L2 | 通用 L2 | Coinbase 支持 |

## 核心原理

### Optimistic Rollup 的欺诈证明机制

Optimistic Rollup 的核心思想是**乐观假设 + 挑战期**：

1. **乐观执行**：Sequencer 将 L2 交易打包成 batch 提交到 L1，L1 默认 batch 有效
2. **挑战期（7 天）**：在此期间，任何人可以提交欺诈证明（fraud proof）质疑 batch 的有效性
3. **交互式二分**：挑战者和 Sequencer 在 L1 上进行二分查找，精确定位争议步骤
4. **单步证明**：L1 合约执行争议的那一步，判定谁对谁错

```mermaid
sequenceDiagram
    participant Seq as Sequencer
    participant L1 as L1 合约
    participant Chal as 挑战者

    Seq->>L1: 提交 Batch（断言状态根）
    Note over L1: 挑战期开始 (7天)

    Chal->>L1: 提交欺诈证明 (bond)
    Note over L1: 进入交互式二分

    Chal->>L1: 二分: 步骤 0-500
    L1->>Seq: 要求回应: 步骤 250 的状态
    Seq->>L1: 返回状态根

    Note over Chal,L1: 多轮二分直到定位到单步

    Chal->>L1: 单步证明: 步骤 42 的指令执行错误
    L1->>L1: 在 L1 EVM 中重放步骤 42
    L1-->>L1: ✅ 挑战成功！
    Note over L1: 回滚 Batch / 罚没 Sequencer 押金
    Chal-->>Chal: 获得 bond 奖励
```

### 为什么是 7 天？

7 天挑战期是一个工程权衡：
- **安全性**：足够时间让诚实验证者发现并提交欺诈证明
- **用户体验**：用户从 L2 提款到 L1 需等待 7 天（可通过第三方流动性桥加速）
- **经济学**：挑战者需要 bond（保证金），虚假挑战会被罚没

## 面试痛点与核心逻辑

**Q: 为什么提款要等 7 天？**
- 7 天是挑战期——在这期间任何人都可以提交欺诈证明来质疑 L2 状态根
- 如果 7 天无人挑战，状态根被认为是最终确认的
- 第三方"快速提款"服务（Hop Protocol、Across）通过流动性池提供即时提款

**Q: Sequencer 中心化的问题和解决方案？**
- 问题：单个 sequencer 可以审查交易、抢跑
- 缓解：强制交易通道（L1 上直接提交，sequencer 必须在 N 分钟内处理）
- 长期：去中心化 sequencer 网络（如 Espresso、OP Stack 的 shared sequencing）

**Q: OP Stack 和 Arbitrum Orbit 的区别？**
- OP Stack: 开源 MIT 许可，标准化的 L2 框架
- Arbitrum Orbit: 更多定制化选项（AnyTrust chain、自定义 gas token）
- OP Stack 更适合快速启动，Orbit 更适合高性能定制

**核心逻辑**：Optimistic Rollup = "我相信你，但你可以被举报"。核心创新是用经济学惩罚（欺诈证明质押）替代密码学验证，用 7 天挑战期换取高吞吐和低交易成本。

## 参考资料

- [Optimism 文档](https://docs.optimism.io/) — OP Stack 和 Optimistic Rollup 技术文档
- [Arbitrum 文档](https://docs.arbitrum.io/) — Arbitrum Nitro 技术文档
- [Optimism 白皮书](https://www.optimism.io/vision) — Optimistic Rollup 协议设计
- [Arbitrum Nitro 白皮书](https://github.com/OffchainLabs/nitro/blob/master/docs/Nitro%20Overview.md) — Arbitrum Nitro 技术概述
- [EIP-4844: Proto-Danksharding (Blob)](https://eips.ethereum.org/EIPS/eip-4844) — L2 数据可用性优化
- [Superchain 文档](https://docs.optimism.io/stack/explainer) — Optimism Superchain 愿景
