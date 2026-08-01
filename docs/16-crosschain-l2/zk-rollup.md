# ZK-Rollup（有效性证明 / zkEVM / zkSync vs Scroll）

## 背景与痛点

ZK-Rollup 使用零知识证明（ZKP）来验证 L2 交易批次的正确性——每批交易提交到 L1 时附带一个密码学证明（validity proof），L1 验证该证明即可确认整批交易的合法性，无需 7 天挑战期。这解决了 Optimistic Rollup 的两个最大痛点：提款延迟和信任假设。

核心痛点：**(1) zkEVM 兼容性**——以太坊的 EVM 不是为 ZKP 设计的，完整兼容 zkEVM 极其困难（SHA3/Keccak256、预编译合约等开销巨大）；**(2) 证明生成成本**——每个批次需要生成证明（proving cost），虽然 L2 交易本身便宜，但批量证明的固定成本需要足够的交易量来摊销；**(3) 类型选择**——Type-1（完全等效）到 Type-4（语言级兼容），越高类型兼容性越好但性能越差；**(4) 证明系统的演进**——从 Groth16 到 PLONK 到 STARK，每种证明系统在证明大小/验证成本/可信设置方面有不同权衡。

## 核心模块

### 1. ZK-Rollup 架构

```
L2 交易流程:
用户 → Sequencer(收集交易) → Prover(生成证明) → L1(验证证明)

提交批次到 L1:
┌──────────────────┐
│ Batch Data       │ ← 压缩后的交易数据 (state diffs)
│ Validity Proof   │ ← ZK 证明 (证明状态转换正确)
│ New State Root   │ ← 执行后的新状态根
└──────────────────┘

L1 合约验证:
function commitBatch(batch, proof) {
    require(verifyProof(prevStateRoot, batch, proof, newStateRoot));
    stateRoot = newStateRoot;  // 即时确认！
}
```

### 2. zkEVM 类型（Vitalik 分类）

```
Type 1: 完全以太坊等效 (Ethereum-equivalent)
  - 100% 兼容以太坊 L1
  - 证明速度极慢（小时级）
  - 代表: Taiko (Type-1 based rollup)

Type 2: EVM 等效 (EVM-equivalent)
  - 兼容所有 EVM opcodes 和预编译
  - 数据结构（state tree、block structure）可能不同
  - 代表: Scroll

Type 2.5: EVM 等效 + 优化
  - Gas cost 不同于 L1（优化 expensive opcodes）
  - 代表: 大部分 zkEVM

Type 3: EVM 几乎等效
  - 去掉极难证明的预编译（如某些哈希函数）
  - 代表: Polygon zkEVM (原 Hermez)

Type 4: 语言级兼容
  - Solidity/Vyper 编译到 ZK 友好的字节码
  - 不兼容 EVM 字节码
  - 代表: zkSync Era (LLVM→ZK-bytecode)
```

### 3. zkSync Era —— Type-4 zkEVM

```javascript
// zkSync 特有的系统合约和预编译
// 在 zkSync 上部署合约的差异

// 1. 合约地址计算不同（使用 CREATE2）
// L1: address = keccak256(rlp([sender, nonce]))[12:]
// zkSync: 使用 CREATE2 + 特殊 salt

// 2. 系统合约
//   ContractDeployer (0x0000...8006): 管理部署
//   L2EthToken (0x0000...800a): ETH token 实现
//   NonceHolder (0x0000...8003): nonce 管理

// 3. 原生 Account Abstraction
//   所有账户默认支持 paymaster
//   IAccount 接口（替代 EOA 的签名验证）

// zkSync hardhat 插件部署
import { Deployer } from '@matterlabs/hardhat-zksync-deploy'

const deployer = new Deployer(hre, wallet)
const artifact = await deployer.loadArtifact('MyContract')
const contract = await deployer.deploy(artifact, [arg1, arg2])
```

### 4. Scroll —— Type-2 zkEVM

```bash
# Scroll 是 Type-2 zkEVM —— 字节码级别兼容
# 可以直接使用现有的 Solidity 合约（无需修改）

# 部署到 Scroll
forge create src/MyContract.sol:MyContract   --rpc-url $SCROLL_RPC   --private-key $PRIVATE_KEY

# Scroll 使用 Halo2 证明系统
# Proof generation pipeline:
#   1. 交易执行 → trace
#   2. Trace → 电路约束 (witness)
#   3. 约束 → Halo2 proof (~1MB)
#   4. Proof → L1 验证 (~500k gas)
```

### 5. 三大 zkEVM 对比

| 特性 | zkSync Era | Scroll | Polygon zkEVM |
|------|-----------|--------|----------------|
| zkEVM Type | Type-4 | Type-2 | Type-3 |
| 兼容性 | Solidity 源码兼容 | 字节码兼容 | 几乎字节码兼容 |
| 证明系统 | Boojum (STARK-based) | Halo2 | PIL + plonky2 |
| AA 支持 | 原生 | 后续添加 | EIP-4337 |
| Gas Token | ETH | ETH | ETH / POL |
| 特色 | Hyperchains、原生 AA | 最高 EVM 兼容 | 聚合证明 |

## 核心原理

### ZK-Rollup 的有效性证明

ZK-Rollup 用**密码学证明**替代 Optimistic Rollup 的**经济博弈**：

核心流程：L2 Sequencer 执行交易 → 生成状态转换的 ZK 证明 → 提交 batch + proof 到 L1 → L1 验证 proof → 立即确认

```mermaid
sequenceDiagram
    participant Users as L2 用户
    participant Seq as Sequencer
    participant Prover as ZK Prover
    participant L1 as L1 合约 (Verifier)

    Users->>Seq: 发送交易
    Seq->>Seq: 排序 + 执行交易
    Seq->>Prover: 发送交易批次 + 状态转换

    Note over Prover: 生成 ZK 证明<br/>(Groth16 / PLONK / STARK)

    Prover-->>Seq: proof + 新状态根
    Seq->>L1: 提交 batch + proof + 新状态根
    L1->>L1: 验证 proof (O(1) gas!)
    L1-->>L1: ✅ Proof 验证通过
    Note over L1: 状态根立即更新<br/>无需等待挑战期！

    Note over Users: 提款即时到账 (无 7 天等待)
```

### 多项式承诺与证明系统

ZK-Rollup 的核心密码学组件是**多项式承诺方案**：

1. 将状态转换表示为一个多项式 P(x)
2. Prover 生成证明 π 证明：∃ w s.t. P(w) 满足约束
3. Verifier 只需 O(1) 时间验证 π

三种主流证明系统：

| 方案 | 证明大小 | 验证 Gas | 可信设置 |
|------|---------|---------|---------|
| Groth16 | ~200 bytes | ~200K gas | 需要（per-circuit） |
| PLONK | ~400 bytes | ~300K gas | 通用（一次） |
| STARK | ~100 KB | ~500K gas | 不需要 ✅ |

STARK 的优势在于无需可信设置（量子安全），但证明更大，链上验证成本更高。

## 面试痛点与核心逻辑

**Q: ZK-Rollup vs Optimistic Rollup 的核心差异？**
- 验证方式: ZK = 密码学证明（数学保证），OP = 经济学惩罚（博弈论）
- 提款时间: ZK = 几分钟（证明生成后立即确认），OP = 7 天
- 成本: ZK = 固定证明成本（需要足够的交易量摊销），OP = 无证明成本
- 兼容性: ZK 更难实现完整 EVM 兼容

**Q: 为什么 zkSync 是 Type-4 而非 Type-2？**
- Type-4 放弃字节码兼容，换取更高效的证明生成
- zkSync 使用自定义的 ZK 友好指令集（编译时优化）
- 代价是：不能直接使用编译后的 EVM 字节码，需要重新编译

**Q: 证明系统的选择（Groth16 vs PLONK vs STARK）？**
- Groth16: 最小的证明大小 + 最低验证成本，但需要可信设置（per-circuit）
- PLONK: 通用可信设置（一次，可复用），证明稍大
- STARK: 不需要可信设置（量子安全），但证明更大（~100KB vs ~200B）

**核心逻辑**：ZK-Rollup = "基于数学而非信任"——用密码学证明替代经济博弈，实现即时最终确认和更高安全性，代价是证明系统开发和计算的复杂度。

## 参考资料

- [zkSync Era 文档](https://docs.zksync.io/) — zkSync Era ZK Rollup 技术文档
- [StarkNet 文档](https://docs.starknet.io/) — StarkWare ZK Rollup 平台
- [Scroll 文档](https://docs.scroll.io/) — zkEVM 兼容的 ZK Rollup
- [Polygon zkEVM 文档](https://docs.polygon.technology/zkEVM/) — Polygon zkEVM 开发者文档
- [Taiko: Based Rollup](https://docs.taiko.xyz/) — 去中心化 ZK Rollup 方案
- [Vitalik: ZK-Rollup 综述](https://vitalik.eth.limo/general/2021/01/05/rollup.html) — 以太坊 Rollup 技术总览
