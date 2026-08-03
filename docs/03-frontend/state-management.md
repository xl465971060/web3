# Web3 状态管理：Zustand、Redux Toolkit、Jotai 对比

## 背景与痛点

Web3 前端的状态管理比传统 Web 应用更复杂，因为存在**双源状态**：链上状态（合约数据、余额、交易历史）和 UI 状态（钱包连接态、主题、表单输入）。这些状态有不同的生命周期、更新频率和可靠性要求。

痛点三角：
- **React Context 的过度使用**：初期的 dApp 常把所有状态塞进 Context（`Web3Context`），导致整个组件树在任何一个状态变化时全部重渲染。一个余额轮询就能卡死 UI。
- **链上 vs 链下的一致性**：用户在 Metamask 切换链后，UI 的 `chainId` 需要立即反映，但合约数据需要重新加载——不同状态的更新策略和依赖关系极易出错。
- **缓存失效地狱**：`useBalance` 返回的数据可能因新交易而 stale，但重新请求有速率限制（Infura/Alchemy 按请求计费）。

Redux `extraReducers` 监听钱包事件，Zustand 的轻量 selector，Jotai 的原子化依赖——三种方案映射到 dApp 的不同需求层。理解它们的适用场景是架构设计的基础。

## 核心模块

### 1. Zustand——轻量级状态（推荐用于中小型 dApp）

```typescript
// store/wallet.ts
import { create } from "zustand";
import { persist, subscribeWithSelector } from "zustand/middleware";

interface WalletState {
  address: `0x${string}` | null;
  chainId: number | null;
  isConnected: boolean;
  balance: string | null;

  connect: (address: `0x${string}`, chainId: number) => void;
  disconnect: () => void;
  setBalance: (balance: string) => void;
}

export const useWalletStore = create<WalletState>()(
  persist(
    subscribeWithSelector((set) => ({
      address: null,
      chainId: null,
      isConnected: false,
      balance: null,

      connect: (address, chainId) =>
        set({ address, chainId, isConnected: true }),
      disconnect: () =>
        set({ address: null, chainId: null, isConnected: false, balance: null }),
      setBalance: (balance) => set({ balance }),
    })),
    {
      name: "wallet-storage",  // localStorage key
      partialize: (state) => ({
        // 只持久化需要恢复的字段
        address: state.address,
        chainId: state.chainId,
      }),
    }
  )
);

// 使用 selector 避免不必要的重渲染
function BalanceDisplay() {
  // ✅ 只订阅 balance 字段
  const balance = useWalletStore((s) => s.balance);
  return <span>{balance ?? "0"} ETH</span>;
}

// 订阅变化（副作用）
useWalletStore.subscribe(
  (state) => state.chainId,
  (newChainId, prevChainId) => {
    if (newChainId !== prevChainId) {
      console.log(`Switched from chain ${prevChainId} to ${newChainId}`);
      // 触发数据重新获取
    }
  }
);
```

### 2. Redux Toolkit（RTK Query）——数据获取和缓存

```typescript
// store/api.ts
import { createApi, fakeBaseQuery } from "@reduxjs/toolkit/query/react";
import { createPublicClient, http } from "viem";
import { mainnet } from "viem/chains";

const client = createPublicClient({
  chain: mainnet,
  transport: http(),
});

// 使用 RTK Query 的 fakeBaseQuery（链上数据无传统 HTTP endpoint）
export const blockchainApi = createApi({
  reducerPath: "blockchainApi",
  baseQuery: fakeBaseQuery(),
  endpoints: (builder) => ({
    getBalance: builder.query<bigint, { address: `0x${string}` }>({
      queryFn: async ({ address }) => {
        try {
          const balance = await client.getBalance({ address });
          return { data: balance };
        } catch (error) {
          return { error: { status: "FETCH_ERROR", error: String(error) } };
        }
      },
    }),
    getTokenBalance: builder.query<
      bigint,
      { tokenAddress: `0x${string}`; userAddress: `0x${string}` }
    >({
      queryFn: async ({ tokenAddress, userAddress }) => {
        try {
          const balance = await client.readContract({
            address: tokenAddress,
            abi: erc20Abi,
            functionName: "balanceOf",
            args: [userAddress],
          });
          return { data: balance as bigint };
        } catch (error) {
          return { error: { status: "FETCH_ERROR", error: String(error) } };
        }
      },
    }),
  }),
});

export const { useGetBalanceQuery, useGetTokenBalanceQuery } = blockchainApi;

// 使用
function TokenBalance({ token, user }: { token: `0x${string}`; user: `0x${string}` }) {
  const { data: balance, isLoading, error } = useGetTokenBalanceQuery({ tokenAddress: token, userAddress: user });

  if (isLoading) return <span>Loading...</span>;
  if (error) return <span>Error</span>;
  return <span>{balance?.toString()} tokens</span>;
}
// RTK Query 自动管理缓存、重新获取、loading/error 状态
```

### 3. Jotai——原子化依赖（适合高频交互）

```typescript
// atoms/web3.ts
import { atom } from "jotai";
import { atomWithStorage } from "jotai/utils";

// 基础原子
export const addressAtom = atomWithStorage<`0x${string}` | null>(
  "web3-address",
  null
);
export const chainIdAtom = atomWithStorage<number | null>("web3-chainId", null);

// 派生原子：基于其他原子计算
export const isConnectedAtom = atom((get) => {
  const address = get(addressAtom);
  const chainId = get(chainIdAtom);
  return address !== null && chainId !== null;
});

// 异步派生原子：按需获取数据
export const balanceAtom = atom(async (get) => {
  const address = get(addressAtom);
  const chainId = get(chainIdAtom);
  if (!address || !chainId) return null;

  const client = createPublicClient({
    chain: chainIdToViem(chainId),
    transport: http(),
  });
  return client.getBalance({ address });
});

// 可写原子：同时更新多个状态
export const disconnectAtom = atom(null, (get, set) => {
  set(addressAtom, null);
  set(chainIdAtom, null);
});

// 使用
function WalletWidget() {
  const [address] = useAtom(addressAtom);
  const [chainId] = useAtom(chainIdAtom);
  const [isConnected] = useAtom(isConnectedAtom);
  const [balance] = useAtom(balanceAtom); // 自动根据 address/chainId 重新获取
  const [, disconnect] = useAtom(disconnectAtom);

  // Jotai 的优势：balanceAtom 只在 address 或 chainId 变化时重新计算
  // 其他状态变化不影响它
}
```

### 4. 三种方案对比

| 特性 | Zustand | Redux Toolkit (RTKQ) | Jotai |
|------|---------|---------------------|-------|
| Bundle 大小 | ~1KB | ~12KB | ~3KB |
| 学习曲线 | 低 | 中-高 | 低-中 |
| 缓存/重新获取 | 手动 | 自动（RTK Query） | 手动 (loadable atom) |
| 最佳场景 | 钱包状态、UI 状态 | 数据密集、多 API 端点 | 高频交互、原子依赖 |
| TypeScript | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| 持久化 | persist middleware | persist config | atomWithStorage |
| 选择器 | ✅ selector | ✅ RTKQ selectors | ✅ derived atom |

## 核心原理

### React 渲染优化：从 Context 重渲染到选择器订阅

React Context 在 dApp 中最大的问题是**重渲染传染**——任何值变化导致所有 consumer 重新渲染。Zustand 和 Jotai 的优化核心是**选择器（selector）**机制：

```mermaid
graph TD
    subgraph Context["React Context (重渲染传染)"]
        C1["Context.Provider<br/>{ address, chainId, balance }"] --> C2["Consumer A<br/>只读 address"]
        C1 --> C3["Consumer B<br/>只读 chainId"]
        C1 --> C4["Consumer C<br/>只读 balance"]
        C1 -.->|balance 变化| ALL["全部 3 个 consumer<br/>都重新渲染 ❌"]
        C2 -.-> ALL
        C3 -.-> ALL
        C4 -.-> ALL
    end
    
    subgraph Selector["Zustand/Jotai (选择器隔离)"]
        S1["Store<br/>{ address, chainId, balance }"] --> S2["useStore(s => s.address)"]
        S1 --> S3["useStore(s => s.chainId)"]
        S1 --> S4["useStore(s => s.balance)"]
        S1 -.->|balance 变化| S4_ONLY["只有 balance consumer<br/>重新渲染 ✅"]
    end
    
    style Context fill:#f87171,color:#000
    style Selector fill:#4ade80,color:#000
```

Zustand 的选择器通过 `Object.is` 进行浅比较：

```typescript
// 内部简化实现
function useStore<T>(selector: (state: State) => T): T {
  const prev = useRef<T>();
  const value = selector(state);
  if (Object.is(prev.current, value)) return prev.current; // 跳过重渲染
  prev.current = value;
  return value;
}
```

对于 `bigint` 类型，`Object.is(100n, 100n)` 返回 `true`，所以选择器对 Web3 的 `bigint` 余额也能正常工作。

### RTK Query 的缓存失效策略与链上数据

RTK Query 的 `fakeBaseQuery` 是为链上数据专门设计的——传统 HTTP API 的缓存策略（HTTP Cache-Control、ETag）在 RPC 调用中不适用：

```
传统 HTTP：GET /api/balance → 200 OK + ETag: "abc"
           GET /api/balance + If-None-Match: "abc" → 304 Not Modified

链上 RPC：eth_call → 每次都返回最新状态（无缓存语义）
          eth_getBalance → 每个区块都可能不同
```

因此 RTK Query 的链上缓存完全依赖**应用层策略**：
- `pollingInterval: 15_000`：每 15 秒重新执行 `queryFn`
- `refetchOnMountOrArgChange: true`：组件挂载时重新获取
- `invalidateTags(['Balance'])`：交易确认后主动使缓存失效
- `keepUnusedDataFor: 30`：数据在无组件使用 30 秒后从缓存清除

### Jotai 的依赖追踪与按需计算

Jotai 的 `atom` 使用**定向无环图（DAG）**追踪依赖关系：

```mermaid
graph TD
    Address["addressAtom<br/>(可写原子)"] --> IsConnected["isConnectedAtom<br/>(派生原子)"]
    ChainId["chainIdAtom<br/>(可写原子)"] --> IsConnected
    Address --> Balance["balanceAtom<br/>(异步派生原子)"]
    ChainId --> Balance
    
    Address -.->|变化时| Notify["通知 isConnectedAtom<br/>和 balanceAtom 重新计算"]
    ChainId -.->|变化时| Notify2["通知 isConnectedAtom<br/>和 balanceAtom 重新计算"]
```

当 `addressAtom` 变化时，Jotai 自动重新计算 `isConnectedAtom` 和 `balanceAtom`，但不影响其他不相关的原子。这比 Zustand 的选择器更进一步：选择器需要开发者手动指定依赖，Jotai 的原子依赖图自动推断。

## 面试痛点与核心逻辑

### 🔥🔥🔥🔥 Q1: 为什么 Zustand 比 React Context 更适合 dApp 状态管理？

**核心逻辑**：React Context 在值变化时重渲染所有 consumer（除非用 memo + useMemo 精细控制）。dApp 中连接状态、链 ID、余额、交易历史等可能每秒更新多次——Context 会导致整个组件树的重渲染。Zustand 的 selector 机制让组件只订阅其关心的字段，未订阅的字段变化不触发重渲染。此外 Zustand 的 `subscribeWithSelector` 允许在 React 外部监听变化（如非 React 的 WebSocket 处理器）。

### 🔥🔥🔥🔥 Q2: RTK Query 如何处理链上数据的缓存失效？

**核心逻辑**：RTK Query 提供多种失效策略：(1) `refetchOnMountOrArgChange`——组件挂载时重新获取；(2) `keepUnusedDataFor`——数据在无组件使用时缓存 N 秒后清除；(3) `invalidateTags`——手动标记某类数据为 stale；(4) `pollingInterval`——定期轮询。对于链上数据，推荐 `pollingInterval: 15000`（15 秒轮询余额）+ `invalidateTags`（交易确认后手动使缓存失效）。注意 RTK Query 默认在浏览器 tab 不可见时暂停轮询（`refetchOnFocus`）。

### 🔥🔥🔥 Q3: Jotai 的异步 atom 与 Suspense 如何配合？

**核心逻辑**：Jotai 的异步 atom 在首次调用时抛出 promise，React 的 Suspense 捕获它并显示 fallback UI。但在 dApp 中 (1) 链上数据可能失败（RPC 超时），Suspense 不处理错误——需要 ErrorBoundary 组合；(2) 异步 atom 没有内置的重试机制——需要手动用 `loadable(atom)` 转换为同步的细粒度状态（`{loading, data, error}`）。Jotai v2 的 `unwrap` 也提供类似能力。

### 🔥🔥🔥 Q4: 多链状态下如何管理 "per-chain" 数据？

**核心逻辑**：推荐使用 Zustand 的嵌套 store 或 Jotai 的 `atomFamily`。例如 `atomFamily((chainId: number) => atom<ChainData>(...))`，每个链 ID 有独立的 atom。Zustand 可以用 `create<Record<number, ChainData>>()` 或更优雅的方式：`create<{chains: Map<number, ChainData>}>()`。关键是要在链切换时清理旧链的订阅（WebSocket、事件监听器）防止内存泄漏。

### 🔥🔥🔥 Q5: dApp 中状态持久化（persist）的安全考量？

**核心逻辑**：不要持久化敏感数据——privateKey、mnemonic、签名后的 permit。只持久化"恢复会话所需的最小信息"：地址（pubkey）、最近连接的链 ID、UI 偏好（主题）。Zustand 的 `persist` middleware 默认存 localStorage（同步、阻塞），大状态推荐用 IndexedDB。`partialize` 函数过滤掉不应持久化的字段。注意 hydration 问题：SSR 时 localStorage = undefined，需要用 `useHydration` 或 `skipHydration: true`。

### 🔥🔥🔥🔥 Q6：Redux 的 reducer 为什么必须是纯函数？中间件（middleware）解决了什么问题？

**核心逻辑**：纯函数 = 相同输入永远相同输出 + 无副作用。Redux 通过纯 reducer 实现时间旅行调试（DevTools 回放 action 序列得到确定性的 state）。不可变更新不是 reducer 的要求，而是为了性能（浅比较引用判断变化）。

Redux 中间件（redux-thunk/redux-saga）通过在 dispatch action 和 reducer 之间插入异步/副作用逻辑来解决纯 reducer 无法处理的问题（API 调用、定时器）。中间件本质是函数组合——每个中间件可以拦截、修改、延迟、取消 action。

## 参考资料

- [Zustand Documentation](https://docs.pmnd.rs/zustand/) — Zustand 状态管理库官方文档
- [TanStack Query Documentation](https://tanstack.com/query/latest) — TanStack Query 官方文档（数据获取与缓存）
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/) — RTK 官方文档（含 RTK Query）
- [Jotai Documentation](https://jotai.org/) — Jotai 原子化状态管理库文档
- [wagmi State Management Guide](https://wagmi.sh/react/guides/faq) — wagmi 与状态管理的集成指南
- [Comparing State Management Libraries](https://npmtrends.com/jotai-vs-redux-vs-zustand) — npm trends 状态管理库流行度对比
- [React Context Performance](https://react.dev/reference/react/useContext) — React 官方关于 Context 性能的注意事项
