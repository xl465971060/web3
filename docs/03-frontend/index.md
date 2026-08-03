# 前端开发学习路径

Web3 前端栈融合了传统前端工程化能力与链上交互逻辑。本模块从基础三件套（JavaScript/CSS）出发，经 TypeScript 类型体操，到 React + Next.js 全栈框架，再深入 Web3 专属库（ethers/viem、wagmi、钱包连接、交易管理），最终覆盖 SSR 多链适配。帮你建立从 "hello world" 到生产级 dApp 的完整前端能力。

---

## 学习路径图

```mermaid
graph TD
    JS["📜 JavaScript<br/><small>ES6+ · 异步 · 闭包</small>"]
    CSS["🎨 CSS<br/><small>布局 · 响应式 · Tailwind</small>"]
    TS["💎 TypeScript 进阶<br/><small>泛型 · 类型体操 · 工具类型</small>"]
    REACT["⚛️ React 核心<br/><small>Hooks · Fiber · 状态驱动</small>"]
    NEXT["▲ Next.js 全栈框架<br/><small>App Router · RSC · API Routes</small>"]
    STATE["🗄️ 状态管理<br/><small>Zustand · Jotai · Context</small>"]
    UI["🖼️ UI 框架<br/><small>Tailwind · shadcn/ui · Radix</small>"]
    ETH_VIEM["🔌 ethers.js / viem<br/><small>RPC · ABI · 合约交互</small>"]
    WAGMI["🪝 wagmi Hooks<br/><small>React Hooks · 缓存 · 多链</small>"]
    WALLET["👛 钱包连接<br/><small>RainbowKit · Web3Modal</small>"]
    TX["✍️ 交易与签名<br/><small>send · wait · speedup · cancel</small>"]
    SSR["🌐 SSR / SSG<br/><small>Hydration · ISR · 多链数据</small>"]
    MULTI["🔗 多链切换<br/><small>Chain Config · RPC 切换</small>"]

    JS --> TS
    JS --> REACT
    CSS --> UI
    TS --> REACT
    TS --> NEXT
    REACT --> NEXT
    REACT --> STATE
    REACT --> UI
    NEXT --> SSR

    REACT --> ETH_VIEM
    ETH_VIEM --> WAGMI
    WAGMI --> WALLET
    WAGMI --> TX
    TX --> SSR
    TX --> MULTI

    style JS fill:#fde68a,stroke:#f59e0b,color:#92400e
    style CSS fill:#fde68a,stroke:#f59e0b,color:#92400e
    style TS fill:#a78bfa,stroke:#7c3aed,color:#4c1d95
    style REACT fill:#60a5fa,stroke:#3b82f6,color:#1e3a5f
    style NEXT fill:#4ade80,stroke:#22c55e,color:#166534
    style ETH_VIEM fill:#f97316,stroke:#ea580c,color:#7c2d12
    style WAGMI fill:#f97316,stroke:#ea580c,color:#7c2d12
```

> 🔑 **实线箭头 = 前置依赖**：被指向的节点依赖箭头来源的知识。**橙色节点 = dApp 专属**（ethers/viem、wagmi、钱包、交易）——只在 Web3 前端中出现。

**路径解读**：

| 层级 | 包含文章 | 角色 | 前置依赖 |
|------|---------|------|----------|
| 🟡 **基础层** | JavaScript、CSS | 前端入场券，所有后续技术的基石 | 无 |
| 🟣 **核心层** | TypeScript、React | 现代 dApp 开发语言 + 框架 | JS + CSS |
| 🟢 **框架层** | Next.js、状态管理、UI 框架 | 全栈能力 + 工程化 + 呈现 | React + TS |
| 🟠 **dApp 层** | ethers/viem、wagmi、钱包连接、交易签名 | 链上交互完整链路 | React + Next.js |
| 🔵 **进阶层** | SSR/SSG、多链切换 | 生产级 dApp 必备优化 | dApp 层所有文章 |

---

## 建议学习顺序

| 序号 | 文章 | 预计阅读 | 难度 | 面试频率 |
|:---:|------|:------:|:---:|:---:|
| 1 | [JavaScript 基础](./javascript) | ~60 min | ⭐⭐ | 🔥🔥🔥 |
| 2 | [CSS 与布局](./css) | ~45 min | ⭐⭐ | 🔥🔥 |
| 3 | [TypeScript 进阶](./typescript) | ~60 min | ⭐⭐⭐ | 🔥🔥🔥🔥 |
| 4 | [React 核心](./react) | ~75 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 5 | [Next.js 全栈框架](./nextjs) | ~60 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥 |
| 6 | [状态管理](./state-management) | ~40 min | ⭐⭐⭐ | 🔥🔥🔥 |
| 7 | [UI 框架](./ui-frameworks) | ~35 min | ⭐⭐ | 🔥🔥 |
| 8 | [ethers.js / viem](./ethers-viem) | ~60 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 9 | [wagmi Hooks](./wagmi) | ~50 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥🔥 |
| 10 | [钱包连接](./wallet-connect) | ~40 min | ⭐⭐⭐ | 🔥🔥🔥🔥 |
| 11 | [交易与签名](./transactions) | ~50 min | ⭐⭐⭐⭐ | 🔥🔥🔥🔥 |
| 12 | [SSR / SSG](./ssr-ssg) | ~40 min | ⭐⭐⭐⭐ | 🔥🔥🔥 |
| 13 | [多链切换](./multichain) | ~35 min | ⭐⭐⭐ | 🔥🔥🔥 |

---

## 各文章重点提示

### 1. 📜 JavaScript 基础 → [阅读全文](./javascript)

**为什么先学这个**：Web3 前端本质是 JS 前端 + 链上 SDK。Promise/async-await 是链上异步交互的基础，闭包是 React Hooks 的心智前置。

核心知识点：
- **ES6+ 特性**：箭头函数、解构、模板字符串、展开运算符、可选链 `?.`
- **异步编程**：Promise 链、async/await、事件循环（macro task vs micro task）
- **闭包与作用域**：词法作用域、闭包陷阱——Hooks 的每次渲染都是闭包快照
- **模块化**：ESM（`import`/`export`）vs CommonJS（`require`）

> 🎯 **面试高频**：事件循环机制（call stack → micro task → macro task），`Promise.all` vs `Promise.allSettled`，闭包的内存泄漏与避免。

---

### 2. 🎨 CSS 与布局 → [阅读全文](./css)

**为什么需要**：dApp 用户体验高度依赖 UI 呈现。现代 dApp 几乎标配 Tailwind CSS，而理解 Flexbox/Grid 是驾驭 CSS 框架的前提。

核心知识点：
- **Flexbox**：主轴/交叉轴、`justify-content` / `align-items` / `flex-grow`
- **Grid**：`grid-template-columns` / `grid-template-areas`，响应式布局
- **Tailwind CSS**：原子化 class、`@apply` 抽取组件、dark mode、响应式前缀（`sm:` / `md:` / `lg:`）
- **CSS 变量与主题**：`--primary` / `--radius`，shadcn/ui 的 theaming 体系

> 🎯 **面试高频**：Flexbox 和 Grid 各自适用场景？Tailwind 的 `@layer` 有什么用？CSS 特异度计算规则？

---

### 3. 💎 TypeScript 进阶 → [阅读全文](./typescript)

**前置依赖**：JavaScript（TS 是 JS 的超集，必须先理解 JS 的动态类型）

核心知识点：
- **泛型 (Generics)**：约束型泛型、条件类型 `T extends U ? X : Y`、映射类型
- **类型体操**：`Pick` / `Omit` / `Partial` / `Required` / `Record` / `ReturnType` / `Awaited`
- **`as const` + ABI 推断**：viem 的核心魔法——`as const` 让合约 ABI 字面量类型穿透到返回值
- **类型守卫与断言**：`is` 关键字、`satisfies` 运算符（TS 4.9+）

> 🎯 **面试高频**：`type` vs `interface` 的区别？`unknown` vs `any`？`infer` 关键字的使用场景？什么是 distributive conditional types？

---

### 4. ⚛️ React 核心 → [阅读全文](./react)

**前置依赖**：JavaScript + TypeScript

核心知识点：
- **Hooks 模型**：`useState` / `useEffect` / `useRef` / `useMemo` / `useCallback` 的执行模型
- **Fiber 架构**：可中断渲染、优先级调度（用户交互 > 数据更新 > 动画）
- **闭包陷阱**：每次渲染是状态快照，`useEffect` 中的 `setInterval` 读到旧值
- **Error Boundary + Suspense**：优雅处理链上异步错误

> 🎯 **面试高频**：为什么 `useEffect` 不能直接 async？`React.memo` 和 `useMemo` 区别？Fiber 的双缓冲树机制？

---

### 5. ▲ Next.js 全栈框架 → [阅读全文](./nextjs)

**前置依赖**：React + TypeScript

核心知识点：
- **App Router**：Server Components (RSC) vs Client Components（`"use client"` 边界）
- **数据获取**：`fetch` 缓存策略（`force-cache` / `no-store` / `revalidate`）、Server Actions
- **Dynamic Routes**：`[param]` / `[...slug]`、`generateStaticParams`
- **API Routes**：Route Handlers + Edge Runtime

> 🎯 **面试高频**：RSC 和 Client Component 的执行边界？`"use client"` 标记后组件在哪里渲染？ISR（Incremental Static Regeneration）原理？

---

### 6. 🗄️ 状态管理 → [阅读全文](./state-management)

**前置依赖**：React

核心知识点：
- **Zustand**：极简 API、selector 精确订阅、中间件（`persist` / `devtools`）
- **Jotai**：原子化状态、`atomWithStorage` 持久化
- **Context API 的限制**：value 变化导致所有消费者重渲染（无 selector 机制）
- **链上数据缓存**：staleTime / gcTime、乐观更新

> 🎯 **面试高频**：Zustand vs Redux 的本质区别？为什么 dApp 不建议用 Context 做全局 state？Jotai 的原子依赖追踪如何避免不必要渲染？

---

### 7. 🖼️ UI 框架 → [阅读全文](./ui-frameworks)

**前置依赖**：React + CSS

核心知识点：
- **shadcn/ui**：复制源码而非 npm 依赖的哲学、Radix 无头组件基础、theaming (CSS variables)
- **Tailwind CSS**：原子化 class 的工程化实践、`cn()` 合并 class
- **组件设计**：复合组件模式（Compound Components）、受控/非受控
- **响应式布局**：Mobile-first、断点策略

> 🎯 **面试高频**：shadcn/ui 为什么是"复制代码"而不是 `npm install`？Radix 的无头组件模式好在哪里？`cn()` 和 `classNames()` 的区别？

---

### 8. 🔌 ethers.js / viem → [阅读全文](./ethers-viem)

**前置依赖**：React + TypeScript（理解 ABI 和类型推断）

核心知识点：
- **Provider vs Signer**：只读 vs 可写、JSON-RPC 封装
- **合约交互**：`readContract` / `writeContract`、ABI 类型安全
- **viem 的 `as const`**：ABI 字面量类型 → 函数签名自动补全
- **Multicall**：批量读取，减少 RPC 请求
- **ethers v5 → v6 → viem**：生态迁移路径

> 🎯 **面试高频**：`eth_call` vs `eth_sendTransaction` 的本质区别？viem 为什么比 ethers 快？ABI 的 function selector 如何计算？

---

### 9. 🪝 wagmi Hooks → [阅读全文](./wagmi)

**前置依赖**：ethers/viem + React

核心知识点：
- **架构分层**：React Hooks → `@wagmi/core`（Vanilla JS）→ viem Actions
- **核心 Hooks**：`useAccount` / `useReadContract` / `useWriteContract` / `useWaitForTransactionReceipt`
- **缓存策略**：React Query 的 staleTime / gcTime、乐观更新 (Optimistic Update)
- **Cookie 水化**：SSR 场景的 wagmi 状态同步机制

> 🎯 **面试高频**：`useSimulateContract` 为什么在 `useWriteContract` 之前调用？wagmi v2 为什么从 ethers 切换到 viem？cookie 水化问题的根因与解决？

---

### 10. 👛 钱包连接 → [阅读全文](./wallet-connect)

**前置依赖**：wagmi

核心知识点：
- **RainbowKit**：一键连接 UI、多钱包支持、自定义主题
- **Web3Modal**：WalletConnect v2 集成、多链适配
- **EIP-6963**：多注入钱包发现（MetaMask + Rabby 同时检测）
- **连接状态管理**：reconnectOnMount、断开清理

> 🎯 **面试高频**：WalletConnect v1 vs v2 的协议差异？RainbowKit 如何获取多条链的钱包？EIP-6963 解决了什么问题？

---

### 11. ✍️ 交易与签名 → [阅读全文](./transactions)

**前置依赖**：wagmi + ethers/viem

核心知识点：
- **交易生命周期**：构造 → 模拟 → 签名 → mempool → 打包 → 确认 → 最终性
- **状态机管理**：Stuck → Speed Up、Rejected（4001）、Reverted（status=0）
- **Nonce 管理**：并发交易 nonce 冲突、手动 nonce 赋值
- **EIP-1559**：maxFeePerGas / maxPriorityFeePerGas / baseFee burn

> 🎯 **面试高频**：交易 stuck 如何加速/取消？revert 和 out-of-gas 区别？EIP-1559 的 fee burn 对 ETH 供应的影响？

---

### 12. 🌐 SSR / SSG → [阅读全文](./ssr-ssg)

**前置依赖**：Next.js + 交易管理（理解客户端/服务端边界）

核心知识点：
- **RSC 与 Web3**：Server Components 不能直接用 wagmi/viem（缺 window.ethereum）
- **Hydration Mismatch**：`useAccount().address` 在 SSR 时为 undefined
- **ISR**：链上数据定时更新、`revalidate` 策略
- **SSG + 链上数据**：`generateStaticProps` 获取初始链上状态

> 🎯 **面试高频**：RSC 中如何获取链上数据？hydration mismatch 的常见表现与解法？`"use client"` 的边界如何影响 wagmi？

---

### 13. 🔗 多链切换 → [阅读全文](./multichain)

**前置依赖**：wagmi + 交易管理

核心知识点：
- **Chain Config**：自定义链配置、RPC URL 管理
- **网络切换**：`useSwitchChain`、`switchChain` 自动切换
- **多链数据聚合**：同时从多条链拉取数据、跨链余额查询
- **RPC 容错**：fallback transport、quorum 模式

> 🎯 **面试高频**：如何自定义一条不在 wagmi/chains 中的链？多链余额查询如何聚合？RPC 节点宕机的 fallback 策略？

---

## 面试重点总览

| 考点 | 出现频率 | 关联文章 | 典型问题 |
|------|:---:|------|------|
| React Hooks 闭包陷阱 | ⭐⭐⭐⭐⭐ | [React](./react) | "useEffect 中 setInterval 为什么读到旧值？" |
| viem as const ABI 推断 | ⭐⭐⭐⭐⭐ | [ethers/viem](./ethers-viem) | "viem ABI 类型推断的原理？" |
| 交易生命周期 | ⭐⭐⭐⭐⭐ | [交易签名](./transactions) | "交易 pending 太久怎么处理？" |
| wagmi 缓存策略 | ⭐⭐⭐⭐⭐ | [wagmi](./wagmi) | "staleTime 和 gcTime 对链上数据的区别？" |
| EIP-1559 Gas 机制 | ⭐⭐⭐⭐ | [交易签名](./transactions) | "maxFeePerGas 和 maxPriorityFeePerGas 的区别？" |
| RSC vs Client Components | ⭐⭐⭐⭐ | [Next.js](./nextjs), [SSR/SSG](./ssr-ssg) | "Server Component 如何连接钱包？" |
| useSimulateContract | ⭐⭐⭐⭐ | [wagmi](./wagmi) | "为什么要在 writeContract 之前 simulate？" |
| Nonce 并发管理 | ⭐⭐⭐ | [交易签名](./transactions) | "批量发交易 nonce 冲突怎么解决？" |
| SSG + 多链数据 | ⭐⭐⭐ | [SSR/SSG](./ssr-ssg), [多链](./multichain) | "ISR 如何配合链上数据？" |
| 多钱包发现 (EIP-6963) | ⭐⭐⭐ | [钱包连接](./wallet-connect) | "如何同时检测 MetaMask 和 Rabby？" |

---

## 学习建议

1. **JS/CSS 是地基，不能跳过**：即使你已经会了，快速过一遍确保异步（Promise/async-await）和 Flexbox/Grid 是肌肉记忆
2. **TS + React 是核心双塔**：两篇必须吃透——dApp 层的每个 hook（wagmi）都依赖 TS 泛型推断和 React Hooks 模型
3. **ethers/viem → wagmi 是递进关系**：先理解 vanilla JS 的链交互（ethers/viem），再看 wagmi 的 React 封装——否则只会调 hook 不理解底层
4. **交易管理是所有 dApp 的必答题**：无论什么 dApp（DeFi/NFT/DAO），用户都要发交易——交易状态机是 dApp 前端的核心难题
5. **SSR 和多链是"从能用到好用"的分水岭**：基本功能（React + wagmi）两三天能写出来，但 SSR 的 hydration 问题和多链 RPC 容错需要深入理解
6. **每篇都有 Demo 代码**：在本地 Next.js 项目中实际跑一遍交互流程，比看文档理解深刻 10 倍
