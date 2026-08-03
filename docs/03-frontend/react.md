# React 在 Web3 dApp 中的应用

## 背景与痛点

React 自 2013 年发布以来，凭借**声明式 UI、组件化、单向数据流**成为 Web 前端的主流框架。在 Web3 生态中，React 几乎是 dApp 前端的唯一选择——wagmi、RainbowKit、ConnectKit 等核心库全是 React-first。但随着 dApp 的复杂度增长，React 本身的一些痛点也被放大：

- **客户端渲染 (CSR) 的 SEO 困境**：纯 React SPA 对搜索引擎不友好，dApp 的 Landing Page 需要 SEO 但功能页需要钱包交互，传统 React 无法兼顾
- **状态管理的碎片化**：Redux 的样板代码过多、Context 的性能问题、Zustand 的中间件选择——dApp 需要处理链上数据（异步、不可变、多链）与传统 UI 状态的混合
- **Hooks 的心智模型**：`useEffect` 的依赖数组陷阱、`useMemo`/`useCallback` 的过度优化、自定义 Hook 的封装边界——在异步链上交互场景中这些陷阱被放大
- **React 18/19 的并发特性**：Suspense、Transitions、Server Components 改变了渲染模型，但 Web3 库（wagmi、ethers）对这些新特性的支持参差不齐

## React 学习路径图

```mermaid
graph TD
    JSX["📝 JSX 语法"] --> COMP["🧩 组件化"]
    COMP --> HOOKS["🪝 Hooks 核心"]
    COMP --> LIFE["🔄 生命周期"]
    
    HOOKS --> STATE["useState<br/>状态管理"]
    HOOKS --> EFFECT["useEffect<br/>副作用"]
    HOOKS --> MEMO["useMemo / useCallback<br/>性能优化"]
    HOOKS --> REF["useRef<br/>DOM 引用"]
    HOOKS --> CUSTOM["自定义 Hooks<br/>逻辑复用"]
    
    STATE --> CONTEXT["Context API<br/>全局状态"]
    CUSTOM --> CHAIN["封装链上逻辑<br/>useTokenBalance"]
    
    COMP --> ERROR["Error Boundary<br/>错误处理"]
    
    JSX --> FIBER["⚡ Fiber 架构"]
    FIBER --> RECONCILE["协调算法 Diff"]
    FIBER --> PRIORITY["优先级调度"]
    FIBER --> CONCURRENT["并发渲染"]

    style JSX fill:#fde68a,stroke:#f59e0b,color:#92400e
    style COMP fill:#60a5fa,stroke:#3b82f6,color:#1e3a5f
    style HOOKS fill:#a78bfa,stroke:#7c3aed,color:#fff
    style FIBER fill:#4ade80,stroke:#16a34a,color:#166534
    style CHAIN fill:#f97316,stroke:#ea580c,color:#7c2d12
```

> 📖 **学习路径解读**：JSX → 组件化（理解声明式 UI）→ Hooks（现代 React 的核心）→ Fiber（理解底层渲染机制）。Web3 dApp 开发者还需掌握自定义 Hook 封装链上逻辑。实线为学习依赖，虚线为并行推进。

## 核心模块

### 1. 函数组件与 Hooks 基础

```tsx
// React 的核心：状态驱动的声明式 UI
import { useState, useEffect } from "react";

function WalletStatus() {
  const [address, setAddress] = useState<string | null>(null);
  const [balance, setBalance] = useState<bigint>(0n);

  useEffect(() => {
    // 连接钱包（仅客户端）
    if (typeof window === "undefined") return;
    if (!window.ethereum) return;

    window.ethereum.request({ method: "eth_requestAccounts" })
      .then((accounts: string[]) => setAddress(accounts[0]));

    // 监听账户切换
    window.ethereum.on("accountsChanged", (accounts: string[]) => {
      setAddress(accounts[0] || null);
    });

    return () => {
      window.ethereum?.removeAllListeners?.("accountsChanged");
    };
  }, []);

  // 当地址变化时重新获取余额
  useEffect(() => {
    if (!address) return;
    window.ethereum
      ?.request({ method: "eth_getBalance", params: [address, "latest"] })
      .then((bal: string) => setBalance(BigInt(bal)));
  }, [address]);

  return (
    <div>
      {address ? (
        <p>Connected: {address.slice(0, 6)}...{address.slice(-4)}</p>
      ) : (
        <p>Not connected</p>
      )}
      {balance > 0n && <p>Balance: {balance.toString()} wei</p>}
    </div>
  );
}
```

### 2. useRef 与 DOM 操作

```tsx
import { useRef, useEffect } from "react";

function TransactionMonitor() {
  const logRef = useRef<HTMLDivElement>(null);

  // 自动滚动到最新日志
  useEffect(() => {
    if (logRef.current) {
      logRef.current.scrollTop = logRef.current.scrollHeight;
    }
  });

  return (
    <div ref={logRef} className="h-64 overflow-y-auto">
      {/* 交易日志自动滚动到底部 */}
    </div>
  );
}
```

### 3. useMemo 与 useCallback — 避免不必要的重渲染

```tsx
import { useMemo, useCallback } from "react";
import { formatEther } from "viem";

function TokenList({ balances }: { balances: Record<string, bigint> }) {
  // 缓存格式化结果，避免每次渲染都重新计算
  const formatted = useMemo(
    () =>
      Object.entries(balances).map(([token, bal]) => ({
        token,
        balance: formatEther(bal),
      })),
    [balances] // 只有 balances 变化时才重新计算
  );

  const handleClick = useCallback((token: string) => {
    // 稳定的函数引用，不会导致子组件不必要的重渲染
    console.log("Selected:", token);
  }, []);

  return (
    <ul>
      {formatted.map(({ token, balance }) => (
        <li key={token} onClick={() => handleClick(token)}>
          {token}: {balance}
        </li>
      ))}
    </ul>
  );
}
```

### 4. 自定义 Hook — 封装链上逻辑

```tsx
// hooks/useTokenBalance.ts
import { useState, useEffect, useCallback } from "react";
import { createPublicClient, http } from "viem";
import { mainnet } from "viem/chains";

const client = createPublicClient({
  chain: mainnet,
  transport: http(),
});

export function useTokenBalance(
  tokenAddress: `0x${string}`,
  userAddress: `0x${string}` | undefined
) {
  const [balance, setBalance] = useState<bigint>(0n);
  const [loading, setLoading] = useState(false);

  const fetchBalance = useCallback(async () => {
    if (!userAddress) return;
    setLoading(true);
    try {
      const bal = await client.readContract({
        address: tokenAddress,
        abi: [{ name: "balanceOf", type: "function", inputs: [{ type: "address" }], outputs: [{ type: "uint256" }], stateMutability: "view" }],
        functionName: "balanceOf",
        args: [userAddress],
      });
      setBalance(bal as bigint);
    } finally {
      setLoading(false);
    }
  }, [tokenAddress, userAddress]);

  useEffect(() => { fetchBalance(); }, [fetchBalance]);

  return { balance, loading, refetch: fetchBalance };
}
```

### 5. Context API — 全局状态共享

```tsx
// context/ChainContext.tsx
import { createContext, useContext, useState, ReactNode } from "react";

interface ChainContextType {
  chainId: number;
  setChainId: (id: number) => void;
}

const ChainContext = createContext<ChainContextType | null>(null);

export function ChainProvider({ children }: { children: ReactNode }) {
  const [chainId, setChainId] = useState(1);

  return (
    <ChainContext.Provider value={{ chainId, setChainId }}>
      {children}
    </ChainContext.Provider>
  );
}

export function useChain() {
  const ctx = useContext(ChainContext);
  if (!ctx) throw new Error("useChain must be used within ChainProvider");
  return ctx;
}
```

### 6. Error Boundary — 优雅处理链上错误

```tsx
import { Component, ReactNode } from "react";

interface Props { children: ReactNode; fallback?: ReactNode; }
interface State { hasError: boolean; error?: Error; }

export class Web3ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="p-4 bg-red-50 border border-red-200 rounded">
          <h3>Something went wrong</h3>
          <p className="text-sm text-red-600">{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Retry
          </button>
        </div>
      );
    }
    return this.props.children;
  }
}
```

## 核心原理

### React 的协调算法 (Reconciliation) 与 Fiber 架构

React 的核心是 **虚拟 DOM (Virtual DOM)** + **Diff 算法** + **Fiber 协调器** 三位一体：

```mermaid
graph LR
    A["JSX Code"] --> B["Virtual DOM Tree"]
    B --> C["Fiber Reconciler"]
    C --> D{"Diff Check"}
    D -->|"changed"| E["Mark Effects"]
    D -->|"no change"| F["Skip"]
    E --> G["Commit to Real DOM"]
    
    style C fill:#7c3aed,color:#fff
    style G fill:#4ade80,color:#000
```

> 流程：JSX → 虚拟 DOM → Fiber 协调器 Diff 对比 → 标记变更 → 提交真实 DOM

**Fiber 架构的核心创新**：

1. **可中断渲染**：Fiber 将渲染工作拆成小单元（Fiber 节点），每个单元执行后检查是否有更高优先级的任务（如用户输入）。链上数据请求完成时可以中断低优先级的 UI 更新先渲染新数据

2. **双缓冲树**：current 树（当前屏幕显示的）和 workInProgress 树（正在构建的）。组件渲染在 workInProgress 树上进行，完成后一次性替换——这保证了 UI 的一致性

3. **优先级调度**：
   - 用户交互（点击、输入）→ 最高优先级
   - 数据更新（余额变化、价格更新）→ 默认优先级
   - 动画 → 过渡优先级（useTransition）

### 为什么 React 是 dApp 的首选？

```mermaid
graph TD
    subgraph Web2["Web2 Pattern"]
    A["User Action"] --> B["API Request"]
    B --> C["Update State"]
    C --> D["Re-render UI"]
    end
    
    subgraph Web3["Web3 dApp Pattern"]
    E["User Sign"] --> F["Send TX"]
    F --> G["Wait Confirm"]
    G --> H["Update Onchain State"]
    H --> I["Event Emitted"]
    I --> J["Update UI"]
    end
    
    style D fill:#60a5fa,color:#000
    style J fill:#4ade80,color:#000
```

> Web3 dApp 数据流：签名 → 发交易 → 等待确认（异步不可预测）→ 事件驱动更新 UI。React 声明式模型天然匹配。

dApp 的数据流是**异步 + 不可预测**的：一笔交易可能在几秒到几分钟内确认，可能成功也可能失败，可能被另一个交易替换（nonce 竞争）。React 的声明式模型天然适合这种场景——UI 由状态驱动，而不是由命令式的 DOM 操作驱动，开发者只需关注"状态是什么"而不是"怎么更新 DOM"。

### Hooks 的执行模型与闭包陷阱

```mermaid
sequenceDiagram
    R->>H: Render 1
    H->>C: capture state 0
    R->>H: Render 2
    H->>C: capture state 1
    R->>H: Render 3
    H->>C: use snapshot
```

> 每次渲染创建新的闭包快照。Render 1 中 state=0，即使后续 state 变成 1，Render 1 的闭包永远看到 0。这就是为什么 useEffect 中的 setInterval 读到旧值 — 它捕获的是创建时的快照。

这解释了为什么 `useEffect` 中的 `setInterval` 读到的是旧值——它捕获的是创建时的 state 快照，而非最新的 state。

## 面试痛点与核心逻辑

### Q1: 为什么 useEffect 中直接写 async 函数不行？

**核心逻辑**：`useEffect` 的回调期望返回 `void` 或一个清理函数。async 函数总是返回 `Promise`，React 无法区分 "这是一个需要清理的 subscription" 还是 "这是一个异步操作"。正确做法是在 `useEffect` 内部定义 async 函数并立即调用。

### Q2: 什么情况下 useCallback/useMemo 反而降低性能？

**核心逻辑**：两者本身有开销——需要存储依赖数组、进行浅比较。如果包裹的函数本身计算量小、依赖变化频繁、或子组件没有 `React.memo`，则缓存开销 > 收益。经验法则：只有当子组件明确使用 `React.memo` 且 props 是引用类型时才用 `useCallback`。

### Q3: useState 的更新为什么是异步的？

**核心逻辑**：React 批量更新（batching）——同一个事件处理函数中的多次 `setState` 会被合并为一次渲染。这避免了不必要的中间态渲染。在 React 18+ 中，所有更新（包括 setTimeout、Promise 回调）都会被批量处理。

### Q4: 为什么 dApp 不适合用 Context 做全局 state？

**核心逻辑**：Context 的 value 变化会导致所有消费者重渲染，没有 selector 机制。对于高频变化的链上数据（价格、余额），Context 会造成大量不必要的渲染。Zustand/Jotai 提供基于 selector 的精确订阅——只有使用了变化部分的组件才重渲染。

### Q5: React.memo 和 useMemo 的区别？

**核心逻辑**：`React.memo` 是组件级别的缓存（对比 props 浅比较），`useMemo` 是值级别的缓存（在组件内部）。`React.memo` 防止父组件渲染导致的子组件重渲染，`useMemo` 防止组件内部重复计算。

## 参考资料

- [React 官方文档](https://react.dev/) — React 核心概念、Hooks、API 参考
- [React Hooks 完整指南](https://react.dev/reference/react/hooks) — 全部内置 Hooks 的使用说明
- [useEffect 完全指南](https://overreacted.io/a-complete-guide-to-useeffect/) — Dan Abramov 的经典文章
- [React Fiber 架构](https://github.com/acdlite/react-fiber-architecture) — Fiber 协调器的设计文档
- [React 18 并发特性](https://react.dev/blog/2022/03/29/react-v18) — Concurrent React 的官方发布说明
- [Why Do React Hooks Rely on Call Order?](https://overreacted.io/why-do-hooks-rely-on-call-order/) — Hooks 调用顺序依赖的原理
- [Thinking in React](https://react.dev/learn/thinking-in-react) — React 官方组件设计思维指南
