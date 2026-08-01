# EVM 原理：栈机、内存、存储、Opcode、预编译合约

## 背景与痛点

以太坊虚拟机（EVM）是以太坊网络的"世界计算机"运行时。与 JVM 或 WASM 这类通用 VM 不同，EVM 是一个**准图灵完备、基于栈、受 Gas 约束**的确定性执行环境。

早期智能合约开发者面临的核心痛点：
- **Gas 不可预测**：同样的逻辑，不同实现方式 Gas 差异可差 10 倍以上。不理解 EVM 存储模型就无法写出 Gas 高效的合约。
- **"重入攻击"等漏洞** 根因在 EVM 的同步执行模型——外部调用期间状态尚未更新。
- **跨链互操作困难**：每条链的 EVM 兼容程度不同（opcode 支持差异、预编译合约版本差异）。
- **调试手段匮乏**：链上合约是字节码，不像普通程序有 GDB/断点。理解 opcode 是逆向和安全审计的基础。

掌握 EVM 原理后你能精确估算函数调用成本、识别潜在漏洞、理解为什么 `SSTORE` 比 `SLOAD` 贵 10 倍、看懂以太坊 EIP 升级（如 EIP-1559 的 BASEFEE opcode、EIP-4844 的 BLOBHASH）背后的设计动机。

## 核心模块

### 1. EVM 体系结构（栈机）

EVM 是一个**基于栈的虚拟机**，与 x86 这种寄存器机不同：

```
┌──────────────────────────────────┐
│         EVM 执行上下文            │
├──────────┬──────────┬────────────┤
│  Stack   │  Memory  │  Storage   │
│ (LIFO)   │ (byte[]) │ (key→val)  │
│ 1024深   │ 易失     │ 持久       │
├──────────┴──────────┴────────────┤
│  Program Counter  │  Gas Left    │
└──────────────────────────────────┘
```

- **Stack**：最大深度 1024，每个元素 256 位。所有运算（ADD、MUL、SHA3）都在栈顶操作。
- **Memory**：字节寻址的易失内存，按 32 字节字扩展（扩展成本平方级增长）。
- **Storage**：持久化键值存储（256 位→256 位），写入成本极高。
- **Calldata / Returndata**：只读的输入/输出缓冲区。

```solidity
// 栈操作在 Yul 中的直观演示
assembly {
    let x := 3        // PUSH1 0x03
    let y := 5        // PUSH1 0x05
    let z := add(x, y) // ADD: pop x, pop y, push result
    // 栈深度消耗 = 每次 push +1, pop -1
}
```

### 2. Storage 的 Gas 模型

Storage 是 EVM 中最昂贵的操作：

| 操作 | Gas 成本 | 说明 |
|------|---------|------|
| SSTORE（零→非零） | 20,000 | 最贵的操作之一 |
| SSTORE（非零→非零） | 5,000 | 修改已有值 |
| SSTORE（非零→零） | 5,000 + 退款 15,000 | "清理"存储可获退款 |
| SLOAD（热） | 100 | 同一交易中已读过的槽位 |
| SLOAD（冷） | 2,100 | 首次读取的槽位 |

```solidity
// Gas 优化：批量读写 vs 逐个读写
contract GasCompare {
    // ❌ 逐个读取——每个 SLOAD 2100 gas
    function badRead(uint256[] calldata ids) external view returns (uint256[] memory) {
        uint256[] memory results = new uint256[](ids.length);
        for (uint256 i = 0; i < ids.length; i++) {
            results[i] = storageData[ids[i]]; // 每次 SLOAD
        }
        return results;
    }

    // ✅ 批量读取——利用 SLOAD 热缓存（100 gas/次）
    // 但注意：同一笔交易中多次读取同一槽位才享热缓存
    mapping(uint256 => uint256) public storageData;
}
```

### 3. 核心 Opcodes 分类

```solidity
// 算术运算
// ADD(0x01), MUL(0x02), SUB(0x03), DIV(0x04), SDIV(0x05), MOD(0x06), SMOD(0x07)
// ADDMOD(0x08), MULMOD(0x09), EXP(0x0A)

// 栈/内存/存储
// POP(0x50), MLOAD(0x51), MSTORE(0x52), MSTORE8(0x53)
// SLOAD(0x54), SSTORE(0x55)

// 控制流
// JUMP(0x56), JUMPI(0x57), PC(0x58), JUMPDEST(0x5B)

// 环境信息
// ADDRESS(0x30), BALANCE(0x31), ORIGIN(0x32), CALLER(0x33), CALLVALUE(0x34)
// CALLDATALOAD(0x35), CALLDATASIZE(0x36), CALLDATACOPY(0x37)

// 外部调用
// CALL(0xF1), STATICCALL(0xFA), DELEGATECALL(0xF4), CREATE(0xF0), CREATE2(0xF5)

// 日志
// LOG0(0xA0) ~ LOG4(0xA4)
```

### 4. 预编译合约

预编译合约是硬编码在客户端（geth/reth）中的原生合约，地址 0x01-0x09：

```solidity
// ecrecover — 椭圆曲线签名恢复（地址 0x01）
function recoverSigner(bytes32 hash, uint8 v, bytes32 r, bytes32 s) public pure returns (address) {
    return ecrecover(hash, v, r, s);
}

// SHA2-256 — 地址 0x02
// RIPEMD-160 — 地址 0x03
// identity（data copy）— 地址 0x04
// modexp（模幂运算）— 地址 0x05
// ecAdd/ecMul/ecPairing（BN254 椭圆曲线）— 地址 0x06/0x07/0x08
// blake2f — 地址 0x09
```

```solidity
// 用 assembly 直接调用预编译合约，比 Solidity 内置函数更灵活
function verifyBN254(
    bytes memory input,
    uint256[6] memory ecpairing
) internal view returns (bool) {
    uint256[1] memory out;
    assembly {
        if iszero(staticcall(gas(), 0x08, add(input, 0x20), mload(input), out, 0x20)) {
            revert(0, 0)
        }
    }
    return out[0] == 1;
}
```

### 5. Memory 扩展的平方成本

```solidity
// Gas 陷阱：大数组在内存中的分配成本呈平方增长
contract MemoryCost {
    // 分配 1KB → ~100 gas
    // 分配 10KB → ~10,000 gas
    // 分配 1MB  → ~100,000,000 gas（远超区块限制！）
    function expensiveCopy(bytes calldata data) external pure returns (bytes memory) {
        // 将 calldata 拷贝到 memory 的代价随长度平方增长
        return abi.decode(data, (bytes));
    }
}
```

## 核心原理

### EVM 栈机的指令执行周期

EVM 是一个**准图灵完备的栈式虚拟机**，其核心执行模型与寄存器机（如 x86）截然不同。理解其指令周期是掌握 Gas 优化和漏洞挖掘的基础。

**执行循环**（简化自 go-ethereum `core/vm/interpreter.go`）：

```
while pc < len(code):
    op = code[pc]
    gas -= gas_table[op]
    if gas < 0: revert (out of gas)
    
    switch op:
        case PUSH1..PUSH32: stack.push(code[pc+1:pc+n]); pc += n
        case ADD:           stack.push(stack.pop() + stack.pop())
        case SSTORE:        storage[stack.pop()] = stack.pop()
        case CALL:          execute_sub_context(...)
        ...
    pc++
```

每条 opcode 的 Gas 成本由黄皮书附录 H 定义，但实际成本是动态的。以 `SSTORE` 为例：

- **零→非零（fresh）**：20,000 gas — 需要创建新的存储条目
- **非零→非零（dirty）**：5,000 gas — 仅修改已有值（EIP-3529 后降低为 2,900 剩余 + 2,100 退款）
- **非零→零（clear）**：5,000 gas + 15,000 退款 — 释放存储空间

这里的"退款"不是实时减少 gas，而是在交易结束后从总 gas 中扣除（上限 = 总消耗的 1/5），这意味着 gas 仍然在交易期间被锁定。

### EVM 四层执行上下文与数据流

```mermaid
graph TD
    subgraph Execution["EVM 执行上下文"]
        PC[Program Counter] --> Code[合约字节码]
        Code --> Opcode[Opcode 译码器]
        Opcode --> Stack[Stack<br/>1024深 × 256位]
        Opcode --> Memory[Memory<br/>字节寻址·易失]
        Opcode --> Storage[Storage<br/>256→256映射·持久]
    end
    
    subgraph External["外部数据源"]
        Calldata[Calldata<br/>只读·输入]
        Returndata[Returndata<br/>只读·输出]
        Env[环境信息<br/>ADDRESS/CALLER/TIMESTAMP]
    end
    
    Calldata -->|CALLDATALOAD| Stack
    Stack -->|MSTORE| Memory
    Stack -->|SSTORE| Storage
    Storage -->|SLOAD| Stack
    Memory -->|MLOAD| Stack
    
    Stack -->|CALL/DELEGATECALL/STATICCALL| SubContext[子执行上下文]
    SubContext -->|RETURN/REVERT| Returndata
    Returndata -->|RETURNDATACOPY| Memory
    
    style Execution fill:#1a1a2e,color:#fff
    style External fill:#1a1a2e,color:#fff
```

关键约束：
- **Stack 深度限制**：最多 1024 个元素。历史上攻击者利用此限制进行"栈深度攻击"（将栈填满到 1021，使被调合约的 CALL 静默失败）。EIP-150 规定子调用最多消耗父调用的 63/64 gas，间接防止了栈溢出攻击。
- **Memory 平方扩展**：内存 gas 成本 = `3 × words² + 512 × words`（平方项！）。分配 1MB 内存需约 100M gas，远超区块 gas 限制。这意味着 EVM 天然抵抗内存炸弹攻击。
- **Storage 永不释放**：即使 `SSTORE` 清零退款，存储槽位仍然占据客户端的状态数据库空间。这是以太坊状态膨胀的根本原因。

### DELEGATECALL 的上下文保持机制

DELEGATECALL 的核心原理是**代码切换 + 上下文继承**——执行目标合约的代码，但所有状态引用（storage/balance/msg）都保持在调用合约的上下文中：

```
DELEGATECALL(target, args):
    ┌─────────────────────────────────────┐
    │ Caller's Context (保持不变):        │
    │   - msg.sender: 原始 sender         │
    │   - msg.value: 原始 value           │
    │   - storage: 调用合约的 storage     │
    │   - address(this): 调用合约地址     │
    ├─────────────────────────────────────┤
    │ Only code changes:                  │
    │   - code: target.address 的代码     │
    └─────────────────────────────────────┘
```

这一机制是代理模式的基石，但也带来存储布局的强约束——两个合约的 slot 0, 1, 2... 必须对应相同类型的变量，否则发生**存储槽位碰撞**（slot collision）。

## 面试痛点与核心逻辑

### Q1: DELEGATECALL 和 CALL 的本质区别？

**核心逻辑**：CALL 切换上下文——被调合约看到自己的 storage/balance/msg.sender。DELEGATECALL 保持调用方的上下文——被调合约的代码在**调用方的 storage** 中执行，这就是代理合约的基础。关键在于 `msg.sender` 和 `msg.value` 都不变，只有代码切换。陷阱：storage 布局必须一致，否则槽位错乱。

### Q2: 为什么 SSTORE 的 Gas 退款有上限？

**核心逻辑**：退款上限 = 交易总 Gas 消耗的 1/5。如果没有上限，矿工可能打包大量"清理 storage"的交易来套利（SSTORE 非零→零退款 15,000 而实际执行成本仅 5,000）。上限保证了退款激励不会扭曲区块打包的经济模型。

### Q3: `extcodesize` 检查为何不安全（构造函数绕过）？

**核心逻辑**：合约在构造阶段（constructor 执行期间）extcodesize 返回 0——代码尚未写入链上。这意味着在构造函数中进行外部调用时，被调合约如果使用 `isContract(address(this))` 检查，会错误地认为调用方是 EOA。这是闪电贷攻击中常见的绕过手段。

### Q4: EVM 的 1024 栈深度限制为何是安全隐患（现已修复）？

**核心逻辑**：历史上攻击者可以通过递归调用把栈深度推到 1021，使被调合约的 CALL 因栈溢出而静默返回 false 但不 revert。Solidity 的 `.send()` 和 `.transfer()` 曾依赖 CALL 失败 revert，而栈深度攻击能绕过。EIP-150 的 63/64 规则和 Solidity 0.8+ 不再推荐 transfer() 已缓解此问题。

### Q5: CREATE vs CREATE2 的区别与应用场景？

**核心逻辑**：CREATE 的合约地址 = `keccak256(rlp([sender, nonce]))`，地址不可预测。CREATE2 的地址 = `keccak256(0xff + sender + salt + keccak256(init_code))`，地址在部署前即可计算。应用：Uniswap V2 的 pair 地址可预测（降低路由成本）、Layer2 的反事实地址、Gnosis Safe 的确定性部署代理。注意：CREATE2 不能覆盖已有合约（地址冲突时回退）。

## 参考资料

- [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf) — Gavin Wood 撰写的以太坊形式化规范，EVM 的权威定义
- [evm.codes](https://www.evm.codes/) — EVM 操作码交互式参考手册，含 Gas 消耗和堆栈示意
- [Ethereum EVM Documentation](https://ethereum.org/en/developers/docs/evm/) — 官方 EVM 概述：栈、内存、存储、opcode
- [EIP-150: Gas Cost Changes for IO-heavy Operations](https://eips.ethereum.org/EIPS/eip-150) — 调整 EVM 操作 Gas 成本，防止 DoS 攻击
- [EIP-2929: Gas Cost Increases for State Access Opcodes](https://eips.ethereum.org/EIPS/eip-2929) — 提高状态访问操作码的 Gas 成本
- [EIP-3529: Reduction in Refunds](https://eips.ethereum.org/EIPS/eip-3529) — 降低 SSTORE 退款（从 15k 降至 4800）
- [EVM Deep Dives (noxx)](https://noxx.substack.com/) — EVM 底层机制的系列深度文章
