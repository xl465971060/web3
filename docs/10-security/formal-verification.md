# 形式化验证

## 技术背景

测试只能证明 Bug 的**存在**，不能证明 Bug 的**不存在**。「我测了 10000 个输入都没问题」≠「对所有输入都没问题」。对于管理数十亿美元资产的合约（如 Uniswap V4、MakerDAO），「大概率没问题」是不够的——需要**数学上严格证明**合约的正确性。

**形式化验证（Formal Verification）** 用数学方法证明：对于所有可能的输入和状态，合约的行为都符合规范。它在硬件设计（Intel/AMD CPU）和安全关键系统（飞行控制、医疗设备）中被广泛应用，2020 年代逐步进入智能合约领域。

Certora、Move Prover（Aptos/Sui）、Solvency（Solidity SMT Checker）是 Web3 领域的形式化验证工具。

## 解决的痛点

| 痛点 | 传统测试 | 形式化验证 |
|------|---------|-----------|
| 覆盖范围 | 有限输入 | 所有可能输入 |
| 边界情况 | 手动枚举 | 自动探索所有 |
| 安全保证 | 概率性 | 确定性（数学证明） |
| 回退测试 | 需维护 | 规则一劳永逸 |

## 模块与 Demo

### 1. Certora Prover

Certora 是当前 Solidity 最主流的形式化验证工具（Uniswap、Aave、MakerDAO 都在用），使用 **CVL（Certora Verification Language）** 编写规则。

```solidity
// contracts/Bank.sol — 被验证的合约
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Bank {
    mapping(address => uint256) public balances;
    uint256 public totalDeposits;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
        totalDeposits += msg.value;
    }

    function withdraw(uint256 amount) external {
        require(balances[msg.sender] >= amount, "insufficient");
        balances[msg.sender] -= amount;
        totalDeposits -= amount;
        payable(msg.sender).transfer(amount);
    }
}
```

```solidity
// certora/specs/Bank.spec — CVL 规则
/*
 * 规则 1: 存款后，用户余额增加
 */
rule depositIncreasesBalance(env e, uint256 amount) {
    uint256 balanceBefore = balances(e.msg.sender);

    require e.msg.value == amount;
    deposit(e);

    uint256 balanceAfter = balances(e.msg.sender);
    assert balanceAfter == balanceBefore + amount,
        "deposit should increase balance by amount";
}

/*
 * 规则 2: 总存款等于所有已知用户余额之和（不变式）
 * 不能完全验证（因为不能枚举所有地址），但可以验证已知用户
 */
invariant totalDepositsMatchesBalances(address a, address b)
    balances(a) + balances(b) + balanceOfContract() >= totalDeposits()
{
    preserved {
        // Certora 检查 deposit/withdraw 是否保护此不变式
        preserve deposit(env e) with (env e) {
            require e.msg.sender != a && e.msg.sender != b;
            // 如果 depositor 是 a 或 b，余额也正确更新
        }
        preserve withdraw(uint256 amount, env e) with (env e) {
            require e.msg.sender != a && e.msg.sender != b;
        }
    }
}

/*
 * 规则 3: 永远不能让合约破产（余额不足）
 */
invariant solvency()
    totalDeposits() <= nativeBalOf(currentContract)
{
    preserved {
        preserve deposit(env e) with (env e);
        preserve withdraw(uint256 amount, env e) with (env e);
    }
}
```

```bash
# 运行 Certora Prover
certoraRun contracts/Bank.sol \\
  --verify Bank:certora/specs/Bank.spec \\
  --solc solc8.20 \\
  --msg "Bank: basic invariants"
```

### 2. Solidity SMTChecker（内置）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @custom:smtchecker abstract-contracts
contract SMTVerified {
    /// @notice 用 SMTChecker 验证溢出安全性
    /// @dev 编译时添加 --model-checker-targets "underflow,overflow"
    function safeTransfer(
        address from,
        address to,
        uint256 amount
    ) public pure returns (uint256) {
        // SMTChecker 会自动验证：
        // 1. amount <= 某值（不会下溢）
        // 2. amount + 某值不会上溢
        unchecked {
            // 注意：unchecked 块内的溢出不会被 SMTChecker 报告
            // 这是有意行为
        }
        return amount;
    }

    /// @notice 用 require 提供 SMTChecker 约束
    function division(uint256 a, uint256 b) public pure returns (uint256) {
        require(b > 0, "division by zero"); // SMTChecker 利用此约束
        return a / b;
    }

    /// @notice 使用 assert 声明不变量
    function increment(uint256 x) public pure returns (uint256) {
        assert(x < type(uint256).max); // 验证不会溢出
        return x + 1;
    }
}
```

```bash
# 编译时启用 SMTChecker
solc --model-checker-engine all \\
     --model-checker-targets "underflow,overflow,assert" \\
     contracts/SMTVerified.sol
```

```js
// hardhat.config.js — Hardhat 内置 SMTChecker
module.exports = {
  solidity: {
    version: "0.8.20",
    settings: {
      modelChecker: {
        engine: "chc",      // CHC 引擎 (更强大)
        targets: ["underflow", "overflow", "assert"],
        timeout: 20000,
      },
    },
  },
}
```

### 3. Move Prover（Aptos/Sui）

Move 语言设计时就内置了形式化验证支持，`spec` 块定义规范，Prover 自动验证。

```rust
// sources/bank.move
module my_addr::bank {
    use std::signer;

    struct Bank has key {
        balance: u64,
    }

    /// 存款
    public fun deposit(account: &signer, amount: u64) acquires Bank {
        let addr = signer::address_of(account);
        if (!exists<Bank>(addr)) {
            move_to(account, Bank { balance: 0 });
        };
        let bank = borrow_global_mut<Bank>(addr);
        bank.balance = bank.balance + amount;
    }
    spec deposit {
        /// 存款后余额增加 amount
        ensures global<Bank>(signer::address_of(account)).balance
            == old(global<Bank>(signer::address_of(account)).balance) + amount;
    }

    /// 取款
    public fun withdraw(account: &signer, amount: u64) acquires Bank {
        let addr = signer::address_of(account);
        let bank = borrow_global_mut<Bank>(addr);
        assert!(bank.balance >= amount, 1); // 余额不足
        bank.balance = bank.balance - amount;
    }
    spec withdraw {
        let addr = signer::address_of(account);
        /// 要求余额充足
        requires global<Bank>(addr).balance >= amount;
        /// 取款后余额减少 amount
        ensures global<Bank>(addr).balance
            == old(global<Bank>(addr).balance) - amount;
    }
}
```

```bash
# 运行 Move Prover
aptos move prove

# 或 Sui 版本
sui move prove
```

### 4. 验证策略对比

```solidity
// 不同验证方法的适用场景

// 1. 单元测试 — 覆盖具体场景
function test_Transfer_100_tokens() { ... }

// 2. Fuzzing — 覆盖随机输入
function testFuzz_Transfer(uint256 amount) { ... }

// 3. 不变性测试 — 覆盖随机操作序列
function invariant_TotalSupply() { ... }

// 4. 形式化验证 — 覆盖所有可能的输入
invariant solvency() totalDeposits() <= nativeBalOf(currentContract)

// 关键合约的验证阶梯：
// L1: Slither 静态扫描 (always)
// L2: 单元测试 + Fuzzing (always)
// L3: 形式化验证核心不变量 (high-value contracts)
// L4: 人工审计 (pre-deploy)
```

## 核心原理

### 形式化验证的数学基础

形式化验证不同于测试——测试只能证明 **存在** bug（找到一个反例），而形式化验证可以证明 **不存在** bug（在规范范围内）。

**核心流程**：

1. **规范编写（Specification）**：用数学语言描述"正确行为"。例如对 ERC20 的 `transfer`：
   ```
   rule transferCorrectness:
     ∀ addr from, to; ∀ uint amount;
     balanceOf[from] >= amount ∧ from ≠ to
     ⇒
     balanceOf'[from] = balanceOf[from] - amount ∧
     balanceOf'[to] = balanceOf[to] + amount
   ```

2. **模型构建**：将 Solidity 代码翻译为 SMT（Satisfiability Modulo Theories）公式。例如 `require(x > 0)` 翻译为约束 `x > 0`。

3. **证明搜索**：SMT Solver（如 Z3、CVC5）搜索是否存在违反规范的赋值。若不存在，属性被证明；若存在，输出反例。

```mermaid
graph TD
    CODE[Solidity 合约] --> CVT[Certora Prover<br/>转换为 SMT 公式]
    SPEC[CVL 规范语言<br/>数学规则] --> CVT
    
    CVT --> SMT[SMT Solver<br/>Z3 / CVC5]
    SMT --> RESULT{是否找到反例?}
    RESULT -->|否| PROVED[✅ 属性被证明<br/>在所有输入下成立]
    RESULT -->|是| COUNTER[❌ 找到反例<br/>具体输入 + 违反的规则]

    style PROVED fill:#4ade80,color:#000
    style COUNTER fill:#f87171,color:#000
```

### 局限与适用场景

形式化验证的局限在于 **规范的质量**——如果规范本身有 bug，证明通过的代码仍然可能出错。这是"garbage in, garbage out"的数学版本。此外：

- **状态爆炸**：复杂合约的状态空间无法被 SMT Solver 完全探索
- **Gas 不精确**：SMT 模型不包含 Gas 语义，遗漏 Gas 相关的漏洞
- **外部依赖**：预言机、其他合约的行为无法完全建模

## 面试核心

### Q1: 形式化验证能代替测试吗？
**不能。** 形式化验证和测试是互补的：
- 测试验证**具体场景**（功能正确性、用户体验）
- 形式化验证**不变量**（安全性、经济安全性）
- 形式化验证不能告诉你「swap 的 UX 好不好」，但能证明「swap 不会让池子破产」

### Q2: SMTChecker 是什么？
SMTChecker 是 Solidity 编译器内置的**形式化验证模块**，基于 SMT（Satisfiability Modulo Theories）求解器。编译时自动将 Solidity 代码转化为数学公式，调用 Z3/CVC4 等求解器验证：
- 算术溢出/下溢
- assert 断言
- require 前置条件是否被满足
- 可通过 `pragma experimental SMTChecker;`（0.5.x）或编译器配置启用

### Q3: Certora 的 invariant 和 Foundry 的 invariant 有何不同？
| 维度 | Foundry Invariant | Certora Invariant |
|------|------------------|-------------------|
| 方法 | Fuzzing（随机序列） | 形式化验证（数学证明） |
| 保证 | 概率性（fuzz runs 次） | 确定性（或 Counterexample） |
| 覆盖 | 有限地址/输入 | 全量符号变量 |
| 速度 | 分钟级 | 分钟到小时级 |
| 能力 | 发现漏洞 | 证明安全性 |

### Q4: 什么场景下应该用形式化验证？
- **高 TVL 合约**：超过 $10M 的协议核心合约
- **不可升级的合约**：一旦部署永不能改
- **经济关键路径**：利益分配、清算、价格计算
- **监管要求**：某些 jurisdiction 可能要求形式化证明
- 不推荐：频繁变动的业务逻辑层（因为规范和代码都会变）

## 参考资料

- [Certora Prover 文档](https://docs.certora.com/) — 业界领先的智能合约形式化验证工具
- [KEVM: K Framework for EVM](https://github.com/runtimeverification/evm-semantics) — Runtime Verification 的 EVM 形式化语义
- [Coq 证明助手](https://coq.inria.fr/) — 形式化验证语言，用于数学证明
- [Isabelle/HOL](https://isabelle.in.tum.de/) — 高阶逻辑交互式定理证明器
- [Z3 Theorem Prover](https://github.com/Z3Prover/z3) — Microsoft Research 的 SMT 求解器
- [SMTChecker: Solidity 内置验证](https://docs.soliditylang.org/en/latest/smtchecker.html) — Solidity 编译器内置的 SMT 模型检查器
