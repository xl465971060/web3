# 以太坊 Gas 机制深度解析：EIP-1559、Gas 估算、优化策略

## 背景：为什么需要 Gas？

以太坊是一个**图灵完备**的智能合约平台。图灵完备意味着理论上可以执行任意复杂的计算——这也带来了著名的**停机问题**：一段代码可能永远运行下去，耗尽所有网络资源。

在传统计算机上，操作系统通过时间片调度来防止死循环独占 CPU。但在去中心化网络中，没有中央调度器——**Gas 就是以太坊的"计量器 + 计价器"**。

Gas 机制解决的三个核心问题：

| 问题 | 没有 Gas 会怎样 | Gas 如何解决 |
|------|----------------|-------------|
| **无限循环攻击** | 恶意合约 `while(true){}` 让所有节点永远卡住 | 每条指令消耗 Gas，耗尽后交易回滚 |
| **状态膨胀** | 零成本写入存储，链上数据无限增长 | SSTORE 收费 20,000 gas，写入有真实经济成本 |
| **资源公平分配** | 矿工打包无优先级，网络拥堵时混乱 | Gas Price 竞价机制，高费用优先打包 |

一句话总结：**Gas 将计算资源转化为经济成本，用市场机制分配区块空间。**

---

## 核心模块

### 1. Gas 的基本单位：Gas、Gas Price、ETH

以太坊的 Gas 机制有三个核心概念，必须区分清楚：

```
交易费用 (ETH) = Gas Used × Gas Price
```

| 概念 | 含义 | 类比 |
|------|------|------|
| **Gas Used** | 交易实际消耗的计算量 | 汽车开了多少公里 |
| **Gas Price** | 每单位 Gas 付多少 ETH | 每公里油价 |
| **交易费用** | Gas Used × Gas Price | 总油费 |

```solidity
// 一笔 ETH 转账的费用计算
// Gas Used: 21,000 (固定值)
// Gas Price: 50 gwei (1 gwei = 10^-9 ETH)
// 费用 = 21,000 × 50 × 10^-9 = 0.00105 ETH
// 若 ETH = $3000，则费用 ≈ $3.15
```

各操作码的 Gas 成本（部分）：

| 操作 | Gas | 说明 |
|------|-----|------|
| `ADD` / `SUB` | 3 | 加减运算，极便宜 |
| `MUL` / `DIV` | 5 | 乘除运算 |
| `SLOAD` (热) | 100 | 读取已访问过的存储槽 |
| `SLOAD` (冷) | 2,100 | 首次读取存储槽 |
| `SSTORE` (零→非零) | 20,000 | 写入新值到存储，**最贵操作之一** |
| `SSTORE` (非零→非零) | 5,000 | 覆写已有值 |
| `SSTORE` (非零→零) | 5,000 + 退款 15,000 | 清零存储，可获得退款 |
| `CALL` | 2,100 (冷) / 100 (热) | 外部调用 |
| 基础交易 | 21,000 | ETH 转账固定开销 |
| `CALLDATALOAD` | 3 (每字节 16 gas) | 读取 calldata |

### 2. EIP-1559：伦敦升级后的 Gas 市场（重点）

2021 年 8 月的伦敦硬分叉引入了 EIP-1559，彻底改变了以太坊的费用机制。面试高频考点。

**之前的拍卖模型（Legacy）的痛点：**

```
用户 → 盲目出价 gasPrice → 矿工按出价排序 → 高波动、不可预测
```

- 用户无法知道"合理"价格，只能看 GasNow/Oracle 猜测
- 高峰期费用飙升 10 倍，低峰期没人知道该出多少
- 矿工可以人为制造高 Gas 交易拉高均价

**EIP-1559 后：动态基础费 + 小费双轨制**

```
交易费用 = Gas Used × (BaseFee + PriorityFee)
                      ↑          ↑
                   被销毁      给验证者
```

EIP-1559 引入三个参数：

```javascript
// EIP-1559 交易结构
const tx = {
  type: 2,                          // EIP-1559 交易类型
  maxFeePerGas: ethers.parseUnits("100", "gwei"),    // 愿意支付的最高单价
  maxPriorityFeePerGas: ethers.parseUnits("2", "gwei"), // 给验证者的小费
  gasLimit: 21000,                   // Gas 上限
  // 不再有 gasPrice 字段！
}

// 实际支付的 Gas Price：
// actualFee = min(maxFeePerGas, baseFee + maxPriorityFeePerGas)
// 验证者获得: maxPriorityFeePerGas
// 被销毁: actualFee - maxPriorityFeePerGas
```

**BaseFee 的动态调整机制：**

```
每个区块的 baseFee 根据上一区块的 gas 使用率自动调整：

目标: 50% 区块利用率（1500 万 / 3000 万 gas）
↑ 超过 50% → 下个区块 baseFee +12.5%
↓ 低于 50% → 下个区块 baseFee -12.5%
```

```javascript
// ethers.js 获取当前 baseFee
const { ethers } = require("ethers");
const provider = new ethers.JsonRpcProvider("https://eth.llamarpc.com");

async function getGasInfo() {
  const feeData = await provider.getFeeData();
  console.log("Base Fee:", ethers.formatUnits(feeData.gasPrice, "gwei"), "gwei");
  console.log("Max Priority Fee:", ethers.formatUnits(feeData.maxPriorityFeePerGas, "gwei"), "gwei");
}
```

**BaseFee 为什么被销毁（burn）？**

这是 EIP-1559 最巧妙的设计：
- 如果 baseFee 给验证者 → 验证者有动机发垃圾交易推高 baseFee 赚更多
- 销毁 baseFee → 验证者只能赚 priorityFee，没有动机操纵市场
- 同时 ETH 被销毁 → **通缩效应**（以太坊经济模型的核心）

### 3. Gas 估算：为什么 `eth_estimateGas` 可能不准？

```javascript
// ethers.js 估算 Gas
const estimatedGas = await contract.setValue.estimateGas(42);
console.log("Estimated:", estimatedGas.toString());

// 但实际消耗可能不同！原因：
// 1. 区块链状态变化（其他交易在你这笔之前执行）
// 2. 条件分支：if/else 不同路径 Gas 不同
// 3. 循环次数在运行时才确定
// 4. SSTORE 退款：估算是按最坏情况，实际可获退款
```

**常见 Gas 估算失败场景：**

```solidity
contract GasTrap {
    mapping(address => uint256) public balances;
    
    // ❌ 估算不准——循环次数取决于数组长度
    function batchTransfer(address[] calldata to, uint256 amount) external {
        for (uint256 i = 0; i < to.length; i++) {
            balances[to[i]] += amount; // 每次 SSTORE 可能 5000 或 20000
        }
    }
    
    // ✅ 硬编码上限，估算准确
    function batchTransferSafe(address[] calldata to, uint256 amount) external {
        require(to.length <= 50, "too many");
        for (uint256 i = 0; i < to.length; i++) {
            balances[to[i]] += amount;
        }
    }
}
```

### 4. Gas Limit vs Block Gas Limit

| 概念 | 含义 | 设置者 |
|------|------|--------|
| **Gas Limit** (交易级) | 单笔交易最多消耗的 Gas | 用户钱包 |
| **Block Gas Limit** (区块级) | 单个区块最多包含的 Gas 总量 | 协议 / 验证者投票 |

```
以太坊当前区块 Gas 限制：30,000,000 gas

一笔 ETH 转账：21,000 gas → 一个区块最多约 1,428 笔转账
一次 Uniswap swap：~150,000 gas → 一个区块最多约 200 笔 swap
一个复杂合约部署：~3,000,000 gas → 一个区块最多 10 个部署
```

设置 Gas Limit 的策略：

```javascript
// ❌ 设太小：交易失败，"out of gas"
const tx1 = await contract.complexOp({ gasLimit: 50000 });

// ❌ 设太大：虽然不会多付（未消耗的退回），但锁定了大量 ETH
const tx2 = await contract.simpleOp({ gasLimit: 1000000 });

// ✅ 正确做法：estimateGas + 20% buffer
const estimated = await contract.simpleOp.estimateGas();
const gasLimit = estimated * 120n / 100n; // +20% buffer
const tx3 = await contract.simpleOp({ gasLimit });
```

### 5. Gas 退款机制（EIP-3529 后）

退款不是实时减免，而是交易结束后统一结算：

```solidity
// Gas 退款的两大来源：
// 1. SSTORE 非零→零：退款 15,000（EIP-3529 后降为 4,800）
// 2. SELFDESTRUCT：退款 24,000

contract RefundExample {
    uint256 public value;
    
    function clearStorage() external {
        // 支出：SSTORE 非零→零 = 5,000 gas
        // 退款：15,000 gas（交易结束后返还）
        // 净成本 ≈ -10,000 gas（反而赚钱！）
        value = 0;
    }
}
```

**退款上限 = 交易总 Gas 消耗的 1/5**

这意味着即使有大量退款操作，也不能让交易"免费"甚至"赚钱"。

### 6. Gas 优化实战策略

```solidity
contract GasOptimization {
    // 策略 1: 用 calldata 代替 memory（只读参数）
    // memory: 需要将数据从 calldata 拷贝到内存
    // calldata: 直接从交易数据读取，零拷贝
    function cheapRead(string calldata input) external pure returns (bytes32) {
        return keccak256(bytes(input)); // calldata 直接哈希
    }
    // vs
    function expensiveRead(string memory input) external pure returns (bytes32) {
        return keccak256(bytes(input)); // 需先拷贝到 memory
    }
    
    // 策略 2: 缓存 SLOAD（避免重复读取存储）
    // ❌ 每次 2100 gas
    function badSum() external view returns (uint256) {
        return value1 + value2 + value1 + value2; // 4 次 SLOAD
    }
    // ✅ 只 2 次 SLOAD
    function goodSum() external view returns (uint256) {
        uint256 v1 = value1;
        uint256 v2 = value2;
        return v1 + v2 + v1 + v2;
    }
    
    // 策略 3: 用 unchecked 跳过溢出检查（Solidity 0.8+）
    function sum(uint256[] calldata arr) external pure returns (uint256) {
        uint256 total = 0;
        for (uint256 i = 0; i < arr.length; ) {
            unchecked {
                total += arr[i]; // 跳过 SafeMath 检查，省 gas
                i++;
            }
        }
        return total;
    }
    
    // 策略 4: 用位图打包 bool（1 个 slot 存 256 个 bool）
    mapping(address => uint256) private flags;
    
    function setFlag(address user, uint8 index) external {
        require(index < 256, "index overflow");
        flags[user] |= (1 << index); // 一个 SSTORE
    }
    // vs 每个 bool 单独存储 = 256 个 SSTORE（贵 256 倍）
}
```

### 7. Layer 2 的 Gas 差异

| 层级 | Gas 来源 | 费用水平 |
|------|---------|---------|
| **Ethereum L1** | 执行 + 共识 | 基准（高） |
| **Optimistic Rollup** (Arbitrum/Optimism) | L2 执行 + L1 calldata 发布 | L1 的 1/10 ~ 1/50 |
| **ZK Rollup** (zkSync/StarkNet) | L2 执行 + L1 有效性证明 | L1 的 1/100 ~ 1/500 |
| **Sidechain** (Polygon PoS) | 自有验证者集 | 极低（<$0.01） |

L2 的核心省钱逻辑：**把大量交易压缩成一份证明/数据，只往 L1 存一份**，Gas 费用被所有用户平摊。

---

## 核心原理：Gas 为什么被销毁而不是给矿工？

EIP-1559 的 baseFee 销毁机制是整个以太坊经济模型的基石：

**如果 baseFee 给验证者**：
1. 验证者可以零成本发送垃圾交易推高 baseFee
2. 其他用户被迫支付更高费用
3. 验证者赚取更高的 baseFee + priorityFee
4. 形成恶性循环

**销毁 baseFee 后**：
1. 验证者只赚 priorityFee，推高 baseFee 对他们没有经济激励
2. ETH 持续被销毁 → 通缩压力 → ETH 价值提升 → 所有持有者受益
3. 用户通过 priorityFee 竞争打包顺序，市场更透明

自 EIP-1559 实施以来，已销毁超过 430 万 ETH（价值超过 100 亿美元）。

---

## 面试痛点与核心逻辑

### Q1: EIP-1559 的 baseFee 为什么是 12.5% 的调整幅度？

**核心逻辑**：12.5%（即 1/8）是精心选择的工程常数。这个数值保证了：
- **快速响应**：连续 5 个满区块后 baseFee 翻倍（1.125^5 ≈ 1.8），10 个后翻 3 倍
- **可预测性**：用户知道最多涨 12.5%/区块，不会出价严重偏离
- **平稳回落**：空区块连续 10 个才能把 baseFee 降到 1/4

如果比例太高（如 50%），baseFee 会剧烈震荡；太低（如 1%），无法快速响应需求变化。

### Q2: 为什么 Gas Limit 设太小会失败，设太大浪费不明显？

**核心逻辑**：gasLimit 只是上限，不是实际消费。未用完的 Gas 会全额退还。但设太大有两个代价：
1. 锁定的 ETH = gasLimit × maxFeePerGas 必须在交易期间冻结在钱包里
2. 如果这个值超过你的余额，交易直接失败

所以正确做法是 estimateGas × 1.2 即可。

### Q3: SSTORE 清零为什么有退款？

**核心逻辑**：EVM 鼓励释放状态空间。一个存储槽位从非零变为零意味着这个 slot 不再占用全节点的磁盘空间。退款是对"清理状态"的经济激励。但 EIP-3529 将退款从 15,000 降到 4,800，因为过高的退款会导致"gas token"套利——在低峰期大量写入，高峰期清零赚退款。

### Q4: 合约钱包（ERC-4337）如何处理 Gas？

**核心逻辑**：传统模型下 EOA 支付 Gas。但 ERC-4337 中合约钱包（无 EOA）通过以下方式解决：
- **Paymaster**：第三方赞助 Gas 费（如 dApp 代付用户费用）
- **ERC-20 支付 Gas**：用户用 USDC 支付 Gas，Paymaster 在后端换成 ETH
- **UserOperation** 替代传统交易，由 Bundler 打包提交，Gas 费从 EntryPoint 合约的存款中扣除

### Q5: 估算 Gas 的 `eth_estimateGas` 为什么在生产环境不可靠？

**核心逻辑**：`eth_estimateGas` 是一个**静态模拟**——它在当前链状态下执行交易但不提交。问题在于：
- 你的交易被打包时，链状态可能已改变（其他交易先执行）
- 条件分支（if 合约状态 == X）在模拟时和执行时可能不同
- SSTORE 的"冷/热"状态取决于同一区块中的前置交易

正确做法：估算后 × 1.2 buffer，并在合约层面限制循环上限。

---

## 参考资料

- [EIP-1559: Fee Market Change](https://eips.ethereum.org/EIPS/eip-1559) — 以太坊 Gas 费用机制改革提案，引入 baseFee + priorityFee
- [EIP-3529: Reduction in Refunds](https://eips.ethereum.org/EIPS/eip-3529) — 降低 Gas 退款，防御 Gas Token 套利
- [Ethereum Gas Documentation](https://ethereum.org/en/developers/docs/gas/) — 官方 Gas 文档
- [evm.codes](https://www.evm.codes/) — EVM 操作码 Gas 消耗交互式参考
- [Ultrasound.money](https://ultrasound.money/) — ETH 燃烧实时数据
- [ERC-4337: Account Abstraction](https://eips.ethereum.org/EIPS/eip-4337) — 账户抽象提案，含 Gas 支付机制
- [Etherscan Gas Tracker](https://etherscan.io/gastracker) — 实时 Gas 价格追踪
