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

### 🔥🔥🔥🔥🔥 Q1：React 的 Virtual DOM 和 Fiber 架构是什么？为什么需要 Fiber？（高频⭐⭐⭐⭐⭐）

**核心逻辑**：Virtual DOM 是真实 DOM 的 JS 对象映射。React 的 reconciliation（协调）过程对比新旧 Virtual DOM 树找到差异，然后批量更新真实 DOM。

但 React 15 的 Stack Reconciler 是同步递归的——一旦开始 diff 就不能中断，复杂组件树的 diff 可能阻塞主线程 200ms+，导致掉帧。

React 16 引入 Fiber 架构的核心创新：
- **可中断的异步渲染**：Fiber 节点构成链表，diff 过程可被暂停、恢复、丢弃
- **双缓冲**：current tree（屏幕上显示的）和 workInProgress tree（正在构建的），互不干扰
- **优先级调度**：用户输入 > 动画 > 数据更新，高优先级任务可打断低优先级

Fiber 节点结构：`{ type, key, child, sibling, return, stateNode, effectTag, pendingProps, memoizedProps, ... }`

Render Phase（构建 Fiber 树，可中断）vs Commit Phase（更新 DOM，不可中断）。这就是 React "并发模式"的底层基础。

```mermaid
graph TD
    subgraph Stack["React 15 Stack Reconciler"]
        S1["递归遍历 Virtual DOM"] --> S2["同步执行 diff"]
        S2 --> S3["不可中断"]
        S3 --> S4["长任务阻塞主线程 ❌"]
    end

    subgraph Fiber["React 16+ Fiber Reconciler"]
        F1["遍历 Fiber 节点链表"] --> F2["可中断的增量渲染"]
        F2 --> F3{"时间切片检查<br/>shouldYield()"}
        F3 -->|"剩余时间"| F4["继续渲染"]
        F3 -->|"时间不足"| F5["暂停，让出主线程"]
        F5 --> F6["恢复后继续 ✅"]
    end

    style Stack fill:#f87171,color:#000
    style Fiber fill:#4ade80,color:#000
```

### 🔥🔥🔥🔥🔥 Q2：React Hooks 的底层实现原理？useState 是如何记住状态的？（高频⭐⭐⭐⭐⭐）

**核心逻辑**：Hooks 不是魔法——它们依赖**调用顺序**。React 内部为每个 Fiber 节点维护一个 hooks 链表。每次渲染时，React 按顺序遍历这个链表：

```
Fiber Node
  └── memoizedState (hooks 链表头)
        ├── Hook 1 (useState) → { queue, memoizedState, next }
        ├── Hook 2 (useEffect) → { create, destroy, deps, next }
        └── Hook 3 (useRef) → { memoizedState: { current }, next }
```

这就是为什么 Hooks 不能放在条件语句中——打乱调用顺序会破坏链表对应关系。

useState 每次 setState 并不是立即更新——它将更新加入 queue，在下一次渲染时处理。这就是为什么连续两次 `setCount(count + 1)` 只增加 1（两次更新都基于同一个闭包中的 count 值）。

`useEffect` 的回调期望返回 `void` 或一个清理函数——async 函数总是返回 `Promise`，React 无法区分 "需要清理的 subscription" 和 "异步操作"。正确做法是内部定义 async 函数并立即调用。`useCallback`/`useMemo` 本身有开销（存储依赖数组、浅比较），当依赖变化频繁或子组件没有 `React.memo` 时，缓存开销 > 收益。

```mermaid
sequenceDiagram
    participant R as React Render
    participant F as Fiber Node
    participant H as Hooks List

    R->>F: beginWork(fiber)
    F->>H: hookIndex = 0
    loop 按调用顺序遍历
        H->>H: Hook[hookIndex]
        Note over H: useState: 读取 memoizedState
        Note over H: useEffect: 对比 deps
        H->>H: hookIndex++
    end
    H-->>F: 返回最新 state
    F-->>R: 生成新 Fiber 树
```

### 🔥🔥🔥🔥 Q3：React 18 的 Automatic Batching 和之前有什么不同？（高频⭐⭐⭐⭐）

**核心逻辑**：React 17 只在事件处理函数中批量更新（因为 SyntheticEvent 在函数结束时调用 `batchedUpdates`）。但在 setTimeout、Promise、原生事件回调中，每次 setState 都触发独立渲染。

React 18 引入了 Automatic Batching——所有更新（不管在什么上下文中）都被批量处理，只触发一次渲染。实现原理是用 `createRoot` 替代 `ReactDOM.render`，所有更新都进入同一个调度队列。

这就是为什么 `useState` 的更新是"异步"的——不是真的异步，而是 React 将多次 setState 合并到一次渲染中，避免不必要的中间态渲染，提升性能。

例外：`ReactDOM.flushSync()` 可以强制同步刷新（不批量）。

### 🔥🔥🔥🔥 Q4：React 的合成事件（SyntheticEvent）和事件委托机制？（高频⭐⭐⭐⭐）

**核心逻辑**：React 没有直接把事件绑定到 DOM 元素上——而是绑定到 root 节点（React 17 以前是 document）。所有事件通过**事件委托**冒泡到 root，React 用 Fiber 树模拟捕获-冒泡流程。

目的：(1) 跨浏览器兼容（抹平不同浏览器事件差异），(2) 性能优化（一个事件处理器 vs N 个），(3) 与 Fiber 架构集成。

注意 React 17 将事件委托从 document 改为 root 节点——这样多个 React 实例（微前端）不会互相干扰。

### 🔥🔥🔥 Q5：React 的 key 属性在 diff 算法中的作用？（中频⭐⭐⭐）

**核心逻辑**：React 的 diff 算法 (reconciliation) 采用三层策略：
1. **Tree Diff**：跨层级移动视为删除+创建（不尝试复用）
2. **Component Diff**：同类型组件复用实例，不同类型直接替换
3. **Element Diff**：同级子节点通过 key 识别

没有 key 时，React 按索引对比——插入新节点会导致后续所有节点重建。有 key 时，React 按 key 匹配——只移动/插入变化的节点。

这就是为什么不能用 index 作为 key：排序操作后，索引对应的元素变了，key 失去意义。

### 🔥🔥🔥🔥 Q6：React 的性能优化策略全览（高频⭐⭐⭐⭐）

**核心逻辑**：从三个层面：
1. **避免不必要的渲染**：`React.memo`、`useMemo`、`useCallback`、`shouldComponentUpdate`
2. **减少渲染开销**：虚拟列表（react-window）、懒加载（`React.lazy` + `Suspense`）、代码分割
3. **优化渲染过程**：`useTransition`（标记低优先级更新）、`useDeferredValue`（延迟值更新）

`React.memo` 是组件级别的缓存（对比 props 浅比较），`useMemo` 是值级别的缓存（在组件内部）。`React.memo` 防止父组件渲染导致的子组件重渲染，`useMemo` 防止组件内部重复计算。

```mermaid
graph TD
    A["组件渲染"] --> B{"props/state 变化频繁?"}
    B -->|"是"| C{"计算开销大?"}
    B -->|"否"| Z["✅ 无需优化"]
    C -->|"是"| D["useMemo / useCallback"]
    C -->|"否"| E{"子组件重渲染多?"}
    E -->|"是"| F["React.memo + useCallback"]
    E -->|"否"| Z
    D --> G{"列表渲染?"}
    F --> G
    G -->|"是"| H["虚拟列表 react-window"]
    G -->|"否"| I{"数据更新优先级低?"}
    H --> I
    I -->|"是"| J["useTransition / useDeferredValue"]
    I -->|"否"| K["✅ 当前策略足够"]

    style A fill:#7c3aed,color:#fff
    style Z fill:#4ade80,color:#000
    style K fill:#4ade80,color:#000
    style D fill:#f59e0b,color:#000
    style F fill:#f59e0b,color:#000
    style H fill:#60a5fa,color:#000
    style J fill:#a78bfa,color:#000
```

### 🔥🔥🔥 Q7：为什么 React 采用单向数据流？和 Vue 的双向绑定对比？（中频⭐⭐⭐）

**核心逻辑**：单向数据流 = state → UI。数据变化 → 重新渲染 → 新 UI。优势：可预测、易调试（任何时刻的 UI 由 state 唯一确定）。Vue 的 `v-model` 是语法糖——底层也是单向的，只是自动帮你绑定了 update 事件。

### 🔥🔥🔥🔥 Q8：为什么 dApp 不适合用 Context 做全局 state？（Web3 高频⭐⭐⭐⭐）

**核心逻辑**：Context 的 value 变化会导致所有消费者重渲染，没有 selector 机制。对于高频变化的链上数据（价格、余额），Context 会造成大量不必要的渲染。Zustand/Jotai 提供基于 selector 的精确订阅——只有使用了变化部分的组件才重渲染。

## 参考资料

- [React 官方文档](https://react.dev/) — React 核心概念、Hooks、API 参考
- [React Hooks 完整指南](https://react.dev/reference/react/hooks) — 全部内置 Hooks 的使用说明
- [useEffect 完全指南](https://overreacted.io/a-complete-guide-to-useeffect/) — Dan Abramov 的经典文章
- [React Fiber 架构](https://github.com/acdlite/react-fiber-architecture) — Fiber 协调器的设计文档
- [React 18 并发特性](https://react.dev/blog/2022/03/29/react-v18) — Concurrent React 的官方发布说明
- [Why Do React Hooks Rely on Call Order?](https://overreacted.io/why-do-hooks-rely-on-call-order/) — Hooks 调用顺序依赖的原理
- [Thinking in React](https://react.dev/learn/thinking-in-react) — React 官方组件设计思维指南
