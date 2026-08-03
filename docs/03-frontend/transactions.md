# 交易与签名：send、wait、replace、cancel、simulate

## 背景与痛点

以太坊的交易生命周期是 Web3 前端最复杂的异步流程之一。在前端发送一笔交易，涉及至少 6 个状态：

```
构造交易 → 用户签名 → 提交到 mempool → 等待打包 → 等待确认 → 等待最终性
```

每个阶段都有可能失败，且失败的表现各不相同：
- **签名被拒绝**：用户在 MetaMask 点了"拒绝"（错误码 4001）
- **交易被抛弃**：Gas 太低，mempool 长时间不打包
- **交易被替换**：用户加速（speed up）实际发了新 nonce 的交易，原 hash 无效
- **交易 revert**：打包了但执行失败（gas 照扣！）
- **链重组**：已确认的交易因分叉被回滚

这些痛点对开发者意味着：简单的 `await tx.wait()` 只覆盖 happy path。生产级 dApp 需要处理加速、取消、替换、nonce 管理、gas 估计失败、模拟失败、网络切换等边界情况。viem 和 wagmi 提供了比 ethers 更精细的控制，但理解交易生命周期的底层机制才是关键。

## 交易生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> Constructing: 📝 构造交易参数
    
    Constructing --> Simulating: 🔍 simulateContract 预检
    Simulating --> Ready: ✅ 模拟成功
    Simulating --> SimFailed: ❌ 模拟失败
    
    Ready --> Signing: ✍️ 用户确认 (钱包弹窗)
    Signing --> Signed: 🔐 签名完成
    Signing --> Rejected: 🚫 用户拒绝 (code 4001)
    
    Signed --> Pending: 📡 提交到 Mempool
    
    state Pending {
        [*] --> Waiting
        Waiting --> Stuck: Gas 太低
        Stuck --> Speeding: ⏩ 发送加速交易
        Speeding --> Waiting
    }
    
    Pending --> Mined: ⛏️ 交易被打包
    Mined --> Confirmed: ✅ 满足确认数
    Mined --> Reverted: 💥 status=0 (revert)
    
    Confirmed --> Finalized: 🔒 达到最终性
    
    Rejected --> [*]
    SimFailed --> [*]
    Finalized --> [*]
    Reverted --> [*]
```

> 📖 **状态机解读**：交易的完整生命周期 = 7 大阶段。**核心困难点**：(1) Stuck → Speed Up 是 nonce 替换机制；(2) Revert 不等于退款——Gas 照扣；(3) 签名拒绝（4001）是最常见但最容易被忽略的错误。理解这个状态机是写出健壮 dApp 的前提。

## 核心模块

### 1. 交易构造与签名

```typescript
import { createWalletClient, http, parseEther, parseGwei } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { mainnet } from "viem/chains";

const account = privateKeyToAccount(privateKey);
const client = createWalletClient({ account, chain: mainnet, transport: http() });

// 最简单的转账
const hash = await client.sendTransaction({
  to: "0x...",
  value: parseEther("0.1"),
});

// 完整的交易参数
const tx = await client.sendTransaction({
  to: "0x...",
  value: parseEther("0.1"),
  // Gas 参数（可选，viem 自动估算）
  gas: 21000n,                    // 简单 ETH 转账固定 21000
  maxFeePerGas: parseGwei("30"),  // EIP-1559
  maxPriorityFeePerGas: parseGwei("2"),
  // Nonce（可选，viem 自动获取）
  nonce: 5,
  // Data（合约交互）
  data: "0x...",
  // 链 ID（可选，从 client 的 chain 获取）
  chainId: 1,
});
```

### 2. 等待确认与处理状态

```typescript
import { createPublicClient, http } from "viem";

const publicClient = createPublicClient({ chain: mainnet, transport: http() });

async function sendAndWait() {
  // 1. 发送交易
  const hash = await walletClient.sendTransaction({
    to: "0x...",
    value: parseEther("0.1"),
  });
  console.log("Submitted:", hash);

  // 2. 等待交易被 mempool 接收
  // (sendTransaction 内部已确保)

  // 3. 等待打包确认（viem 推荐方式）
  const receipt = await publicClient.waitForTransactionReceipt({
    hash,
    confirmations: 2,   // 等待 2 个区块确认
    timeout: 60_000,     // 60 秒超时
  });

  if (receipt.status === "success") {
    console.log("✅ Confirmed in block", receipt.blockNumber);
    console.log("Gas used:", receipt.gasUsed);
    console.log("Effective gas price:", receipt.effectiveGasPrice);
  } else {
    console.log("❌ Reverted — gas was still spent");
    // 获取 revert 原因
    const reason = await publicClient.call({
      to: receipt.to!,  // 合约地址
      data: tx.input,   // 原始 calldata
    });
    // call 会 revert 并返回错误消息
  }
}
```

### 3. 加速（Speed Up）与取消（Cancel）

```typescript
// 加速交易：发送相同 nonce + 更高 gas 的新交易
async function speedUp(originalHash: `0x${string}`, multiplier: number = 1.5) {
  // 1. 获取原始交易详情
  const tx = await publicClient.getTransaction({ hash: originalHash });

  // 2. 构造加速交易（相同 nonce，更高 maxFeePerGas）
  const speedUpHash = await walletClient.sendTransaction({
    to: tx.to!,
    value: tx.value,
    data: tx.input,
    nonce: tx.nonce,                                  // 相同 nonce
    maxFeePerGas: (tx.maxFeePerGas! * 150n) / 100n,  // +50%
    maxPriorityFeePerGas: (tx.maxPriorityFeePerGas! * 150n) / 100n,
  });

  console.log("Speed up tx:", speedUpHash);
  // 只有一笔会成功——矿工选 gas 更高的
}

// 取消交易：发送 0 ETH 给自己，相同 nonce
async function cancel(originalHash: `0x${string}`) {
  const tx = await publicClient.getTransaction({ hash: originalHash });

  const cancelHash = await walletClient.sendTransaction({
    to: account.address,  // 转账给自己
    value: 0n,
    nonce: tx.nonce,                                // 相同 nonce
    maxFeePerGas: (tx.maxFeePerGas! * 200n) / 100n, // 至少 +100% 激励矿工
  });

  console.log("Cancel tx:", cancelHash);
}
```

### 4. 模拟交易（Simulate）

```typescript
import { simulateContract } from "viem/actions";

// 模拟合约交互（不花 gas）
async function previewTransaction() {
  // 方法1：用 simulateContract（推荐，结果精确）
  const { request, result } = await publicClient.simulateContract({
    address: uniswapRouter,
    abi: uniswapAbi,
    functionName: "swapExactTokensForTokens",
    args: [amountIn, amountOutMin, path, to, deadline],
    account: account.address,
  });

  console.log("Estimated gas:", request.gas);
  console.log("Swap result:", result); // 实际返回的 tokens

  // 方法2：用 eth_call（更底层）
  const callResult = await publicClient.call({
    account: account.address,
    to: uniswapRouter,
    data: encodedCalldata,
    value: parseEther("0.1"),
  });

  // eth_call 返回执行结果（Revert 也会体现在这里）
}
```

### 5. Nonce 管理与并发交易

```typescript
// Nonce 冲突是批量交易的常见坑
// ❌ 坏实践：连续发多笔交易
async function bad_batch() {
  // 第一笔 nonce = current (15)
  sendTransaction({ ... }); // nonce 15，pending
  // 第二笔 nonce = current (15) ← 还是 15！因为上一笔未确认
  sendTransaction({ ... }); // nonce 15，替换第一笔！

  // 用户损失第一笔交易 ❌
}

// ✅ 好实践：手动管理 nonce
async function good_batch() {
  const baseNonce = await publicClient.getTransactionCount({
    address: account.address,
    blockTag: "pending",  // 包含 mempool 中 pending 的交易
  });

  const txns = await Promise.all([
    walletClient.sendTransaction({
      to: addr1, value: parseEther("1"), nonce: baseNonce,
    }),
    walletClient.sendTransaction({
      to: addr2, value: parseEther("1"), nonce: baseNonce + 1,
    }),
    walletClient.sendTransaction({
      to: addr3, value: parseEther("1"), nonce: baseNonce + 2,
    }),
  ]);

  // 三笔交易有连续的 nonce：15, 16, 17
  // 但 nonce 15 未确认时，16/17 在 mempool 排队
  // ⚠️ 若 15 不被打包，16/17 也卡住
}
```

### 6. EIP-1559 交易（类型 2）

```typescript
// EIP-1559 交易结构
const eip1559Tx = {
  type: "eip1559" as const,
  to: "0x..." as `0x${string}`,
  value: parseEther("0.1"),
  maxFeePerGas: parseGwei("30"),          // 愿意支付的最高单价
  maxPriorityFeePerGas: parseGwei("2"),   // 给矿工的小费
  gas: 21000n,
  nonce: 5,
};

// 实际支付的 gas price = min(maxFeePerGas, baseFee + maxPriorityFeePerGas)
// baseFee 被 burn 掉，maxPriorityFeePerGas 给验证者
// 手续费 = gas * actualGasPrice

// 获取当前 gas 建议
const feeData = await publicClient.estimateFeesPerGas();
// → { maxFeePerGas, maxPriorityFeePerGas }
```

## 核心原理

### 以太坊交易状态机的 Gas 状态与 Nonce 锁定详解

每个状态都有对应的 Gas 状态和 Nonce 锁定情况，理解这些是写出健壮 dApp 的前提：

```mermaid
stateDiagram-v2
    [*] --> Idle: 空闲
    
    Idle --> Constructing: 📝 构造交易
    note right of Constructing: Gas: 未估算<br/>Nonce: 未锁定
    Constructing --> Simulating: 🔍 simulateContract
    
    Simulating --> Ready: ✅ 模拟成功
    note left of Ready: Gas: 已估算 (estimateGas)<br/>Nonce: 已预览 (pending tag)
    Simulating --> SimFailed: ❌ 模拟失败
    note left of SimFailed: Gas: 未消耗 (免费)<br/>失败原因: revert / out-of-gas /<br/>状态过期(如 permit 已用完)
    
    Ready --> Signing: ✍️ 用户签名
    Signing --> Signed: 🔐 签名完成
    note right of Signed: Gas: 已估算 + 用户额外 buffer<br/>Nonce: 从 pending tag 锁定具体值
    Signing --> Rejected: 🚫 用户拒绝
    note left of Rejected: Gas: 未消耗<br/>Nonce: 释放<br/>原因: code 4001 / 钱包锁定
    
    Signed --> Pending: 📡 提交到 Mempool
    note left of Pending: Gas: maxFeePerGas+maxPriority 锁定<br/>Nonce: 链上 pending 状态<br/>ETH: 锁定 maxFee × GasLimit
    
    state Pending {
        [*] --> Waiting: 排队中
        Waiting --> Stuck: Gas 太低
        note right of Stuck: 原因: baseFee 上涨/网络拥堵<br/>Nonce: 仍锁定 → 后续 tx 全卡<br/>ETH: 持续锁定中
        Stuck --> Speeding: ⏩ Speed Up
        note right of Speeding: 新 tx: 相同 nonce + 更高 gas<br/>ETH: 额外锁定 (更高 maxFee × GasLimit)
        Speeding --> Waiting: 重新排队
    }
    
    Pending --> Mined: ⛏️ 打包进块
    note left of Mined: Gas: baseFee 已 burn<br/>priorityFee 给验证者<br/>ETH: 解锁剩余 (maxFee - actual) 退款
    Mined --> Confirmed: ✅ N confirmations
    note right of Confirmed: Nonce: 已消耗 (此 nonce 不可再用)<br/>下一个 nonce 的 tx 可以执行
    Mined --> Reverted: 💥 status=0
    note left of Reverted: Gas: 照扣！(到 revert 点为止)<br/>未使用的 gas 退款<br/>Nonce: 已消耗 ← 关键！<br/>ETH: 只退未用的 gas，不退已用的
    
    Confirmed --> Finalized: 🔒 最终性
    note right of Finalized: L1: ~12.8 min (2 epochs)<br/>L2: ~7 天 (欺诈证明挑战期)<br/>Nonce: 永久消耗<br/>不可逆
    
    Rejected --> [*]
    SimFailed --> [*]
    Finalized --> [*]
    Reverted --> [*]
```

> 📖 **状态机解读**：每个状态标注了三个关键维度：(1) **Gas 状态**——哪些已锁定、哪些已消耗、退款机制；(2) **Nonce 锁定**——何时获取 nonce、何时释放、何时消耗；(3) **失败原因**——每种转换都可能失败，失败的原因和后果各不同。**核心陷阱**：Reverted 不等于退款——Nonce 已消耗，Gas 照扣，只退"未使用的 gas"部分。状态机底部四个终态都可以回到开始，但 Mined→Reverted 已经是不可逆的 Gas 成本。

### 以太坊交易的完整生命周期与状态机模型

交易的异步状态远比 "发送 → 确认" 复杂：

```mermaid
stateDiagram-v2
    [*] --> Constructing: 构造交易参数
    Constructing --> Simulating: simulateContract
    Simulating --> Ready: 模拟成功
    Simulating --> Failed: 模拟失败 (revert/out-of-gas)
    
    Ready --> Signing: 用户确认 (钱包弹窗)
    Signing --> Signed: 签名完成
    Signing --> Rejected: 用户拒绝 (code 4001)
    
    Signed --> Pending: 提交到 mempool
    Pending --> Stuck: Gas 太低，长期不打包
    Stuck --> Speeding: 发送加速交易 (相同 nonce, 更高 gas)
    Speeding --> Pending
    
    Pending --> Mined: 交易被打包
    Mined --> Confirmed: 满足确认数
    Mined --> Reverted: status = 0 (合约 reject)
    
    Confirmed --> Finalized: 达到最终性 (L1: ~12.8 min, L2: ~7 days 挑战期)
    
    Rejected --> [*]
    Failed --> [*]
    Finalized --> [*]
```

关键路径的底层机制：

**Stuck → Speed Up**：发送相同 nonce + 更高 `maxFeePerGas` 的新交易。矿工看到两笔交易后会优先打包 gas 更高的那笔。旧 hash 永久作废。注意：必须在旧交易打包前发送——一旦打包，nonce 已被消耗。

**Reverted**：`receipt.status === 0`。gas 照扣！Revert 不代表 refund。唯一的退费是未使用的 gas（`gasLimit - gasUsed`）。

### 交易加速（Speed Up）与取消（Cancel）的密码学原理

加速和取消交易都是**nonce 替换**的变体：

```
加速：发送相同 nonce、相同 to/value/data、更高 gas price 的交易
取消：发送相同 nonce、to=self、value=0、更高 gas price 的交易

两条交易共享相同的 nonce → 矿工只能选一条打包（nonce 唯一性约束）
矿工天然选择 gas price 更高的 → 加速/取消成功
```

为什么不能直接删除 pending 交易？因为交易一旦广播到 P2P 网络，无法撤回——你只能"覆盖"它。EVM 的 nonce 机制保证了同一发送者的交易必须按 nonce 顺序执行：如果 nonce=5 仍然 pending，nonce=6 及之后的交易都卡在 mempool。

### EIP-1559 的 fee burn 与经济模型

```mermaid
graph LR
    User[用户支付<br/>maxFeePerGas × gas] --> Base[baseFee<br/>协议基础费]
    User --> Priority[maxPriorityFeePerGas<br/>矿工小费]
    
    Base --> Burn["🔥 Burn<br/>(ETH 永久销毁)"]
    Priority --> Validator["⛏️ 验证者<br/>(区块提议者)"]
    
    subgraph 退款
        Refund["退还给用户:<br/>maxFeePerGas - actualGasPrice"]
    end
    
    User -.->|若设置过高| Refund
    
    style Burn fill:#f87171,color:#000
    style Validator fill:#4ade80,color:#000
```

与 EIP-1559 之前的"拍卖模型"（gasPrice 是统一价格）相比：
1. **可预测性**：baseFee 由协议根据区块利用率自动调整（目标 50% 利用率）
2. **通缩压力**：baseFee 被 burn，ETH 总量减少（特别是高活跃度时期）
3. **MEV 阻力**：priorityFee 分离了"支付矿工"和"支付协议"两个维度

## 面试痛点与核心逻辑

### Q1: `sendTransaction` 返回的 hash 和 `waitForTransactionReceipt` 时间差的底层原因？

**核心逻辑**：`sendTransaction` 在客户端签名后通过 `eth_sendRawTransaction` 提交到 RPC node，RPC 返回交易 hash（此时交易仅在节点的 txpool 中）。`waitForTransactionReceipt` 轮询 `eth_getTransactionReceipt` 直到 receipt 不为 null——这意味着交易被矿工打包进区块。时间差 = 节点广播延迟 + mempool 排队 + 下一个块打包时间（12 秒以太坊，2 秒 L2）。L2 可能快至 200ms（Optimism）。

### Q2: 为什么 `call`（eth_call）可以免费模拟而 `sendTransaction` 要付 gas？

**核心逻辑**：`eth_call` 是 read-only 操作——节点在本地 EVM 执行交易代码但不修改状态，不需要共识。任何节点都可以独立完成且不产生链上变更，因此免费。`sendTransaction` 提交到 mempool 并需要所有节点复制执行结果，状态更改需要持久化到各节点的数据库，占用全网的存储和带宽——因此需要 gas 作为反垃圾机制。

### Q3: 交易 revert 和 out-of-gas 的区别？

**核心逻辑**：Revert（status=0）是合约逻辑主动拒绝——如 `require(msg.sender == owner)` 不满足，或 `transfer` 的余额不足（ERC20 规范 revert）。Out-of-gas 是 EVM 层终止——gas limit 不足以完成执行。区别：revert 消耗的 gas 较少（执行到 revert 语句为止），out-of-gas 消耗全部 gas limit。链上通过 `receipt.status` 都是 0，用 `eth_call` 可以区分（out-of-gas 返回空 data，revert 返回 ABI 编码的 reason）。

### Q4: "挂起交易"（Stuck Transaction）怎么处理？

**核心逻辑**：Stuck 交易 = gas price 太低，长时间不被矿工打包。解决方案：(1) Speed Up：发相同 nonce + 更高 gas 的新交易替换旧交易（旧 hash 作废）；(2) Cancel：发相同 nonce + 更高 gas + 0 ETH 给自己的交易（MetaMask 的"取消"按钮就是这个原理）；(3) 非标准 nonce 方案：如果 nonce 5 卡住而 nonce 4 未使用，可以发 nonce 4 的交易来"填补缺口"（需手动设置 nonce）。

### Q5: EIP-1559 中 `maxFeePerGas` 和 `maxPriorityFeePerGas` 的实际计算？

**核心逻辑**：

```typescript
const actualGasPrice = Math.min(
  maxFeePerGas,                          // 用户愿意支付的最高价
  baseFeePerGas + maxPriorityFeePerGas    // 协议基础费 + 矿工小费
);
// 用户退款：maxFeePerGas - actualGasPrice（如果设置过高）
// Base fee 被 burn 掉（EIP-1559 通缩机制）
// Priority fee 给验证者（区块提议者）
```

设置 `maxFeePerGas` 过高不会多付（有退款机制），但会锁定更多 ETH 在 gas 中直到交易确认。`maxPriorityFeePerGas` 越高，矿工越优先打包（排序在 mempool 前面）。

### 🔥🔥🔥🔥🔥 Q6: 以太坊交易从签名到确认的完整生命周期？每个阶段可能失败的原因？

**核心逻辑**：交易的完整生命周期包含 7 个阶段，每个阶段有独立的失败模式：

```
构造交易 → 模拟预检 → 用户签名 → 提交 Mempool → 等待打包 → 等待确认 → 达到最终性
  ↓              ↓          ↓           ↓            ↓           ↓           ↓
参数错误     revert/      拒绝签名    Gas太低     链重组        revert     分叉回滚
            out-of-gas    (4001)     被替换                    (status=0)
```

各阶段详解：

| 阶段 | 操作 | 可能失败原因 | 失败后果 | 应对策略 |
|------|------|-------------|---------|---------|
| 1. 构造交易 | 组装 `to`、`value`、`data`、`gas` | 参数格式错误、地址校验失败、`value` 超出余额 | 本地报错（不消耗 Gas） | 本地输入校验 + `parseEther`/`parseUnits` 格式化 |
| 2. 模拟预检 | `simulateContract` / `eth_call` | 合约逻辑 revert、`gasLimit` 不足、状态依赖过期 | 模拟失败（免费） | 先 simulate 再 send，viem 的 `simulateContract` |
| 3. 用户签名 | MetaMask 弹窗 → 用户确认 | **用户点击"拒绝"**（最频繁！错误码 4001）、钱包锁定 | 签名未完成 | 捕获 `UserRejectedRequestError`，友好提示 |
| 4. 提交 Mempool | `eth_sendRawTransaction` 广播 | RPC 节点不可用、nonce 冲突（已有 pending tx 同 nonce） | 交易未被广播 | 多 RPC fallback、nonce 管理 |
| 5. 等待打包 | 矿工从 mempool 选择交易 | **Gas 太低长期 pending**、被 MEV 抢跑、nonce 缺口导致后续 tx 全部卡住 | 交易 stuck | Speed up（加 gas 替换）/ Cancel（0 ETH 给自己） |
| 6. 等待确认 | 监控 `eth_getTransactionReceipt` | **链重组**（区块被孤立）、交易被替代（相同 nonce 更高 gas 的新 tx 被打包） | 原 tx hash 作废 | 等待足够确认数（L1: 2-6 blocks, L2: 1 block） |
| 7. 达到最终性 | 区块深度足够 | **长程攻击**（PoW）、**分叉回滚**（极罕见） | 已确认交易被撤销 | 根据场景确定确认数：小额 2 blocks，大额 12+ blocks |

> 📖 **关键洞察**：阶段 3（用户拒绝签名）占 dApp 交易失败场景的 80%+，但很多开发者只处理了链上 revert（阶段 6），完全忽略了签名拒绝。生产级 dApp 应该在每个阶段都设置合理的超时、重试和用户提示。

### 🔥🔥🔥🔥 Q7: 交易被卡住（stuck）的三种解决方案：speed up、cancel、replace 的底层 nonce 原理？

**核心逻辑**：三种方案共享同一个底层机制——**nonce 替换（nonce replacement）**。EVM 强制每个发送者的交易按 nonce 顺序执行，且每个 nonce 值只能使用一次。因此，发送一笔新交易覆盖旧交易的 nonce，矿工只能打包其中一笔（更高 gas 的那笔）：

```mermaid
graph TD
    subgraph Problem["问题：nonce=5 交易 stuck"]
        TX5_old["TX #5: swap ETH→USDC<br/>gasPrice = 20 gwei<br/>状态: pending 30分钟"]
    end
    
    subgraph SpeedUp["方案1: Speed Up（加速）"]
        TX5_new1["TX #5': swap ETH→USDC<br/>gasPrice = 40 gwei (+100%)<br/>相同 nonce/to/data<br/>矿工选择 gas 更高的"]
    end
    
    subgraph Cancel["方案2: Cancel（取消）"]
        TX5_new2["TX #5'': 0 ETH → 自己<br/>gasPrice = 50 gwei (+150%)<br/>相同 nonce，to=self, value=0<br/>矿工打包此笔 → 原交易被覆盖"]
    end
    
    subgraph Replace["方案3: Replace（替换）"]
        TX5_new3["TX #5''': swap ETH→DAI<br/>gasPrice = 40 gwei (+100%)<br/>相同 nonce，不同 to/data<br/>新的业务逻辑替代旧交易"]
    end
    
    TX5_old --> SpeedUp
    TX5_old --> Cancel
    TX5_old --> Replace
    
    SpeedUp --> Result1["结果: 原 swap 执行<br/>✅ gas 更高 → 优先打包"]
    Cancel --> Result2["结果: 0 ETH 转账被打包<br/>✅ 原交易永久作废<br/>❌ 仍支付 gas"]
    Replace --> Result3["结果: 新 swap 执行<br/>✅ 改变业务目标"]
    
    style TX5_old fill:#f87171,color:#000
    style SpeedUp fill:#fbbf24,color:#000
    style Cancel fill:#f59e0b,color:#000
    style Replace fill:#60a5fa,color:#000
    style Result1 fill:#4ade80,color:#000
    style Result2 fill:#4ade80,color:#000
    style Result3 fill:#4ade80,color:#000
```

> 📖 **流程图解读**：三种方案的共同点是发送相同 nonce + 更高 gas price 的新交易。区别在于"替换后的交易内容"——Speed Up 保持原内容（更快执行同操作），Cancel 改为空转账（放弃操作），Replace 改为新内容（改变目标）。

**临界时间窗口**：

| 方案 | gas price 要求 | 失效条件 | 适用场景 |
|------|---------------|---------|---------|
| Speed Up | 至少 +10%（节点要求） | 原交易已被打包（nonce 消耗） | 交易 pending 太久 |
| Cancel | 至少 +100%（强烈激励矿工） | 同上 | 不想执行该操作（如价格已变） |
| Replace | 至少 +10% | 同上 | 更新交易参数（slipage/amount） |

**Nonce 缺口的连锁效应**：如果 nonce=5 卡住且 nonce=6,7,8 已发送，三笔都卡住——必须先解决 nonce=5。解决方法：(1) Speed up/Cancel nonce=5，或(2) 如果 nonce=4 未使用，可以发一笔"填充交易"（dummy tx with nonce=4），但这种情况极少见。

**面试深度**：面试官可能追问"MetaMask 的 Speed Up 和 Cancel 按钮的实际实现？"——MetaMask 通过 `eth_getTransactionByHash` 获取原交易参数，自动构造替换交易：Speed Up = 相同参数 + gas 提升 10%；Cancel = `to: senderAddress, value: 0` + gas 提升（通常至少 +10%，但 UI 可能要求更多）。然后在后台调用 `walletClient.sendTransaction` 发送替换交易。

## 参考资料

- [Ethereum Transactions](https://ethereum.org/en/developers/docs/transactions/) — 以太坊官方交易文档（结构、Gas、生命周期）
- [EIP-1559: Fee Market Change](https://eips.ethereum.org/EIPS/eip-1559) — 动态 Gas 费用机制提案
- [viem Transaction Actions](https://viem.sh/docs/actions/wallet/sendTransaction) — viem `sendTransaction` / `writeContract` API 参考
- [ethers.js Transactions Guide](https://docs.ethers.org/v6/api/providers/) — ethers v6 交易发送与事件监听
- [MetaMask Transaction Parameters](https://docs.metamask.io/wallet/reference/eth_sendtransaction/) — `eth_sendTransaction` 参数说明
- [EIP-2718: Typed Transaction Envelope](https://eips.ethereum.org/EIPS/eip-2718) — 类型化交易信封标准（EIP-1559、EIP-2930 等）
- [Flashbots Documentation](https://docs.flashbots.net/) — 防抢跑交易的 Flashbots Protect 服务
