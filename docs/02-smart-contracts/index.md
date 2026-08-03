# 智能合约开发学习路径

智能合约是 Web3 开发的核心。本模块覆盖以太坊生态（Solidity + Foundry/Hardhat）和新兴公链（Solana Anchor + Move），从语法基础到生产级合约设计模式，帮你建立完整的链上开发能力。

---

## 学习路径图

```mermaid
graph TD
    SOL["📝 Solidity 语言<br/><small>类型 · 继承 · 接口 · Yul</small>"]
    DP["🏗️ 合约设计模式<br/><small>代理 · 工厂 · Diamond</small>"]
    OZ["🔐 OpenZeppelin<br/><small>代币 · 权限 · 升级</small>"]
    ERC["📐 ERC 标准大全<br/><small>20/721/1155/4337/6551</small>"]
    FOUNDRY["⚒️ Foundry 框架<br/><small>forge · cast · anvil</small>"]
    HARDHAT["🧢 Hardhat 框架<br/><small>任务 · 插件 · 本地网</small>"]
    ANCHOR["🟣 Solana + Anchor<br/><small>PDA · CPI · 并行执行</small>"]
    MOVE["💎 Move 语言<br/><small>资源 · 能力 · Aptos/Sui</small>"]

    SOL --> DP
    SOL --> OZ
    SOL --> ERC
    SOL --> FOUNDRY
    SOL --> HARDHAT
    DP --> OZ
    OZ --> ERC

    ANCHOR -.->|替代路径| SOL
    MOVE -.->|替代路径| SOL

    style SOL fill:#f9a8d4,stroke:#db2777,color:#831843
    style DP fill:#a78bfa,stroke:#7c3aed,color:#4c1d95
    style OZ fill:#67e8f9,stroke:#06b6d4,color:#155e75
    style ERC fill:#fde68a,stroke:#f59e0b,color:#92400e
    style FOUNDRY fill:#86efac,stroke:#22c55e,color:#166534
    style HARDHAT fill:#93c5fd,stroke:#3b82f6,color:#1e3a5f
    style ANCHOR fill:#fca5a5,stroke:#ef4444,color:#7f1d1d
    style MOVE fill:#d8b4fe,stroke:#a855f7,color:#581c87
```

> 🔑 **实线箭头 = 前置依赖**：被指向的节点依赖箭头来源的知识。**虚线箭头 = 替代路径**：可选择 Solana/Move 生态替代以太坊生态。

**路径解读**：
- **主线**：Solidity → 设计模式 / OpenZeppelin / ERC 标准（并行推进）→ Foundry 或 Hardhat（选一个主学）
- **分支**：已入门 EVM 生态后，可拓展 Solana Anchor 或 Move 了解非 EVM 范式
- **工具选择**：Foundry（Solana 原生，测试框架强）和 Hardhat（TypeScript/JS 友好，插件生态丰富）不冲突，建议都了解

---

## 建议学习顺序

| 序号 | 文章 | 预计阅读 | 难度 | 面试频率 |
|:---:|------|:------:|:---:|:---:|
| 1 | [Solidity 语言](./solidity) | ~90 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 2 | [合约设计模式](./design-patterns) | ~60 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥 |
| 2.5 | [合约升级机制深度详解](./upgrades) | ~90 min | ⭐⭐⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 3 | [OpenZeppelin](./openzeppelin) | ~45 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 4 | [ERC 标准大全](./erc-standards) | ~50 min | ⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 5 | [Foundry 框架](./foundry) | ~60 min | ⭐⭐⭐ | 🔥🔥🔥🔥 |
| 6 | [Hardhat 框架](./hardhat) | ~50 min | ⭐⭐ | 🔥🔥🔥 |
| 7 | [Solana + Anchor](./solana-anchor) | ~60 min | ⭐⭐⭐⭐ | 🔥🔥🔥 |
| 8 | [Move 语言](./move) | ~60 min | ⭐⭐⭐⭐ | 🔥🔥 |

---

## 各文章重点提示

### 1. 📝 Solidity 语言 → [阅读全文](./solidity)

**为什么先学这个**：所有 EVM 链的入场券。Solidity 不熟练，后面的一切都无从谈起。

核心知识点：
- **值类型与引用类型**：uint/int/bool/address/bytes vs array/mapping/struct，理解 calldata/memory/storage 三段存储
- **继承体系**：单继承 + 多接口（`is`）、`virtual` / `override`、钻石继承的 C3 线性化顺序
- **低级调用**：`call` / `delegatecall` / `staticcall` 的区别——这是代理模式的基础
- **Yul 汇编**：内联汇编的 Gas 优化场景，`sload`/`sstore` 的手动控制
- **0.8 新特性**：默认溢出检查、自定义错误、`unchecked` 块

> 🎯 **面试高频**：delegatecall 的执行上下文（storage 在代理，逻辑在实现），transfer/send/call 的 Gas 差异，storage slot 冲突检测。

---

### 2. 🏗️ 合约设计模式 → [阅读全文](./design-patterns)

**前置依赖**：Solidity（必须理解 delegatecall 和 storage 布局）

核心知识点：
- **代理模式**：UUPS vs Transparent vs Beacon Proxy 的取舍
- **工厂模式**：CREATE vs CREATE2，地址预测与确定性部署
- **Diamond 标准 (EIP-2535)**：多面代理，绕过合约大小限制
- **提款模式**：Pull over Push 的安全理念
- **检查-效果-交互**：防止重入攻击的黄金法则

> 🎯 **面试高频**：UUPS 和 Transparent 代理的区别？什么时候用 CREATE2？Diamond 的 `fallback` + `delegatecall` 路由机制怎么实现？

---

### 3. 🔐 OpenZeppelin → [阅读全文](./openzeppelin)

**前置依赖**：Solidity + 设计模式（OZ 本身就是设计模式的最佳实践库）

核心知识点：
- **Token 合约**：ERC20 / ERC721 / ERC1155 的即用实现
- **AccessControl**：基于角色的权限管理（RBAC），`DEFAULT_ADMIN_ROLE` → 角色隔离
- **代理升级**：`UUPSUpgradeable` / `TransparentUpgradeable`，初始化器（initializer）替代构造函数
- **Governance**：Governor + TimelockController 的完整治理方案

> 🎯 **面试高频**：OZ 的 `initializer` 为什么不能和 `constructor` 共存？`_disableInitializers()` 的作用是什么？AccessControl 的 `grantRole` vs `_setupRole` 区别？

---

### 4. 📐 ERC 标准大全 → [阅读全文](./erc-standards)

**前置依赖**：Solidity + OpenZeppelin（理解基础代币实现）

核心知识点：
- **代币标准**：ERC20（同质化）、ERC721（NFT）、ERC1155（多代币）、ERC6909（极简多代币）
- **扩展标准**：ERC2612（Permit 离线签名授权）、ERC4626（金库标准）、ERC2981（版税）
- **账户抽象**：ERC4337（UserOperation + Bundler + Paymaster）
- **创新标准**：ERC6551（Token Bound Account，NFT 即钱包）

> 🎯 **面试高频**：ERC20 `approve` + `transferFrom` 的 front-running 风险与 ERC2612 Permit 的解决方案。ERC4337 的 UserOperation 与普通 tx 的结构差异。

---

### 5. ⚒️ Foundry 框架 → [阅读全文](./foundry)

**前置依赖**：Solidity（必须先会写合约才能测）

核心知识点：
- **forge test**：Solidity 原生测试，`assertEq` / `vm.prank` / `vm.expectRevert`，fuzz testing
- **forge script**：Solidity 脚本部署（比 Hardhat 的 JS 脚本更一致——部署和业务用同一种语言）
- **cast**：链上交互 CLI，`cast call` / `cast send` / `cast storage` / `cast abi-encode`
- **anvil**：本地测试节点，fork 主网状态

> 🎯 **面试高频**：Foundry vs Hardhat 选型依据？`forge inspect` 如何查看 storage layout？Fork testing 的原理和 `forge test --fork-url` 如何工作？

---

### 6. 🧢 Hardhat 框架 → [阅读全文](./hardhat)

**前置依赖**：Solidity + TypeScript（可选，但 TS 插件是 Hardhat 的亮点）

核心知识点：
- **Hardhat Runtime Environment (HRE)**：任务系统、插件体系、`hre.ethers`
- **本地网络**：`hardhat node` 的自动挖矿、`evm_mine` / `evm_setNextBlockTimestamp` 手动控制
- **TypeScript 测试**：`@nomicfoundation/hardhat-chai-matchers` + ethers.js，适合前端转合约的开发者
- **插件生态**：`hardhat-deploy`（声明式部署）、`hardhat-gas-reporter`、`@nomicfoundation/hardhat-verify`

> 🎯 **面试高频**：Hardhat console 和 Solidity `console.log` 调试原理？`hardhat_impersonateAccount` 的使用场景？Hardhat 的 `fixture` 快照加速测试是如何实现的？

---

### 7. 🟣 Solana + Anchor → [阅读全文](./solana-anchor)

**前置依赖**：Solidity（理解 EVM 合约模型后，对比 Solana 的差异更深刻）| 前置建议：Rust 基础

核心知识点：
- **账户模型**：程序-账户分离，数据账户的 `owner` 字段，lamports 租金
- **PDA**：Program Derived Address — 程序无需私钥即可"拥有"一个确定性地址
- **CPI**：Cross-Program Invocation — Solana 的合约间调用（类似 delegatecall 但传入账户上下文）
- **Anchor 宏**：`#[account]` / `#[derive(Accounts)]` / `#[program]` 简化开发

> 🎯 **面试高频**：Solana 账户模型与 EVM 合约模型的本质区别？为什么 Solana 能并行执行交易而 EVM 不能？PDA 的 bump seed 怎么算出来的？

---

### 8. 💎 Move 语言 → [阅读全文](./move)

**前置依赖**：Solidity（对比学习效果最佳）| 前置建议：Rust 基础

核心知识点：
- **Resource 类型**：一等公民的资产语义——不可复制、不可隐式丢弃、必须移动
- **四种能力 (abilitites)**：`key` / `store` / `copy` / `drop` 控制结构体的行为
- **模块系统**：`module` + `use` + `friend`（与 Solidity 的 contract + import 对比）
- **Aptos vs Sui**：Aptos Move 的对象转移模型 vs Sui Move 的 object-centric 模型

> 🎯 **面试高频**：Move 的 Resource 模型为什么比 Solidity 的 `mapping` 更安全？Aptos Move 和 Sui Move 的核心差异？Move 的 `acquires` 关键字解决了什么问题？

---

## 面试重点总览

| 考点 | 出现频率 | 关联文章 | 典型问题 |
|------|:---:|------|------|
| delegatecall & 代理模式 | ⭐⭐⭐⭐⭐ | [Solidity](./solidity), [设计模式](./design-patterns) | "UUPS 和 Transparent 代理的本质区别？" |
| Storage Slot 冲突 | ⭐⭐⭐⭐⭐ | [Solidity](./solidity), [设计模式](./design-patterns) | "升级合约后 storage 为什么会错乱？怎么防止？" |
| ERC20 approve 问题 | ⭐⭐⭐⭐⭐ | [ERC 标准](./erc-standards) | "approve + transferFrom 的 race condition 如何解决？" |
| 重入攻击 | ⭐⭐⭐⭐⭐ | [设计模式](./design-patterns), [OpenZeppelin](./openzeppelin) | "检查-效果-交互模式如何防止重入？" |
| CREATE vs CREATE2 | ⭐⭐⭐⭐ | [Solidity](./solidity), [设计模式](./design-patterns) | "CREATE2 的地址如何预计算？有什么应用场景？" |
| OZ 升级机制 | ⭐⭐⭐⭐ | [OpenZeppelin](./openzeppelin) | "initializer vs constructor，为什么代理合约不能用 constructor？" |
| ERC4337 账户抽象 | ⭐⭐⭐⭐ | [ERC 标准](./erc-standards) | "UserOperation 与传统 tx 的结构差异？Bundler 的作用？" |
| Foundry Fuzz Testing | ⭐⭐⭐ | [Foundry](./foundry) | "fuzz 和 invariant 测试的区别？什么时候用哪个？" |
| Solana PDA | ⭐⭐⭐ | [Solana + Anchor](./solana-anchor) | "PDA 如何保证只有程序能签名？bump seed 的作用？" |
| Move Resource 安全 | ⭐⭐⭐ | [Move 语言](./move) | "Resource 为什么不能被复制和丢弃？与 Solidity 的 mapping 相比？" |

---

## 学习建议

1. **Solidity 是必选项，不打折扣**：它是所有 EVM 链的通用语言，面试 80% 的合约问题都基于 Solidity
2. **设计模式和 OZ 同步推进**：读完 Solidity 后，设计模式（理解原理）+ OpenZeppelin（看工程实现）互为补充
3. **Foundry 优先，Hardhat 补充**：Foundry 是当前行业标准，但 Hardhat 在 TypeScript 团队中仍有大量使用——至少要能读懂对方的代码
4. **非 EVM 按需拓展**：Solana 或 Move 选一个深入，不需要两个都学——概念交叉但生态独立
5. **每篇都有 Demo 代码**：在 Remix / Foundry / Anchor / Move CLI 中实际跑一遍，远比看文档有效
