# Foundry 框架：forge、cast、anvil、chisel 全面指南

## 背景与痛点

2021 年以前，Solidity 开发工具链几乎被 Hardhat + Ethers.js + Waffle 统治。这套 JavaScript/TypeScript 技术栈的问题随着项目复杂度增长而暴露：

- **测试速度瓶颈**：Hardhat 用 JS 写测试，每个 `expect` 断言需序列化/反序列化跨 Node.js ↔ EVM 边界，复杂测试套件动辄数十分钟
- **部署脚本脆弱**：JS/TS 脚本中手写 ABI、地址、nonce 管理，多链部署极易出错
- **依赖管理混乱**：npm 管理 Solidity 依赖是反模式——`@openzeppelin` 的 `node_modules` 里藏着你根本不知道的代码版本

Georgios Konstantopoulos（Paradigm 的 CTO，前以太坊基金会研究员）在 2021 年底发布了 Foundry——纯 Rust 编写，将测试、部署、脚本、fuzzing 全部用 Solidity 本身表达。关键创新：**测试用 Solidity 写**，无需 JS 桥接，FFI 执行速度比 Hardhat 快 10-100 倍。

2024 年 Foundry 已成为新项目的默认选择。但痛点依然存在：forge 的 CLI 参数繁多、cheatcodes 的边界不直观、与 Hardhat 项目迁移时的依赖冲突。

## 核心模块

### 1. Forge — 测试框架

```solidity
// test/Counter.t.sol
// 测试合约命名必须以 .t.sol 结尾
// 测试函数必须以 test 开头（或用 #[test] 标注）
import {Test, console} from "forge-std/Test.sol";
import {Counter} from "../src/Counter.sol";

contract CounterTest is Test {
    Counter public counter;

    function setUp() public {
        counter = new Counter();
    }

    function testIncrement() public {
        counter.increment();
        assertEq(counter.number(), 1);
    }

    // Fuzz test: forge 自动生成随机输入
    function testFuzzIncrement(uint256 x) public {
        counter.setNumber(x);
        assertEq(counter.number(), x);
    }

    // 预期 revert
    function testFailOverflow() public {
        counter.setNumber(type(uint256).max);
        counter.increment(); // 0.8+ 溢出会 revert
    }

    // 使用 cheatcode 模拟地址
    function testOnlyOwner() public {
        vm.prank(address(0xdead)); // 模拟 msg.sender
        vm.expectRevert("Not owner");
        counter.onlyOwnerFunction();
    }

    // Gas 快照
    function testGas() public {
        counter.increment();
        uint256 gasUsed = gasleft();
        // forge snapshot --snap gas_report
    }
}
```

```bash
# 关键命令
forge test                          # 运行所有测试
forge test --match-test testIncrement  # 匹配测试名
forge test -vvv                     # 三级详细（显示 traces）
forge test --gas-report             # Gas 报告
forge test --fork-url $RPC_URL      # fork 主网测试
forge coverage                      # 覆盖率报告
```

### 2. Cast — 链上交互工具

```bash
# 查询链上状态
cast balance 0x1234... --rpc-url $RPC_URL
cast call 0xCONTRACT "totalSupply()(uint256)"
cast storage 0xCONTRACT 0  # 读 slot 0
cast tx 0xTX_HASH           # 解析交易

# 编码/解码
cast abi-encode "transfer(address,uint256)" 0xRECIPIENT 100
cast calldata "transfer(address,uint256)" 0xRECIPIENT 100
cast 4byte 0xa9059cbb      # 反查函数选择器
cast --to-base64 $hex       # 格式转换

# 签名相关
cast wallet new              # 生成新钱包
cast wallet sign $HASH --private-key $PK
cast call 0x... "balanceOf(address)" $ADDR --from $ETH_ADDR  # 模拟地址

# ENS
cast resolve-name vitalik.eth
cast lookup-address 0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045

# 区块信息
cast block latest
cast gas-price
cast base-fee
```

### 3. Anvil — 本地测试网

```bash
# 启动本地节点
anvil
# 默认端口 8545，助记词固定（方便测试）

# 从主网 fork
anvil --fork-url $MAINNET_RPC
# 所有主网状态可用，余额无限——刷写 DeFi 场景利器

# 高级参数
anvil --fork-url $RPC --fork-block-number 18000000  # 固定区块
anvil --accounts 20 --balance 10000                   # 20 个账户，各 10000 ETH
anvil --block-time 12                                 # 模拟 12s 出块
```

在 Hardhat 生态中这对应 `npx hardhat node`，但 Anvil 更快且支持更多 RPC 方法（如 `anvil_impersonateAccount`）。

### 4. Chisel — Solidity REPL

```bash
$ chisel
Welcome to Chisel! Type `!help` to show available commands.

➜ uint256 x = 100
➜ uint256 y = 200
➜ x + y
Type: uint256
├ Hex: 0x12c
└ Decimal: 300

➜ keccak256(abi.encode(42))
Type: bytes32
└ Hex: 0x4d734758...

➜ address(0x1234).balance  # 不会报错（模拟）
Type: uint256
└ Decimal: 0

➜ !help  # 查看所有命令：!clear !save !load !export !exec !memdump !stack
```

Chisel 解决的最大痛点是"这段内联汇编对不对"——直接在 REPL 中试 opcode 比编译→部署→测试快得多。

### 5. Forge Script — 声明式部署

```solidity
// script/Deploy.s.sol
import {Script} from "forge-std/Script.sol";
import {Counter} from "../src/Counter.sol";

contract DeployScript is Script {
    function run() external {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        vm.startBroadcast(deployerPrivateKey);

        Counter counter = new Counter();
        counter.setNumber(42);

        vm.stopBroadcast();
    }
}
```

```bash
# 模拟部署（不广播交易）
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# 实际广播
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast

# 多链部署：同一脚本，不同 RPC
FOUNDRY_PROFILE=optimism forge script script/Deploy.s.sol --rpc-url $OP_RPC --broadcast
```

## 核心原理

### Foundry 的 Cheatcode 实现原理：VM 状态劫持

Foundry 的 `vm.*` cheatcodes 不是在 Solidity 中实现的——它们是**编译时占位符 + 运行时 FFI 替换**的产物：

1. **编译时**：`vm.prank(msg.sender)` 编译为合约对地址 `0x7109709ECfa91a80626fF3989D68f67F5b1DD12D`（VM cheatcode 地址）的 STATICCALL
2. **运行时**：Foundry 的 EVM 实现（revm）在 `call` 处理中拦截对 cheatcode 地址的调用，执行对应的 Rust 处理函数
3. **效果**：`vm.prank(addr)` 在 Rust 层设置 `next_caller = addr`，下一个 `CALL`/`CREATE` 的 `msg.sender` 被替换

这种设计的巧妙之处在于：cheatcode 调用在"正常 EVM"中也会被执行——`STATICCALL` 到一个空地址（链上不存在）不修改状态——所以合约代码可以同时运行在 Foundry 和主网上。区别仅在 revm 的拦截层。

```mermaid
sequenceDiagram
    participant Test as 测试合约 (.t.sol)
    participant Solc as Solidity 编译器
    participant Revm as Foundry revm (Rust)
    participant Chain as 模拟链

    Test->>Solc: vm.prank(alice)
    Solc->>Solc: 编译为 STATICCALL(0x7109...)
    Note over Solc: cheatcode 地址常量
    
    Test->>Revm: 执行字节码
    Revm->>Revm: 监测到 call target == 0x7109...
    Revm->>Revm: 拦截！执行 Rust: next_caller = alice
    Revm->>Chain: 继续执行下一指令
    Note over Chain: 下一个 CALL 的<br/>msg.sender = alice
```

### Hardhat Network 的 WASM 内嵌 EVM 架构

Hardhat Network 的运行架构与 Foundry 的独立进程模型截然不同：

```mermaid
graph TD
    subgraph Node["Node.js 进程"]
        JS["JavaScript 线程<br/>Mocha 测试框架"] --> Bridge["JS ↔ Rust 桥接"]
        Bridge --> RevmWASM["revm 编译为 WASM<br/>(嵌入 V8 引擎)"]
        RevmWASM --> State["链状态<br/>(JavaScript Map)"]
    end
    
    subgraph Solidity["Solidity 层"]
        Console["console.log('msg.sender:', ...)"] 
    end
    
    Console -.->|"回调 JS 的<br/>process.stdout.write"| JS
    
    style Node fill:#1a1a2e,color:#fff
```

这种架构解释了为什么 `console.log` 在 Solidity 中可以工作：Hardhat 在编译时将所有 `console.log` 调用转为对 `0x000000000000000000636F6e736F6c652e6c6f67`（console 地址）的 STATICCALL，revm WASM 在处理这些调用时直接回调 Node.js 的 `console.log`，将 EVM 栈上的值打印到终端。

代价：每次 EVM 执行都需要 JS ↔ WASM 边界穿越，这是 Hardhat 测试比 Foundry 慢 5-10 倍的根本原因——Foundry 是纯 Rust 进程，无 FFI 开销。

### 测试框架的核心权衡：速度 vs 调试体验

| 维度 | Foundry | Hardhat |
|------|---------|---------|
| **EVM 实现** | revm 原生 Rust | revm → WASM → Node.js |
| **执行速度** | 快（无 FFI） | 慢（JS ↔ WASM 边界） |
| **Fork 测试** | Anvil 独立进程 | 内嵌 Hardhat Network |
| **调试器** | `forge test -vvv` 输出 trace | 传统 JS 断点 + `console.log` |
| **Fuzzing** | 内置（基于 proptest） | 需额外配置 |
| **Invariant 测试** | 原生支持 | 需插件 |

两全策略：用 Foundry 做合约测试（fuzz + invariant + Gas），用 Hardhat 做部署脚本 + 前端集成测试。

## 面试痛点与核心逻辑

### Q1: Foundry vs Hardhat — 什么时候该选 Foundry？

**核心逻辑**：Foundry 适合 Solidity 优先的团队：测试、fuzz、invariant 全用 Solidity，不需要 JS 桥接层。Hardhat 适合需要复杂 JS/TS 工具链的场景（React 前端联动测试、TypeChain 类型生成、多步骤部署编排）。关键 trade-off：Foundry 测试快但调试复杂合约逻辑时 stack trace 不如 Hardhat 直观；Hardhat 的 console.log 在 Solidity 中更自然。

### Q2: `vm.prank` 和 `vm.startPrank` 的区别及作用域？

**核心逻辑**：`vm.prank(address)` 仅影响紧随其后的一个外部调用，调用结束后 `msg.sender` 恢复。`vm.startPrank(address)` 持续生效直到 `vm.stopPrank()`。适用场景：`prank` 用于单次调用模拟（如 `prank(owner); contract.pause()`）；`startPrank` 用于多步交互（如模拟攻击者连续调用多个函数）。

### Q3: `forge coverage` 的局限性和 Gas 报告的可信度？

**核心逻辑**：coverage 追踪 EVM 执行路径覆盖率（行/分支/函数），但分支覆盖率不可靠——`require` 的条件覆盖不等于"所有可能的条件组合"。Gas 报告中的成本是 `gasleft()` 差值，不包括 calldata 成本（~16 gas/非零字节），且 fork 模式下的 Gas 不反映真实主网（EIP-1559 baseFee 变化、L2 的 Gas 计量完全不同）。

### Q4: Anvil fork 模式下 `anvil_impersonateAccount` 的底层实现？

**核心逻辑**：Anvil 重写了以太坊客户端的 account 管理逻辑——fork 模式下，所有地址的余额和 nonce 从 RPC 加载初始值，然后 Anvil 在自己的状态数据库中覆盖。`anvil_impersonateAccount` 本质是将目标地址标记为"可无需签名即可发送交易"的账户。实际 fork 链上该地址的私钥未知，Anvil 在内部绕过签名验证。

### Q5: Foundry 的 `broadcast` 目录和 nonce 管理？

**核心逻辑**：`forge script` 广播的交易记录在 `broadcast/` 目录下（JSON 格式），包括 nonce、签名、交易哈希。重放脚本时 Foundry 自动跳过已广播的交易（通过匹配函数签名和参数）。但跨链 nonce 不同步——Ethereum 和 Optimism 的 deployer nonce 独立，需要手动管理 `--nonce` 参数或在脚本中读取链上 nonce。

## 参考资料

- [Foundry Book](https://book.getfoundry.sh/) — Foundry 官方文档，涵盖 forge/cast/anvil/chisel
- [Foundry GitHub](https://github.com/foundry-rs/foundry) — Foundry 源码仓库
- [Foundry Cheatcodes Reference](https://book.getfoundry.sh/cheatcodes/) — `vm.prank`、`vm.expectRevert` 等作弊码完整参考
- [Forge Standard Library](https://github.com/foundry-rs/forge-std) — Foundry 测试标准库（含 `Test`、`console2`、`Vm`）
- [Foundry Invariant Testing Guide](https://book.getfoundry.sh/forge/invariant-testing) — Fuzz 测试与不变量测试指南
- [Anvil Reference](https://book.getfoundry.sh/anvil/) — 本地测试网 Anvil 的完整配置参考
- [Solidity Scripting with Forge](https://book.getfoundry.sh/tutorials/solidity-scripting) — Solidity 脚本部署教程
