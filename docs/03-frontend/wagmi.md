# wagmi v2：Hooks、配置、多链、Provider

## 背景与痛点

wagmi（React Hooks for Ethereum）诞生于 2021 年，由 tmm（Tom Meagher）创建，目标是让 React 开发者与以太坊的交互像使用 `fetch` 一样自然。wagmi v1 是基于 ethers v5 + @tanstack/react-query 的重量级封装。wagmi v2（2024 年发布）是一个完全重写的版本：

- **底层从 ethers v5 切换到 viem v2**：彻底重构了所有 hooks，采用函数式设计
- **TypeScript 类型安全达到新高度**：viem 的 `as const` ABI 让 `useReadContract` 的参数自动补全且校验类型
- **多链支持原生化**：不再需要手动管理 `chainId`，`useAccount` 自动感知连接链
- **React Query v5 深度集成**：缓存策略、乐观更新、无限查询都有了成熟方案

核心痛点：(1) wagmi v1 → v2 的破坏性变更巨大——几乎所有 hook 签名都变了；(2) 新用户需要理解 viem + wagmi + @tanstack/react-query 三层抽象；(3) "cookie 水化"问题：wagmi 使用 localStorage cookie 持久化连接状态，SSR 时会出现 hydration mismatch；(4) v2 移除了 `useSigner` 和 `useContract`——开发者必须直接用 viem 的 `writeContract`/`readContract`。

## wagmi 数据流图

```mermaid
graph TD
    USER["👤 用户操作"] --> UI["React 组件"]
    UI --> HOOK["wagmi Hook<br/>useWriteContract / useReadContract"]
    
    HOOK --> SIM["useSimulateContract<br/>预检交易"]
    SIM -->|"✅ 模拟成功"| WALLET["钱包签名<br/>MetaMask / WalletConnect"]
    SIM -->|"❌ revert"| ERR["提前拦截错误<br/>不浪费 Gas"]
    
    WALLET --> TX["发送交易<br/>eth_sendTransaction"]
    TX --> MEMPOOL["⏳ Mempool 排队"]
    MEMPOOL --> CONFIRM["✅ 区块确认"]
    CONFIRM --> CACHE["React Query 缓存<br/>自动失效 + 重新获取"]
    CACHE --> UI
    
    HOOK --> READ["useReadContract<br/>读取链上数据"]
    READ --> QUERY["@tanstack/react-query<br/>缓存管理"]
    QUERY --> RPC["RPC 节点<br/>eth_call"]
    RPC --> QUERY
    QUERY --> UI
    
    style USER fill:#fde68a,stroke:#f59e0b,color:#92400e
    style SIM fill:#a78bfa,stroke:#7c3aed,color:#fff
    style WALLET fill:#60a5fa,stroke:#3b82f6,color:#1e3a5f
    style MEMPOOL fill:#f97316,stroke:#ea580c,color:#7c2d12
    style CACHE fill:#4ade80,stroke:#16a34a,color:#166534
    style QUERY fill:#4ade80,stroke:#16a34a,color:#166534
```

> 📖 **数据流解读**：写操作（上图）：组件 → simulate 预检 → 钱包签名 → Mempool → 确认 → 缓存失效。读操作（下图）：组件 → useReadContract → React Query 缓存 → RPC 节点 → 自动重新获取。wagmi 本身不负责任何缓存——全部委托给 `@tanstack/react-query`。

## 核心模块

### 1. 配置与初始化

```typescript
// lib/wagmi.ts
import { http, createConfig } from "wagmi";
import { mainnet, arbitrum, base, optimism, polygon } from "wagmi/chains";
import { injected, walletConnect, coinbaseWallet } from "wagmi/connectors";

// wagmi v2 使用 createConfig（非 v1 的 configureChains + createClient）
export const config = createConfig({
  chains: [mainnet, arbitrum, base, optimism, polygon],
  transports: {
    [mainnet.id]: http("https://eth-mainnet.g.alchemy.com/v2/KEY"),
    [arbitrum.id]: http("https://arb-mainnet.g.alchemy.com/v2/KEY"),
    [base.id]: http("https://base-mainnet.g.alchemy.com/v2/KEY"),
    [optimism.id]: http("https://opt-mainnet.g.alchemy.com/v2/KEY"),
    [polygon.id]: http("https://polygon-mainnet.g.alchemy.com/v2/KEY"),
  },
  connectors: [
    injected(),  // MetaMask, Rabby, 等浏览器扩展
    walletConnect({
      projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
    }),
    coinbaseWallet({
      appName: "My dApp",
    }),
  ],
  ssr: true,          // 启用 SSR 安全水化
  batch: {
    multicall: true,  // 批量请求（聚合多个读操作）
  },
});
```

### 2. 核心 Hooks 使用

```typescript
// ===== 账户与连接 =====
import { useAccount, useConnect, useDisconnect, useEnsName, useEnsAvatar } from "wagmi";
import { mainnet } from "wagmi/chains";

function WalletPanel() {
  const { address, isConnected, chainId, connector } = useAccount();
  const { connect, connectors, isPending: isConnecting } = useConnect();
  const { disconnect } = useDisconnect();

  // ENS 反向解析（仅在 mainnet 有效）
  const { data: ensName } = useEnsName({ address, chainId: mainnet.id });
  const { data: ensAvatar } = useEnsAvatar({ name: ensName! });

  if (isConnected) {
    return (
      <div>
        <p>{ensName ?? address}</p>
        <p>Chain: {chainId}</p>
        <button onClick={() => disconnect()}>Disconnect</button>
      </div>
    );
  }

  return (
    <div>
      {connectors.map((conn) => (
        <button key={conn.uid} onClick={() => connect({ connector: conn })}>
          {conn.name} {isConnecting ? "..." : ""}
        </button>
      ))}
    </div>
  );
}
```

### 3. 合约交互 Hooks

```typescript
import { useReadContract, useWriteContract, useSimulateContract } from "wagmi";
import { erc20Abi } from "@/lib/abi";

function TokenBalance({ token, user }: { token: `0x${string}`; user: `0x${string}` }) {
  // 读操作：自动缓存 + 重新获取
  const { data: balance, isLoading, error, refetch } = useReadContract({
    address: token,
    abi: erc20Abi,
    functionName: "balanceOf",
    args: [user],
  });

  if (isLoading) return <span>Loading...</span>;
  return <span>{balance?.toString()}</span>;
}

function TransferButton({ token, to, amount }: {
  token: `0x${string}`;
  to: `0x${string}`;
  amount: bigint;
}) {
  // 先模拟（simulate）确保不会失败
  const { data: simulateData } = useSimulateContract({
    address: token,
    abi: erc20Abi,
    functionName: "transfer",
    args: [to, amount],
  });

  // 写操作
  const { writeContract, isPending, isSuccess } = useWriteContract();

  return (
    <button
      disabled={!simulateData || isPending}
      onClick={() => simulateData && writeContract(simulateData.request)}
    >
      {isPending ? "Confirming..." : isSuccess ? "Done!" : "Transfer"}
    </button>
  );
}
```

### 4. 交易等待与通知

```typescript
import { useWaitForTransactionReceipt, useTransactionCount } from "wagmi";

function TransactionStatus({ hash }: { hash: `0x${string}` }) {
  const { data: receipt, isLoading, isSuccess, isError, error } =
    useWaitForTransactionReceipt({ hash });

  if (isLoading) return <div>⏳ Waiting for confirmation...</div>;
  if (isError) return <div>❌ Error: {error?.message}</div>;
  if (isSuccess) return <div>✅ Confirmed in block {receipt.blockNumber}</div>;

  return null;
}

// 完整的写交易流程（带状态）
function FullTransferFlow() {
  const [hash, setHash] = useState<`0x${string}` | undefined>();

  const { writeContract } = useWriteContract();
  const receipt = useWaitForTransactionReceipt({ hash });

  const handleTransfer = () => {
    writeContract(
      { address: tokenAddress, abi: erc20Abi, functionName: "transfer", args: [to, amount] },
      { onSuccess: (hash) => setHash(hash) }
    );
  };

  return (
    <div>
      <button onClick={handleTransfer}>Transfer</button>
      {receipt.isLoading && <p>Transaction submitted: {hash}</p>}
      {receipt.isSuccess && <p>Confirmed!</p>}
    </div>
  );
}
```

### 5. 乐观更新（Optimistic Update）

```typescript
import { useWriteContract } from "wagmi";
import { useQueryClient } from "@tanstack/react-query";

function OptimisticMint({ nftAddress, tokenId }: { nftAddress: `0x${string}`; tokenId: bigint }) {
  const queryClient = useQueryClient();
  const { writeContract } = useWriteContract();

  const handleMint = () => {
    writeContract(
      {
        address: nftAddress,
        abi: nftAbi,
        functionName: "mint",
        args: [tokenId],
      },
      {
        onSuccess: () => {
          // 交易发送后立即乐观更新 UI
          queryClient.setQueryData(
            ["readContract", { address: nftAddress, functionName: "ownerOf", args: [tokenId] }],
            userAddress  // 假设 mint 成功后 owner 是当前用户
          );
        },
        onSettled: () => {
          // 交易确认（成功或失败）后重新获取真实数据
          queryClient.invalidateQueries({
            queryKey: ["readContract", { address: nftAddress }],
          });
        },
      }
    );
  };

  return <button onClick={handleMint}>Mint NFT</button>;
}
```

## 核心原理

### wagmi v2 的架构分层：React Hooks → VanillaJS Core → viem Actions

wagmi v2 的重写不仅仅是"换了个底层库"，而是对架构层的彻底重构：

```mermaid
graph TD
    subgraph React["React 层"]
        R1["useReadContract()"]
        R2["useWriteContract()"]
        R3["useAccount()"]
    end
    
    subgraph Core["@wagmi/core (框架无关)"]
        C1["readContract(config, params)"]
        C2["writeContract(config, params)"]
        C3["getAccount(config)"]
    end
    
    subgraph Viem["viem (以太坊底层)"]
        V1["readContract(client, params)"]
        V2["sendTransaction(client, params)"]
        V3["getBalance(client, params)"]
    end
    
    subgraph Tanstack["@tanstack/react-query"]
        Q1["useQuery(key, queryFn)"]
        Q2["useMutation(mutationFn)"]
    end
    
    R1 --> Q1
    Q1 --> C1
    C1 --> V1
    
    R2 --> Q2
    Q2 --> C2
    C2 --> V2
    
    R3 --> C3
    
    style React fill:#4ade80,color:#000
    style Core fill:#fbbf24,color:#000
    style Viem fill:#60a5fa,color:#000
    style Tanstack fill:#a78bfa,color:#000
```

这种分层带来了关键好处：
- **非 React 环境可用**：Node.js 脚本、React Native、Vue 都可以直接使用 `@wagmi/core`
- **缓存由 React Query 管理**：wagmi 不负责缓存——交给 `@tanstack/react-query` 处理挂起、重试、去重
- **类型穿透**：`useReadContract` 的返回值类型从 ABI → viem → @wagmi/core → React hook 全部贯通

### React Query 的 staleTime 和 gcTime 对链上数据的影响

```
staleTime：数据"新鲜"的时长。在 staleTime 内，组件挂载/mount 不触发重新获取。
gcTime：无组件使用后的垃圾回收时间。过期后缓存被删除。

对链上数据的推荐设置：
  - 合约总供应量 (totalSupply)：staleTime = 60_000 (1分钟)
  - 用户余额 (balanceOf)：staleTime = 0（每次 mount 重新获取）
  - 交易收据 (transactionReceipt)：staleTime = Infinity（一旦确认不再变）
  - Gas 价格：staleTime = 12_000（每 12 秒一个区块）
```

`useReadContract` 的 queryKey 包含 `[chainId, address, functionName, args]`——任何一项变化都会导致全新的 query，旧缓存自动被识别为 stale。

### useSimulateContract 的乐观更新模式

wagmi v2 推荐在 `useWriteContract` 之前调用 `useSimulateContract`，本质上是**乐观验证**——在用户签名之前预检交易是否会失败：

```mermaid
sequenceDiagram
    participant UI as React 组件
    participant Sim as useSimulateContract
    participant Write as useWriteContract
    participant Wallet as 钱包 (MetaMask)
    participant RPC as RPC 节点

    UI->>Sim: 准备交易参数
    Sim->>RPC: eth_call (模拟执行)
    RPC-->>Sim: ✅ 返回结果 / ❌ revert reason
    Sim-->>UI: simulateData.request + 预估 Gas
    
    UI->>Write: writeContract(simulateData.request)
    Write->>Wallet: eth_sendTransaction
    Wallet-->>Write: 用户签名
    Write->>RPC: 广播交易
```

如果 simulate 失败，`simulateData` 为 `undefined`，按钮自动禁用——用户在点击之前就知道交易会失败。这比传统流程（点击 → 签名 → 看到 revert）减少了大量 UX 摩擦和浪费的 Gas。

## 面试痛点与核心逻辑

### 🔥🔥🔥🔥 Q1: wagmi v2 的 `useWriteContract` 为什么先模拟（simulate）再执行？

**核心逻辑**：`useSimulateContract` 在本地模拟交易执行，返回：(1) 预估 gas 用量（比 `eth_estimateGas` 更准确因为它实际执行了交易逻辑），(2) 可能的错误原因（revert message 解析），(3) 实际需要的 ETH 值（`request.value`）。直接 `writeContract` 也会自动估算 gas，但不检测业务逻辑错误（如 `transfer` 余额不足）——等到上链时才发现就是浪费 gas。Simulate 本质是交易前的"演习"。

### 🔥🔥🔥🔥 Q2: wagmi 的 localStorage "cookie" 水化问题是什么？

**核心逻辑**：wagmi v2 使用 `@wagmi/core` 的 store 持久化连接状态到 localStorage。在 Next.js App Router 中，Server Components 渲染时 `window` undefined，所以 wagmi 设计了 cookie 同步机制——客户端每 1 秒将 store 状态同步到 cookie，SSR 时从 cookie 读取初始值。但 cookie 同步有延迟（1 秒），页面首次加载可能出现短暂的不一致。解决方案：在 `WagmiProvider` 中开启 `reconnectOnMount: true`。

### 🔥🔥🔥 Q3: `useWatchContractEvent` vs 直接 `client.watchContractEvent` 的区别？

**核心逻辑**：`useWatchContractEvent` 是 React 友好的封装——组件卸载时自动取消订阅，log 的处理在 React 的渲染周期内（可以使用状态）。直接 `client.watchContractEvent` 是命令式的——需要手动管理订阅生命周期，适合非 React 场景。关键区别：`useWatchContractEvent` 使用 `useEffect`，因此在 Strict Mode 下会双重订阅/取消（通过 `onLogs` 的幂等设计应正确处理）。

### 🔥🔥🔥 Q4: 如何用 wagmi 实现"多钱包地址"管理（非单一连接）？

**核心逻辑**：wagmi 默认 `useAccount` 返回单一连接地址。多钱包场景需使用 `useConnectorClient` 或直接创建独立的 `createWalletClient`（viem 级）——每个钱包有自己的 signer。注意 wagmi 的 EIP-6963（多钱包发现）支持：`rdns` 参数区分 `io.metamask` vs `com.rabby`，同时连接多个注入钱包并各自管理账户。

### 🔥🔥🔥 Q5: wagmi v2 如何自定义 `queryClient` 的缓存策略？

**核心逻辑**：`WagmiProvider` 不直接管理 React Query——你需要单独传入 `<QueryClientProvider client={queryClient}>`。`queryClient` 的配置在 `new QueryClient({ defaultOptions: { queries: { staleTime: 5_000, gcTime: 30_000 } } })` 中。wagmi 的 hooks 通过 queryKey 前缀 `"readContract"` 识别——你可以全局设置 policy，也可以为特定 hook 传 `query: { staleTime: ... }` 参数覆盖。注意 v2 使用 `gcTime` 替代 v1 的 `cacheTime`（React Query v5 breaking change）。

## 参考资料

- [wagmi Documentation](https://wagmi.sh/) — wagmi React Hooks 库官方文档
- [wagmi CLI](https://wagmi.sh/cli) — 自动生成 ABI 类型与 Hook 的 CLI 工具
- [@wagmi/core Documentation](https://wagmi.sh/core) — wagmi 核心 vanilla JS 库（非 React 环境使用）
- [viem (wagmi 的底层库)](https://viem.sh/) — wagmi v2 基于 viem 构建，共享 Client 与 Transport 概念
- [TanStack Query](https://tanstack.com/query/) — wagmi 使用 React Query 管理缓存与自动刷新
- [wagmi Examples](https://wagmi.sh/examples) — 官方示例（Connect Wallet、Send Transaction、Sign Message）
- [EIP-6963: Multi Injected Provider Discovery](https://eips.ethereum.org/EIPS/eip-6963) — wagmi 支持的 Multi-wallet 发现标准
