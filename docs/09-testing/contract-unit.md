# 合约单元测试

## 技术背景

智能合约一旦部署，**代码不可修改**，漏洞就是永久性的。2016 年 The DAO 漏洞导致 $60M 被盗，2022 年 Wormhole 被黑 $326M——这些灾难的根源都是测试不足。

传统软件测试中，你可以在生产环境热修复。但在区块链上，**部署即最终**。这让合约测试不仅是质量保证，而是**安全底线**。Solidity 社区在经历过惨痛教训后，建立了严格的测试文化：每个函数都需要单元测试。

Foundry 的 `forge test` 是整个行业的事实标准，用 Solidity 写测试、用 Solidity 测试 Solidity，无需切换到 JS/Python。

## 解决的痛点

| 痛点 | 传统方法 | Foundry |
|------|---------|---------|
| 跨语言测试 | Hardhat 用 JS 写测试 | Solidity 测 Solidity |
| 测试速度 | 慢（JS VM） | 极快（Rust EVM） |
| VM 控制 | 有限 | warp/roll/store/etch 任意 |
| Fuzzing | 需要单独工具 | 内置 |
| Gas 报告 | 需单独脚本 | 内置 `--gas-report` |

## 模块与 Demo

### 1. 基础单元测试结构

```solidity
// src/Token.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Token {
    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;
    uint256 public totalSupply;
    string public name;
    string public symbol;
    uint8 public decimals;

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);

    constructor(string memory _name, string memory _symbol, uint8 _decimals) {
        name = _name;
        symbol = _symbol;
        decimals = _decimals;
    }

    function mint(address to, uint256 amount) external {
        balanceOf[to] += amount;
        totalSupply += amount;
        emit Transfer(address(0), to, amount);
    }

    function transfer(address to, uint256 amount) external returns (bool) {
        require(balanceOf[msg.sender] >= amount, "insufficient balance");
        balanceOf[msg.sender] -= amount;
        balanceOf[to] += amount;
        emit Transfer(msg.sender, to, amount);
        return true;
    }

    function approve(address spender, uint256 amount) external returns (bool) {
        allowance[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function transferFrom(address from, address to, uint256 amount) external returns (bool) {
        require(balanceOf[from] >= amount, "insufficient balance");
        require(allowance[from][msg.sender] >= amount, "insufficient allowance");
        balanceOf[from] -= amount;
        balanceOf[to] += amount;
        allowance[from][msg.sender] -= amount;
        emit Transfer(from, to, amount);
        return true;
    }
}
```

```solidity
// test/Token.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test, console} from "forge-std/Test.sol";
import {Token} from "../src/Token.sol";

contract TokenTest is Test {
    Token public token;
    address public alice = address(1);
    address public bob = address(2);

    function setUp() public {
        token = new Token("MyToken", "MTK", 18);
        token.mint(alice, 1000e18);
    }

    function test_Name() public view {
        assertEq(token.name(), "MyToken");
    }

    function test_Mint() public {
        assertEq(token.balanceOf(alice), 1000e18);
        assertEq(token.totalSupply(), 1000e18);
    }

    function test_Transfer() public {
        vm.prank(alice);
        token.transfer(bob, 100e18);
        assertEq(token.balanceOf(alice), 900e18);
        assertEq(token.balanceOf(bob), 100e18);
    }

    function test_Transfer_InsufficientBalance() public {
        vm.prank(alice);
        vm.expectRevert("insufficient balance");
        token.transfer(bob, 2000e18);
    }

    function test_Approve() public {
        vm.prank(alice);
        token.approve(bob, 500e18);
        assertEq(token.allowance(alice, bob), 500e18);
    }

    function test_TransferFrom() public {
        vm.prank(alice);
        token.approve(bob, 500e18);

        vm.prank(bob);
        token.transferFrom(alice, bob, 300e18);

        assertEq(token.balanceOf(alice), 700e18);
        assertEq(token.balanceOf(bob), 300e18);
        assertEq(token.allowance(alice, bob), 200e18);
    }

    function test_Transfer_EmitsEvent() public {
        vm.prank(alice);
        vm.expectEmit(true, true, false, true);
        emit Transfer(alice, bob, 100e18);
        token.transfer(bob, 100e18);
    }
}
```

### 2. 运行测试

```bash
# 运行所有测试
forge test

# 带详细日志
forge test -vvv

# 带 Gas 报告
forge test --gas-report

# 运行特定测试
forge test --match-test test_Transfer
forge test --match-contract TokenTest
```

### 3. Cheatcode 速查

```solidity
contract CheatcodeDemos is Test {
    function test_Cheats() public {
        // 账户模拟
        vm.prank(address(1));
        vm.startPrank(address(1));
        vm.stopPrank();

        // 时间操控
        vm.warp(1000000);      // 设置 block.timestamp
        vm.roll(500);          // 设置 block.number

        // 余额操控
        vm.deal(address(1), 100 ether);

        // 字节码替换
        vm.etch(address(1), hex"6000");

        // 存储操控
        vm.store(address(token), slot, value);

        // 预设 revert
        vm.expectRevert("error message");
        vm.expectRevert(abi.encodeWithSignature("Panic(uint256)", 0x11));

        // 签名
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(1, messageHash);

        // Gas 快照
        uint256 gasBefore = gasleft();
        // ... some call ...
        uint256 gasUsed = gasBefore - gasleft();
    }
}
```

### 4. 使用 Python (Ape) 写合约测试

```python
# tests/test_token.py
import pytest
from ape import accounts, project

@pytest.fixture
def token():
    return project.Token.deploy("MyToken", "MTK", 18, sender=accounts[0])

@pytest.fixture
def alice():
    return accounts[1]

@pytest.fixture
def bob():
    return accounts[2]

def test_name(token):
    assert token.name() == "MyToken"

def test_transfer(token, alice, bob):
    token.mint(alice.address, 1000 * 10**18, sender=accounts[0])
    token.transfer(bob.address, 100 * 10**18, sender=alice)
    assert token.balanceOf(alice.address) == 900 * 10**18
    assert token.balanceOf(bob.address) == 100 * 10**18

def test_transfer_insufficient_balance(token, alice, bob):
    with pytest.raises(Exception):
        token.transfer(bob.address, 9999 * 10**18, sender=alice)
```

```bash
ape test
ape test -s       # 显示 stdout
ape test --gas    # 显示 Gas 报告
```

## 核心原理

### Foundry 测试引擎的底层机制

Foundry 的测试框架与传统的 Hardhat/Truffle 有本质区别——它不是用 JS 调用 Solidity，而是在同一个 EVM 进程中同时运行测试合约和被测试合约。

**核心架构**：

1. **Rust EVM 执行层**：`forge test` 使用 Rust 实现的 EVM（revm），比 JS 模拟的 EVM 快 10-100 倍。测试和被测合约都在同一个 Rust EVM 实例中执行，Solidity 调用 Solidity，零跨语言开销。

2. **Cheatcode 机制**：`vm.prank()`、`vm.deal()` 等不是 Solidity 原生指令，而是 Foundry 在 EVM 执行层注入的特殊入口。当 EVM 遇到 `vm.xxx()` 调用时，Rust 侧拦截并修改链状态（余额、存储、时间戳等），然后继续执行。

3. **测试隔离**：每个 `test_X()` 函数在独立的 EVM 快照中运行——`setUp()` 创建初始状态，测试结束后快照被丢弃，下一个测试从干净的 `setUp()` 状态开始。

```mermaid
sequenceDiagram
    participant CLI as forge test
    participant Runner as Rust Test Runner
    participant EVM as Rust EVM (revm)
    participant Contract as 被测合约
    participant Test as 测试合约

    CLI->>Runner: 扫描 *_test* 匹配的合约
    Runner->>EVM: 创建 EVM 实例
    EVM->>Test: 部署测试合约
    Test->>Test: 执行 setUp()
    Note over Runner: 保存状态快照

    loop 每个 test_ 函数
        Runner->>EVM: 从快照恢复状态
        EVM->>Test: 执行 test_Transfer()
        Test->>Contract: transfer(alice, 100)
        Contract-->>Test: ✓
        Test->>Test: assertEq(...)
        alt 断言失败
            Test-->>EVM: revert
            EVM-->>Runner: FAIL ❌
        else 断言通过
            EVM-->>Runner: PASS ✅
        end
    end

    Runner-->>CLI: 汇总结果 + Gas 报告
```

### 测试覆盖度的本质

合约测试不是追求 100% 行覆盖率，而是**分支覆盖率 + 边界覆盖率**：

- `test_Transfer_Success()` — 正常路径
- `test_Transfer_InsufficientBalance()` — 失败路径（revert）
- `test_Transfer_ZeroAmount()` — 边界：0 金额
- `test_Transfer_ToZeroAddress()` — 边界：零地址
- `testFuzz_Transfer(amount)` — 随机边界探索

真正的漏洞往往藏在分支边界：溢出、重入、权限绕过、精度丢失——这些都需要针对性的测试设计，而非盲目追求覆盖率数字。

## 面试核心

### Q1: `vm.prank` vs `vm.startPrank` 的区别？
- `vm.prank(address)`：仅影响紧随其后的**一个外部调用**
- `vm.startPrank(address)`：影响所有后续调用，直到 `vm.stopPrank()`
- 单次模拟用 `vm.prank` 更安全，防止遗漏 stopPrank 造成测试污染

### Q2: Foundry 和 Hardhat 测试的区别？
| 维度 | Foundry (forge) | Hardhat |
|------|----------------|---------|
| 测试语言 | Solidity | JS/TS |
| 速度 | 极快（Rust EVM） | 较慢（JS VM） |
| Cheatcode | 丰富 | 需 hardhat-network-helpers |
| Fuzzing | 原生支持 | 需插件 |
| 调试 | `forge test -vvvv` | console.log + stack traces |

### Q3: 如何测试 `onlyOwner` 修饰符？
```solidity
function test_OnlyOwner() public {
    vm.prank(alice); // alice 不是 owner
    vm.expectRevert(); // Ownable: caller is not the owner
    token.someOwnerFunction();
}
```

### Q4: `assertEq` vs `assert` 的区别？
- `assertEq(a, b)`：Foundry 断言，失败时打印两个值，不消耗所有 Gas
- `assert(cond)`：Solidity 原生断言，消耗所有剩余 Gas（Panic error 0x01）
- 优先用 `assertEq`，提供更好的错误信息用于调试

## 参考资料

- [Foundry 官方文档](https://book.getfoundry.sh/) — Foundry 开发框架完整文档，包含 forge test 详解
- [forge-std 标准库](https://github.com/foundry-rs/forge-std) — Foundry 测试标准库，提供 assertEq/assertGt 等断言
- [Solidity 测试最佳实践](https://docs.soliditylang.org/en/latest/testing.html) — Solidity 官方测试指南
- [EIP-170: 合约代码大小限制](https://eips.ethereum.org/EIPS/eip-170) — 合约部署代码大小限制规范
- [OpenZeppelin Test Helpers](https://docs.openzeppelin.com/test-helpers/) — 常用测试辅助工具和断言
- [Hardhat Testing Guide](https://hardhat.org/hardhat-runner/docs/guides/test-contracts) — Hardhat 框架下的合约测试方法
