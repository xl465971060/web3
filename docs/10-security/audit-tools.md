# 审计工具链 (Slither/Mythril/Aderyn)

## 技术背景

手动审计一个 2000 行的 Solidity 合约需要资深安全专家花费 2-4 周，费用 $50k-$200k。虽然人工审计不可替代，但**自动化工具可以覆盖 60-80% 的常见漏洞**，极大降低审计成本和遗漏率。

Trail of Bits（美国顶级安全公司）开源的 **Slither** 和 **Echidna**，ConsenSys 的 **Mythril**，以及 Cyfrin 的 **Aderyn**，构成了 Solidity 开发者的安全工具链。这些工具可以在几分钟内扫描出重入漏洞、未初始化状态、访问控制缺陷等问题。

## 解决的痛点

| 痛点 | 自动化工具方案 |
|------|--------------|
| 人工审计耗时长/贵 | 秒级扫描，覆盖 80% 常见漏洞 |
| 代码变更需重新审计 | 集成 CI 自动扫描 |
| 复杂调用链难追踪 | 静态分析自动生成调用图 |
| 新人容易遗漏 | 内置数百条检测规则 |
| 无标准化流程 | 生成结构化的审计报告 |

## 模块与 Demo

### 1. Slither — 静态分析之王

```bash
# 安装
pip install slither-analyzer

# 基础扫描
slither contracts/

# 指定 Solc 版本
slither --solc-remaps @openzeppelin/=node_modules/@openzeppelin/ contracts/

# 输出到 JSON
slither contracts/ --json slither-report.json

# 排除特定检测器
slither contracts/ --exclude naming-convention,similar-names

# 只运行高严重性检测
slither contracts/ --filter-paths "src/" --print human-summary
```

```solidity
// 被 Slither 检测出的问题示例

// ⚠️ Slither 检测: reentrancy-no-eth
contract Vulnerable {
    mapping(address => uint256) balances;

    function withdraw() external {
        uint256 amount = balances[msg.sender];
        // Slither 警告: 先进行外部调用，后更新状态
        (bool ok,) = msg.sender.call{value: amount}("");
        require(ok);
        balances[msg.sender] = 0;
    }
}

// ⚠️ Slither 检测: unprotected-upgradeable
contract MyProxy {
    function upgradeTo(address newImpl) external {
        // Slither 警告: 缺少 onlyOwner 或权限检查
        implementation = newImpl;
    }
}

// ⚠️ Slither 检测: arbitrary-send-erc20
contract Faucet {
    function sendToken(address token, address to, uint256 amount) external {
        // Slither 警告: 任意地址可调用，可能耗尽合约余额
        IERC20(token).transfer(to, amount);
    }
}
```

```bash
# Slither Printers — 生成代码分析
slither contracts/ --print contract-summary
slither contracts/ --print function-summary
slither contracts/ --print callgraph        # 生成调用图 (DOT 格式)
slither contracts/ --print inheritance-graph # 继承图
slither contracts/ --print vars-and-auth    # 权限变量分析
```

```python
# Slither API — 自定义检测器
# detectors/CheckCEI.py
from slither.detectors.abstract_detector import AbstractDetector, DetectorClassification

class CheckCEI(AbstractDetector):
    ARGUMENT = 'custom-cei'
    HELP = 'Check for CEI pattern violations'
    IMPACT = DetectorClassification.HIGH
    CONFIDENCE = DetectorClassification.MEDIUM

    def _detect(self):
        results = []
        for contract in self.compilation_unit.contracts_derived:
            for function in contract.functions:
                # 检查是否有 external call 后还有状态写入
                calls = function.external_calls_as_expressions
                writes = function.state_variables_written
                # ... 检测逻辑 ...
        return results
```

```bash
# 注册并使用自定义检测器
slither contracts/ --detect custom-cei
```

### 2. Aderyn — Rust 实现的新一代检测器

```bash
# 安装（Rust 编写的极速检测器）
cargo install aderyn

# 扫描 Foundry 项目
cd my-foundry-project
aderyn .

# 输出 markdown 格式报告
aderyn . -o report.md

# 仅报告特定严重级别
aderyn . --severity high
```

```rust
// Aderyn 的内置规则示例（概念性）
// 自动检测:
// - unprotected-selfdestruct
// - centralization-risk
// - floating-pragma
// - weak-randomness
// - incorrect-erc721-interface
```

### 3. Mythril — 符号执行

```bash
# 安装（需要 Docker）
docker pull mythril/myth

# 分析合约
docker run -v $(pwd):/tmp mythril/myth analyze /tmp/MyContract.sol

# 指定 Solc 版本
docker run -v $(pwd):/tmp mythril/myth analyze /tmp/MyContract.sol --solv 0.8.20

# 限制执行时间
docker run -v $(pwd):/tmp mythril/myth analyze /tmp/MyContract.sol --execution-timeout 120

# 输出模式
docker run -v $(pwd):/tmp mythril/myth analyze /tmp/MyContract.sol -o json
```

```solidity
// Mythril 发现的符号路径攻击

contract TokenSale {
    mapping(address => uint256) public balances;
    uint256 public price = 1 ether;

    function buy() external payable {
        uint256 amount = msg.value / price;
        balances[msg.sender] += amount; // 整数除法截断
        // Mythril 报告: Integer Division 可能导致余数丢失
        // 如果 msg.value = 1.5 ether, amount = 1, 0.5 ether 被吞
    }

    function sell(uint256 amount) external {
        require(balances[msg.sender] >= amount);
        balances[msg.sender] -= amount;
        uint256 payout = amount * price;
        payable(msg.sender).transfer(payout);
    }
}
```

### 4. CI 集成安全扫描

```yaml
# .github/workflows/security-scan.yml
name: Security Scan

on:
  pull_request:
  push:
    branches: [main]

jobs:
  slither:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: crytic/slither-action@v0.4.0
        with:
          target: 'contracts/'
          slither-args: '--filter-paths "test|script" --fail-high'
        continue-on-error: false

  aderyn:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cyfrin/aderyn-action@v2
        with:
          fail-on: 'high'
```

### 5. 审计报告模板

```markdown
# Smart Contract Audit Report

## Executive Summary
- **Project**: MyDeFi Protocol
- **Commit Hash**: a1b2c3d
- **Audit Scope**: contracts/src/*.sol (1200 lines)
- **Findings**: 2 Critical, 3 High, 5 Medium, 8 Low/Info

## Findings

### [CRITICAL-1] Reentrancy in Vault.withdraw()
**Severity**: Critical
**File**: contracts/src/Vault.sol:45-52
**Description**: External call before state update allows reentrancy attack
**Proof of Concept**:
```solidity
// Attacker can drain the vault by calling withdraw() recursively
```
**Recommendation**: Apply CEI pattern or use ReentrancyGuard
**Fix**:
```text
- (bool ok,) = msg.sender.call{value: amount}("");
- balances[msg.sender] = 0;
+ balances[msg.sender] = 0;
+ (bool ok,) = msg.sender.call{value: amount}("");
```

## Toolchain Summary
| Tool | Version | Findings |
|------|---------|----------|
| Slither | 0.10.0 | 18 issues |
| Aderyn | 0.1.15 | 7 issues |
| Mythril | 0.23.0 | 3 issues |
```

## 核心原理

### 审计工具的检测引擎

静态分析工具（Slither、Mythril、Aderyn）通过不同的技术路线检测漏洞：

**Slither 的工作机制**：
1. **SlithIR 中间表示**：将 Solidity 编译为自定义的 SSA 形式 IR，类似 LLVM IR
2. **数据流分析（Dataflow）**：追踪变量从定义到使用的路径，检测未初始化变量、潜在溢出
3. **污点分析（Taint Analysis）**：标记用户可控输入（`msg.value`、`calldata`），追踪其流向，检测能否到达 `SELFDESTRUCT` 或 `DELEGATECALL`
4. **模式匹配（Detectors）**：预定义的漏洞模式库，如 Reentrancy、Unchecked Call

```mermaid
graph LR
    SOL[Solidity 源码] --> COMPILE[编译为 AST + SlithIR]
    COMPILE --> CFG[构建控制流图 CFG]
    CFG --> DATAFLOW[数据流分析]
    CFG --> TAINT[污点追踪]
    CFG --> PATTERN[模式匹配]
    DATAFLOW --> REPORT[生成漏洞报告]
    TAINT --> REPORT
    PATTERN --> REPORT

    style SOL fill:#60a5fa,color:#000
    style REPORT fill:#f87171,color:#000
```

### 静态分析 vs 动态分析 vs 形式化验证

| 方法 | 覆盖度 | 误报率 | 典型工具 |
|------|--------|--------|----------|
| 静态分析 | 全代码路径 | 高（~30%） | Slither, Aderyn |
| 动态分析 (Fuzzing) | 执行过的路径 | 低 | Foundry Fuzz, Echidna |
| 符号执行 | 路径条件可满足的 | 中 | Mythril, Manticore |
| 形式化验证 | 完全（规范内） | 极低 | Certora, KEVM |

三条路线互补：静态分析做广度扫描 → Fuzzing 做深度探索 → 形式化验证做关键属性证明。

## 面试核心

### Q1: Slither 和 Mythril 的区别？
| 维度 | Slither | Mythril |
|------|---------|---------|
| 方法 | 静态分析（模式匹配） | 符号执行（路径探索） |
| 速度 | 秒级 | 分钟级 |
| 误报 | 少 | 较多 |
| 能力 | 常见漏洞、代码质量 | 复杂攻击链、路径可达性 |
| 适用 | CI 快速检查 | 深度分析关键合约 |

**最佳实践**：Slither 做第一道关卡（CI 中运行），Mythril 在发布前深度扫描。

### Q2: 什么是符号执行（Symbolic Execution）？
符号执行将**具体值替换为符号变量**（如 `x` 而不是 `100`），然后探索所有可能的执行路径。发现「存在某个输入使某条件成立」时报告漏洞。

优点：能找到嵌套很深的 bug。缺点：路径爆炸（path explosion），大合约可能跑不完。

### Q3: 自动化工具不能替代人工审计的哪些方面？
1. **业务逻辑漏洞**：工具不理解「这个费率不该为 100%」
2. **经济攻击**：闪电贷 + 预言机操纵的跨协议攻击
3. **治理攻击**：DAO 投票操纵、时间锁绕过
4. **架构级问题**：升级机制是否安全、代理存储冲突

工具扫描 → 人工审计 → Fuzzing → 形式化验证，形成一个完整的安全链。

### Q4: `--fail-high` 在 CI 中的意义？
`slither --fail-high` 表示：如果有 High 或更高严重级别的发现，CI 直接失败。这强制开发者在合并代码前修复高危问题。

配置建议：
- PR 阶段：`--fail-high`（不允许高危）
- Main 分支：`--fail-pedantic`（任何问题都阻止）

## 参考资料

- [Slither: Solidity 静态分析](https://github.com/crytic/slither) — Trail of Bits 的 Solidity 静态分析框架
- [Mythril: EVM 安全分析](https://github.com/Consensys/mythril) — Consensys 的 EVM 字节码安全分析工具
- [Manticore: 符号执行引擎](https://github.com/trailofbits/manticore) — Trail of Bits 的符号执行工具
- [Securify 2.0](https://github.com/eth-sri/securify2) — ETH Zurich 的智能合约安全扫描器
- [Foundry 安全分析](https://book.getfoundry.sh/reference/config/testing#ffi) — Foundry 内置安全检查功能
- [4naly3er: Solidity 分析器](https://github.com/Picodes/4naly3er) — 基于 Slither 的 Solidity 代码审查工具
