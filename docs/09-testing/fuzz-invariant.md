# 模糊测试与不变性测试

## 技术背景

传统的单元测试只能验证你**想得到的场景**——你写 `test_Transfer_100` 测试转账 100 个代币。但黑客不会按你的测试来。他们会尝试：0、1、`2^255`、`2^256 - 1`、负数、空数据……这些边界情况是漏洞的高发地。

**模糊测试（Fuzzing）** 自动生成大量随机输入，覆盖开发者想不到的边界情况。**不变性测试（Invariant Testing）** 更进一步，定义「无论如何操作都不应违反的规则」，让 fuzzer 随机执行一系列操作后验证规则是否成立。

Foundry 把 Fuzzing 和 Invariant Testing 直接内置在 `forge test` 中，无需额外工具。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 边界情况想不到 | Fuzzer 自动生成随机输入 |
| 复杂交互路径遗漏 | Invariant + 随机调用序列 |
| 手动测试覆盖率有限 | 机器可跑数万次测试 |
| 回归测试维护成本高 | 定义 invariant，一劳永逸 |

## 模块与 Demo

### 1. Stateless Fuzzing（无状态模糊测试）

为测试函数参数提供随机值。

```solidity
// test/TokenFuzz.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test} from "forge-std/Test.sol";
import {Token} from "../src/Token.sol";

contract TokenFuzzTest is Test {
    Token public token;
    address public alice = address(1);

    function setUp() public {
        token = new Token("MyToken", "MTK", 18);
    }

    /// forge-config: default.fuzz.runs = 1000
    function testFuzz_Mint(address to, uint256 amount) public {
        // 过滤无效输入
        vm.assume(to != address(0));

        uint256 supplyBefore = token.totalSupply();
        token.mint(to, amount);
        uint256 supplyAfter = token.totalSupply();

        // 无论输入什么，mint 后 supply 必须正确增加
        assertEq(supplyAfter, supplyBefore + amount);
        assertEq(token.balanceOf(to), amount);
    }

    /// forge-config: default.fuzz.runs = 500
    function testFuzz_Transfer(uint256 mintAmount, uint256 transferAmount) public {
        vm.assume(mintAmount > 0);
        vm.assume(transferAmount > 0 && transferAmount <= mintAmount);

        token.mint(alice, mintAmount);

        vm.prank(alice);
        token.transfer(address(2), transferAmount);

        assertEq(token.balanceOf(alice), mintAmount - transferAmount);
        assertEq(token.balanceOf(address(2)), transferAmount);
        assertEq(token.totalSupply(), mintAmount);
    }
}
```

```bash
# 运行模糊测试（默认 256 次）
forge test --match-path test/TokenFuzz.t.sol

# 增加运行次数
forge test --match-path test/TokenFuzz.t.sol --fuzz-runs 10000
```

### 2. Invariant Testing（不变性测试）

定义系统必须始终满足的规则，让 fuzzer 随机执行操作序列验证。

```solidity
// src/Vault.sol — 被测试的合约
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Vault {
    mapping(address => uint256) public balances;
    uint256 public totalDeposited;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
        totalDeposited += msg.value;
    }

    function withdraw(uint256 amount) external {
        require(balances[msg.sender] >= amount, "insufficient balance");
        balances[msg.sender] -= amount;
        totalDeposited -= amount;
        payable(msg.sender).transfer(amount);
    }

    function transfer(address to, uint256 amount) external {
        require(balances[msg.sender] >= amount, "insufficient balance");
        balances[msg.sender] -= amount;
        balances[to] += amount;
    }
}
```

```solidity
// test/Vault.invariant.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test} from "forge-std/Test.sol";
import {StdInvariant} from "forge-std/StdInvariant.sol";
import {Vault} from "../src/Vault.sol";
import {VaultHandler} from "./handlers/VaultHandler.sol";

contract VaultInvariantTest is Test, StdInvariant {
    Vault public vault;
    VaultHandler public handler;

    function setUp() public {
        vault = new Vault();
        handler = new VaultHandler(vault);

        // 给 handler 足够的 ETH
        vm.deal(address(handler), 1000 ether);

        // 设置要 fuzz 的目标合约和 handler
        targetContract(address(handler));

        // 排除不必要的函数
        bytes4[] memory selectors = new bytes4[](2);
        selectors[0] = handler.deposit.selector;
        selectors[1] = handler.withdraw.selector;
        targetSelector(FuzzSelector({addr: address(handler), selectors: selectors}));
    }

    // Invariant 1: 合约 ETH 余额 >= totalDeposited
    function invariant_BalanceGTE() public {
        assertGe(address(vault).balance, vault.totalDeposited());
    }

    // Invariant 2: totalDeposited = 所有用户余额之和
    function invariant_TotalMatchesSum() public {
        // 注：实际中你需要在 handler 中维护用户列表
        // 这里简化说明逻辑
    }

    // Invariant 3: 任何用户余额不可能超过 totalDeposited
    function invariant_NoOverflow() public {
        // 检查逻辑...
    }
}
```

```solidity
// test/handlers/VaultHandler.sol
// Handler 是 fuzzer 调用合约的入口，可以添加逻辑限制
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Vault} from "../../src/Vault.sol";
import {console} from "forge-std/console.sol";

contract VaultHandler {
    Vault public vault;
    uint256 public totalWithdrawn;

    constructor(Vault _vault) {
        vault = _vault;
    }

    function deposit(uint256 amount) external {
        // 限制 deposit 金额避免溢出
        amount = bound(amount, 0.01 ether, 100 ether);

        vault.deposit{value: amount}();
    }

    function withdraw(uint256 amount) external {
        // 只提取已有的余额，避免 revert
        uint256 balance = vault.balances(address(this));
        amount = bound(amount, 0, balance);

        if (amount == 0) return;

        vault.withdraw(amount);
        totalWithdrawn += amount;
    }
}
```

```bash
# 运行不变性测试
forge test --match-path test/Vault.invariant.t.sol

# 增加运行深度和次数
forge test --match-path test/Vault.invariant.t.sol \\
  --invariant-runs 100 \\
  --invariant-depth 20
```

### 3. Differential Fuzzing（差异模糊测试）

对比两个实现（如参考实现 vs 优化实现），确保行为一致。

```solidity
// test/DifferentialFuzz.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test} from "forge-std/Test.sol";
import {MathLib} from "../src/MathLib.sol";
import {MathLibOptimized} from "../src/MathLibOptimized.sol";

contract DifferentialFuzzTest is Test {
    /// @notice 测试优化版与标准版行为一致
    function testFuzz_sqrt(uint256 x) public {
        // 限制在一个合理范围内
        x = bound(x, 1, 10**36);

        uint256 result1 = MathLib.sqrt(x);
        uint256 result2 = MathLibOptimized.sqrt(x);

        // 允许 ±1 的误差（取整误差）
        assertApproxEqAbs(result1, result2, 1);
    }
}
```

### 4. Echidna — 专业 Fuzzing 工具

```solidity
// contracts/VaultEchidna.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract VaultEchidna {
    mapping(address => uint256) public balances;
    uint256 public totalDeposited;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
        totalDeposited += msg.value;
    }

    function withdraw(uint256 amount) external {
        require(balances[msg.sender] >= amount, "insufficient");
        balances[msg.sender] -= amount;
        totalDeposited -= amount;
        payable(msg.sender).transfer(amount);
    }

    // Echidna 属性：合约余额必须 >= totalDeposited
    function echidna_balance_consistency() public view returns (bool) {
        return address(this).balance >= totalDeposited;
    }
}
```

```bash
# 安装 Echidna
# (需要 Haskell Stack 或者使用 Docker)
docker run -it --rm -v $PWD:/code trailofbits/eth-security-toolbox

# 运行 Echidna
echidna contracts/VaultEchidna.sol --contract VaultEchidna

# 指定测试时间
echidna contracts/VaultEchidna.sol --test-limit 50000
```

### 5. 常见 Invariant 模板

```solidity
// 常见的不变量模式
contract CommonInvariants is Test {
    // 1. ERC20: supply = sum of all balances
    function invariant_ERC20_SupplyEqualsSum() public {
        uint256 sum;
        for (uint256 i = 0; i < holders.length; i++) {
            sum += token.balanceOf(holders[i]);
        }
        assertEq(sum, token.totalSupply());
    }

    // 2. Vault: 合约余额 >= 用户存款总和
    function invariant_Vault_Solvency() public {
        assertGe(address(vault).balance, vault.totalDeposited());
    }

    // 3. AMM: xy = k (在单笔 swap 中)
    function invariant_AMM_ConstantProduct() public {
        uint256 kBefore = pool.reserve0() * pool.reserve1();
        // ... 执行一系列 swap ...
        uint256 kAfter = pool.reserve0() * pool.reserve1();
        assertGe(kAfter, kBefore); // k 不变或增加（扣手续费后）
    }

    // 4. Staking: 总奖励 <= 合约持有的奖励代币
    function invariant_Staking_Rewards() public {
        uint256 totalPending;
        for (uint256 i = 0; i < stakers.length; i++) {
            totalPending += staking.pendingRewards(stakers[i]);
        }
        assertGe(
            rewardToken.balanceOf(address(staking)),
            totalPending
        );
    }
}
```

## 核心原理

### Fuzzer 如何"发现"漏洞？

模糊测试的核心思想来自随机测试理论：**给定足够多的随机输入，代码中隐藏的 bug 终将被触发**。但智能合约的 fuzzing 与传统的 AFL/libFuzzer 有本质区别。

**Foundry Fuzzer 工作流程**：

1. **输入生成**：fuzzer 对每个 `testFuzz_X` 函数的参数随机赋值。EVM 的原生类型（`uint256`、`address`、`bytes`）覆盖 2^256 空间——需要 `vm.assume()` 约束有效范围。

2. **序列生成**（Invariant Testing）：fuzzer 随机排列 Handler 中的函数调用序列。50 步序列 × 每次随机参数 = 指数级的状态空间覆盖。

3. **失败最小化**：当 fuzzer 找到失败输入时，自动进行 **缩减（shrinking）**——将失败用例的输入/序列逐步缩减到最小复现形式。

```mermaid
graph TD
    A[🧬 Fuzzer 启动] --> B[生成随机输入/序列]
    B --> C{vm.assume 检查}
    C -->|不满足| B
    C -->|满足| D[执行被测函数/序列]
    D --> E{结果检查}
    E -->|断言失败| F[🔴 记录失败用例]
    E -->|revert + expectRevert✅| G[✅ 符合预期]
    E -->|revert 无 expectRevert| H[⚠️ 意外 revert]
    E -->|断言通过| I[✅ 通过]
    
    F --> J[Shrinker: 最小化输入]
    J --> K[📋 输出最小复现用例]
    
    G --> L{fuzz runs 达标?}
    H --> L
    I --> L
    L -->|否| B
    L -->|是| M[📊 汇总: pass/fail/revert 统计]

    style F fill:#f87171,color:#000
    style H fill:#fbbf24,color:#000
    style I fill:#4ade80,color:#000
```

### Invariant Testing 的数学基础

Invariant 测试建立在 **Hoare 逻辑**之上：定义前置条件 P、后置条件 Q，以及系统在任何操作序列下必须保持的不变式 I：

- 初始状态满足 I
- 对于任意操作 op，若执行前 I 成立，则执行后 I 仍成立
- 系统的正确性 = 不变式的保持

对 DeFi 而言，最常见的 invariants：
- **ERC20**: `Σ balanceOf[user] == totalSupply`（守恒律）
- **Vault**: `address(vault).balance >= totalDeposited`（偿付能力）
- **AMM**: `x × y >= k_before`（k 只增不减）
- **Lending**: `Σ collateral × price × LTV >= Σ debt`（超额抵押）

## 面试核心

### Q1: Fuzzing 和 Invariant Testing 的区别？
- **Fuzzing（模糊测试）**：单次函数调用，参数随机化。验证「给定任意输入，函数不崩溃/不违反基本约束」。
- **Invariant Testing（不变性测试）**：随机序列的函数调用（可能数十步）。验证「无论系统经历怎样的操作序列，某些属性始终成立」。
- 举例：银行存款系统的 Invariant 是「总余额 = 所有用户余额之和」，无论怎么存/取/转账。

### Q2: `vm.assume` 在 Fuzzing 中的作用？
`vm.assume(condition)` 告诉 fuzzer：如果条件不满足，**丢弃这组输入，重新生成**。这与 `require` 不同——`require` 失败会让测试 revert（失败），`vm.assume` 失败会让 fuzzer **静默跳过**。注意：assume 太多会导致 fuzzer 花大量时间找有效输入。

### Q3: 如何选择 Fuzz Runs 的数量？
- 开发阶段：`256-512`（默认），快速反馈
- CI 阶段：`1000-5000`，更充分地覆盖
- 最终审计前：`10000+`，深度覆盖
- 不变性测试：`runs=100-200, depth=15-25`

### Q4: Handler 在 Invariant Testing 中有什么作用？
Handler 是 fuzzer 和被测合约之间的「翻译层」，主要作用：
1. **过滤无效调用**：用 `bound()` 限制参数，避免无意义的 revert
2. **模拟真实行为**：deposit 前确保有余额，withdraw 只取已有的
3. **减少噪声**：大量无意义 revert 会降低 fuzz 效率

没有 Handler，fuzzer 可能 99% 的调用都因为余额不足而 revert，永远测不到有效路径。

## 参考资料

- [Foundry Fuzz Testing 文档](https://book.getfoundry.sh/forge/fuzz-testing) — Foundry 内置 Fuzzing 引擎使用指南
- [Foundry Invariant Testing](https://book.getfoundry.sh/forge/invariant-testing) — 不变性测试（Invariant Testing）官方文档
- [Echidna: 以太坊 Fuzzer](https://github.com/crytic/echidna) — Trail of Bits 开发的智能合约 Fuzzer
- [Trail of Bits: Fuzzing 教程](https://blog.trailofbits.com/2018/03/09/echidna-a-smart-fuzzer-for-ethereum/) — Echidna 入门与实践
- [Scribble: 运行时验证](https://docs.scribble.codes/) — Consensys 的规范语言，可与 Fuzz 工具集成
- [diligence-fuzzing: Consensys Fuzzing](https://consensys.io/diligence/fuzzing/) — Consensys Diligence 商业 Fuzzing 服务
