# AI 辅助开发（LLM 生成 Solidity / Cursor 配置 / 提示词模板）

## 背景与痛点

AI 辅助开发正在深刻改变 Solidity 开发流程。LLM 可以生成合约代码、编写测试、审计漏洞、解释复杂协议逻辑——但如果不加约束地使用，也可能产生看似正确实则危险的代码。

核心痛点：**(1) Solidity 专有知识欠缺**——通用 LLM 对 Solidity 的生态库（OpenZeppelin、Foundry cheatcodes）熟悉度远不如 TypeScript/Python，容易生成过时或不安全的代码；**(2) 安全幻觉**——LLM 可能生成看似使用了 ReentrancyGuard 但实际缺少关键检查的代码，给开发者虚假的安全感；**(3) 上下文窗口限制**——复杂 DeFi 协议涉及 10+ 合约间的交互，远超 LLM 的单次上下文窗口；**(4) 测试生成质量**——LLM 倾向于生成 happy path 测试，很少覆盖边界条件和攻击向量。

## 核心模块

### 1. Cursor 配置（.cursorrules）

```yaml
# .cursorrules —— Solidity + Foundry 优化
You are an expert Solidity developer specializing in DeFi protocols.

## Code Style
- Solidity version: ^0.8.24
- Use Foundry for testing (forge-std)
- Use OpenZeppelin contracts (v5.x)
- Follow Checks-Effects-Interactions pattern
- Prefer custom errors over require strings
- Use NatSpec for all public/external functions

## Testing Requirements
- Write fuzz tests for all state-changing functions
- Include invariant tests for core invariants
- Test both happy path AND edge cases
- Use vm.prank() / vm.startPrank() for access control tests

## Security Patterns
- Always use ReentrancyGuard for external call functions
- Use SafeERC20 for all token transfers
- Validate all user inputs (zero address, zero amount, slippage)
- Never use tx.origin for authorization
- Round in favor of the protocol (for fee calculations)

## Common Patterns
- DeFi: OpenZeppelin ERC20/ERC721 + AccessControl + Pausable
- Oracle: Chainlink Price Feeds, add staleness checks
- Upgradeable: UUPS pattern with _authorizeUpgrade()
- Governance: OZ Governor + TimelockController
```

### 2. Solidity 提示词模板

```markdown
请用 Solidity ^0.8.24 实现一个质押（Staking）合约，要求：

1. 用户质押 ERC20 token 获得奖励（按时间线性释放）
2. 支持多个质押池（每个池有不同的奖励率）
3. 紧急提取功能（惩罚 10%）
4. 使用 OpenZeppelin v5（ReentrancyGuard, Ownable, SafeERC20）

安全要求：
- 防止重入攻击
- 防止整数溢出（^0.8 内置）
- 奖励计算使用精确数学
- 所有外部函数使用 nonReentrant

请包含：
- 完整的合约代码
- NatSpec 文档
- Foundry 测试（包括 fuzz test 和 invariant test）
```

### 3. LLM 生成代码的安全 Review 清单

```typescript
const securityChecks = [
  {
    name: 'Reentrancy',
    check: (code: string) =>
      code.includes('ReentrancyGuard') || code.includes('nonReentrant'),
  },
  {
    name: 'SafeERC20',
    check: (code: string) =>
      code.includes('SafeERC20') && code.includes('safeTransfer'),
  },
  {
    name: 'Checks-Effects-Interactions',
    check: (code: string) => {
      const externalCallLine = code.match(/\.(call|transfer|send)\{/)
      const stateUpdateLine = code.match(/= .+;/)
      if (externalCallLine && stateUpdateLine) {
        return stateUpdateLine.index < externalCallLine.index
      }
      return true
    },
  },
  {
    name: 'AccessControl',
    check: (code: string) =>
      code.includes('onlyOwner') || code.includes('onlyRole'),
  },
  {
    name: 'InputValidation',
    check: (code: string) =>
      code.includes('require(amount > 0)') ||
      code.includes('require(addr != address(0))'),
  },
]
```

### 4. AI + Foundry 集成

```solidity
// AI 辅助生成 invariant test 模板
contract AMMInvariants is Test {
    AMM public amm;

    function setUp() public {
        amm = new AMM();
    }

    function invariant_constantProduct() public {
        uint256 reserve0 = amm.reserve0();
        uint256 reserve1 = amm.reserve1();
        uint256 product = reserve0 * reserve1;

        // Handler 随机调用 amm 的函数序列...

        uint256 newProduct = amm.reserve0() * amm.reserve1();
        assert(newProduct >= product);
    }
}
```

## 核心原理

### AI 辅助智能合约开发的范式

AI 在合约开发中有三个层次的能力：

1. **代码生成**：根据自然语言描述生成 Solidity 合约
2. **代码理解**：解释现有合约逻辑、生成 NatSpec 文档
3. **安全分析**：检测常见漏洞模式（但不能替代专业审计）

```mermaid
graph TD
    REQ["📝 需求描述<br/>'实现一个带 vesting 的 ERC-20 token'"] --> LLM["🤖 LLM<br/>GPT-4 / Claude"]

    LLM --> CODE["📄 Solidity 代码生成"]
    LLM --> TEST["🧪 测试用例生成"]
    LLM --> DOCS["📚 NatSpec 文档"]
    LLM --> DEPLOY["🚀 部署脚本"]

    CODE --> REVIEW["👤 人工审查<br/>(安全 + 逻辑)"]
    TEST --> REVIEW
    CODE --> AUDIT["🛡️ Slither + 模糊测试<br/>(自动检查)"]
    TEST --> AUDIT

    REVIEW --> FINAL["✅ 最终代码"]

    style LLM fill:#60a5fa,color:#000
    style REVIEW fill:#f87171,color:#000
    style FINAL fill:#4ade80,color:#000
```

### LLM 在合约开发中的局限

**适合的**：标准化实现（ERC 代币）、模板代码、NatSpec、测试用例
**不适合的**：创新协议设计、Gas 极致优化、安全关键代码、跨合约复杂交互

根本原因：LLM 学习的是公开合约——而公开合约中可能有隐藏的漏洞模式被无意学习。LLM 是加速器，不是自动驾驶仪。

## 面试痛点与核心逻辑

**Q: AI 能写出安全的 Solidity 吗？**
1. 永远不要直接部署 LLM 生成的代码
2. 运行 Slither/Aderyn 静态分析
3. 编写完整的测试（覆盖率 > 95%）
4. 人工回顾安全关键路径
5. 最终通过第三方审计

**Q: .cursorrules 对 Solidity 开发的价值？**
- 统一团队代码风格和模式
- 自动引导 LLM 选择正确的库版本和最佳实践
- 减少 review 时的一致性修正

**Q: LLM 在 Web3 开发中的最佳用例？**
- 生成测试（尤其 fuzz/invariant test）
- 解释复杂协议逻辑
- 生成部署脚本和 CI 配置
- 写文档和 NatSpec
- 不擅长：创新型协议设计、安全关键代码

**核心逻辑**：AI 辅助开发 = 加速器而非自动驾驶仪——LLM 是资深开发者的生产力工具，不是初级开发者的替代品。

## 参考资料

- [GitHub Copilot 文档](https://docs.github.com/en/copilot) — AI 辅助编程工具
- [Cursor IDE 文档](https://docs.cursor.com/) — AI 优先的代码编辑器
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code) — Anthropic 的命令行 AI 编程助手
- [Audit Wizard: AI 安全审计](https://www.auditwizard.io/) — AI 驱动的智能合约安全审计
- [ChainGPT 文档](https://docs.chaingpt.org/) — Web3 专用 AI 开发工具
- [OpenAI Codex](https://openai.com/index/openai-codex/) — OpenAI 代码生成 API
