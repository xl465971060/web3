# SSR/SSG 在 dApp 中的应用：hydration、window undefined、server wallet

## 背景与痛点

服务端渲染（SSR）和静态生成（SSG）是现代 Web 性能的基础。但 dApp 与 SSR 存在根本性的张力：

**根本矛盾**：区块链应用的"状态"（余额、NFT、交易历史）是动态且分布式的，而 SSR 的输出是静态 HTML。服务端可以预取数据，但数据可能在用户打开页面的瞬间过时。

核心痛点：
- **`window is not defined`**：ethers.js、wagmi、几乎所有 Web3 库都依赖 `window.ethereum`。在 Node.js 服务端执行时直接报错——这是 Web3 开发者最常见的 SSR bug
- **Hydration Mismatch**：服务端生成"请连接钱包"的 HTML，客户端 hydration 后发现用户已连接——React 报错并要求 `suppressHydrationWarning`，但这是治标不治本
- **SEO 困境**：NFT marketplace、DeFi 协议的 landing page 需要 SEO（opensea.io/nft/123 应该返回 NFT 的 title+image），但数据在链上或 IPFS——SSR 必须解决"如何安全高效地在服务端读取链上数据"
- **Server Wallet 的安全风险**：如果服务端直接持有私钥签名交易（Server Actions/Gasless transactions），私钥泄露的后果比前端泄露严重 100 倍

## 核心模块

### 1. 安全检测 `window` 的方案

```typescript
// ===== 方案 1：typeof 守卫（最常用）=====
function getProvider() {
  if (typeof window === "undefined") return null;
  return window.ethereum ?? null;
}

// ===== 方案 2：useEffect 延迟执行（React）=====
"use client";
import { useEffect, useState } from "react";

function WalletDetector() {
  const [hasWallet, setHasWallet] = useState(false);

  useEffect(() => {
    setHasWallet(!!window.ethereum);
  }, []); // 仅在客户端执行

  if (!hasWallet) return <p>No wallet detected</p>;
  return <p>Wallet ready</p>;
}

// ===== 方案 3：动态导入（Next.js 推荐）=====
import dynamic from "next/dynamic";

// 禁用 SSR 的组件
const WalletButton = dynamic(() => import("./WalletButton"), {
  ssr: false,
  loading: () => <div className="skeleton h-10 w-40" />,
});

// ===== 方案 4：Mounted 守卫 =====
function SafeWallet() {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);

  if (!mounted) return <Skeleton />;
  return <ActualWallet />;
}
```

### 2. 服务端读取链上数据（无 wallet 依赖）

```typescript
// app/nft/[tokenId]/page.tsx — Server Component
import { createPublicClient, http } from "viem";
import { mainnet } from "viem/chains";

// 创建服务端专用的 publicClient（只读，不需要 wallet）
const serverClient = createPublicClient({
  chain: mainnet,
  transport: http(process.env.RPC_URL),
});

export async function generateMetadata({ params }: { params: { tokenId: string } }) {
  // ✅ 在服务端读取 NFT 元数据 → SEO 友好
  try {
    const tokenURI = await serverClient.readContract({
      address: NFT_CONTRACT_ADDRESS,
      abi: erc721Abi,
      functionName: "tokenURI",
      args: [BigInt(params.tokenId)],
    });

    // IPFS/HTTPS 的 tokenURI 需要额外 fetch
    const metadata = tokenURI.startsWith("ipfs://")
      ? await fetch(tokenURI.replace("ipfs://", "https://ipfs.io/ipfs/")).then(r => r.json())
      : await fetch(tokenURI).then(r => r.json());

    return {
      title: metadata.name,
      description: metadata.description,
      openGraph: {
        images: [metadata.image], // OpenSea 预览图
      },
    };
  } catch {
    return { title: `NFT #${params.tokenId}` };
  }
}

export default async function NFTPage({ params }: { params: { tokenId: string } }) {
  const owner = await serverClient.readContract({
    address: NFT_CONTRACT_ADDRESS,
    abi: erc721Abi,
    functionName: "ownerOf",
    args: [BigInt(params.tokenId)],
  });

  return (
    <div>
      <h1>NFT #{params.tokenId}</h1>
      <p>Owner: {owner}</p>
      {/* 交互逻辑在客户端 */}
      <BuyButton tokenId={params.tokenId} currentOwner={owner} />
    </div>
  );
}
```

### 3. ISR（增量静态再生成）——最适合 dApp 的折中方案

```typescript
// app/explore/page.tsx
export const revalidate = 3600; // 每小时重新生成（ISR）

export default async function ExplorePage() {
  // 在 build 时或 revalidate 期后重新获取数据
  const collections = await fetchTrendingCollections();

  return (
    <div className="grid grid-cols-3 gap-4">
      {collections.map(c => (
        <CollectionCard key={c.address} {...c} />
      ))}
    </div>
  );
}
// ISR 优势：
// ✅ 首屏性能（预生成 HTML） + 数据新鲜度（每小时刷新）
// ✅ 不依赖用户请求触发刷新
// ❌ 实时数据（价格、gas）仍需客户端获取
```

### 4. Server Actions 的 Server Wallet 模式

```typescript
// app/actions/gasless-mint.ts
"use server";

import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

// ⚠️ 安全注意：私钥不应写死（从环境变量或 KMS 获取）
const relayerAccount = privateKeyToAccount(
  process.env.RELAYER_PRIVATE_KEY as `0x${string}`
);

const relayerClient = createWalletClient({
  account: relayerAccount,
  chain: base,
  transport: http(process.env.BASE_RPC_URL),
});

// 签名（用户签名在客户端，relayer 签名在服务端）
import { recoverMessageAddress } from "viem";

export async function gaslessMint(
  userAddress: `0x${string}`,
  tokenId: bigint,
  signature: `0x${string}`  // 用户在客户端签名的消息
) {
  // 1. 验证用户签名（服务端验证）
  const message = `Mint NFT #${tokenId} for ${userAddress}`;
  const recovered = await recoverMessageAddress({ message, signature });

  if (recovered.toLowerCase() !== userAddress.toLowerCase()) {
    throw new Error("Invalid signature");
  }

  // 2. 用 relayer 的钱包发送交易（gas 由 relayer 支付）
  const hash = await relayerClient.sendTransaction({
    to: NFT_CONTRACT_ADDRESS,
    data: encodeFunctionData({
      abi: nftAbi,
      functionName: "mint",
      args: [userAddress, tokenId],
    }),
  });

  // 3. 等待确认
  const publicClient = createPublicClient({
    chain: base,
    transport: http(process.env.BASE_RPC_URL),
  });
  const receipt = await publicClient.waitForTransactionReceipt({ hash });

  return { txHash: hash, blockNumber: receipt.blockNumber };
}
```

### 5. Hydration 策略：两阶段渲染

```typescript
// 两阶段渲染：SSR 展示静态数据 + CSR 激活交互
// app/dashboard/page.tsx
import { Suspense } from "react";
import { StatsCardSkeleton } from "./skeletons";

export default function DashboardPage() {
  return (
    <div>
      {/* 阶段 1：SSR 生成骨架屏（Lightning fast） */}
      <Suspense fallback={<StatsCardSkeleton />}>
        {/* 阶段 2：客户端流式渲染真实数据 */}
        <DashboardStats />
      </Suspense>
    </div>
  );
}

// components/DashboardStats.tsx
"use client";
import { useAccount, useReadContracts } from "wagmi";

function DashboardStats() {
  const { address, chainId } = useAccount();

  // Streaming SSR + 客户端 hydration
  // wagmi 的 useReadContracts 在客户端挂载后自动获取
  const { data } = useReadContracts({
    contracts: address ? [
      { abi: erc20Abi, address: USDC, functionName: "balanceOf", args: [address] },
      { abi: erc20Abi, address: WETH, functionName: "balanceOf", args: [address] },
    ] : [],
  });

  if (!address) return <p>Connect wallet to view stats</p>;

  return (
    <div className="grid grid-cols-2 gap-4">
      <StatCard label="USDC" value={data?.[0]?.result?.toString()} />
      <StatCard label="WETH" value={data?.[1]?.result?.toString()} />
    </div>
  );
}
```

## 核心原理

### SSR/CSR 的渲染时间线与 Hydration 过程

理解 Next.js 从请求到交互完整的渲染时间线，是诊断 Web3 SSR 问题的关键：

```mermaid
sequenceDiagram
    participant Browser as 浏览器
    participant Server as Next.js 服务端
    participant RPC as RPC 节点

    Browser->>Server: GET /nft/123
    Server->>RPC: eth_call (ownerOf, tokenURI)
    RPC-->>Server: owner + metadata
    Server->>Server: 1. 执行 Server Components<br/>2. 生成 HTML + RSC Payload
    Server-->>Browser: HTML + RSC Payload (SSR 输出)
    
    Browser->>Browser: 3. 解析 HTML (首屏可见)
    Browser->>Browser: 4. 加载 JS bundle
    Browser->>Browser: 5. React hydration 开始
    Note over Browser: ⚠️ 此时 window 可用<br/>但 wagmi 尚未初始化
    
    Browser->>Browser: 6. useEffect 执行<br/>钱包状态初始化
    Browser->>RPC: 7. eth_getBalance (客户端请求)
    Note over Browser: ✅ 完全交互可用
```

关键风险点在步骤 5：hydration 期间 React 比对服务端 HTML 和客户端虚拟 DOM。如果服务端渲染的 HTML 中有"Connect Wallet"按钮（因为服务端不知道用户已连接），而客户端 hydration 后立即变为"0x1234...abcd"（因为客户端读取了 `window.ethereum`），React 检测到不一致并报错。

### `window undefined` 问题的根本原因与六种解决方案的分层

| 方案 | 适用场景 | 原理 | 缺点 |
|------|---------|------|------|
| `typeof window === "undefined"` | 工具函数/非 React 代码 | 运行时类型检查 | 代码侵入性强 |
| `useEffect` 延迟执行 | 客户端独占逻辑 | 服务端不执行 `useEffect` | 首次渲染为空状态 |
| `dynamic(() => ..., {ssr: false})` | 整个组件禁用 SSR | Next.js 跳过服务端渲染 | 失去 SEO + 初始 HTML |
| `mounted` 守卫 | 简单状态开关 | `useState(false)` → `useEffect(true)` | 两次渲染（闪烁） |
| `suppressHydrationWarning` | 已知的不一致（如 `<time>`） | React 跳过特定元素的 hydration 检查 | 治标不治本 |
| **Cookie 同步**（wagmi） | 连接状态 | 客户端写入 cookie，服务端读取 | 1 秒延迟 |

推荐优先级：Cookie 同步（wagmi） > dynamic import > mounted 守卫 > typeof 检查 > suppressHydrationWarning

### ISR（Incremental Static Regeneration）的缓存生命周期

```mermaid
graph TD
    Build[Build 时<br/>生成静态页面] --> Serve[公共 Cache<br/>CDN/Edge 提供]
    Serve --> User[用户请求]
    User --> Check{"超过 revalidate 时间?"}
    Check -->|否| Stale[提供缓存版本<br/>(stale-while-revalidate)]
    Check -->|是| Regenerate[后台重新生成<br/>下次请求返回新版]
    Regenerate --> Serve
    
    style Build fill:#4ade80,color:#000
    style Stale fill:#fbbf24,color:#000
```

对于 dApp，ISR 的 `revalidate` 时间应该匹配数据的变更频率：

- **合约 bytecode/ABI**：`revalidate = false`（永不重新生成，因为部署后不变）
- **代币元数据（name/symbol）**：`revalidate = 86400`（每天，很少变）
- **NFT 元数据（tokenURI）**：`revalidate = 3600`（每小时，有时会 reveal）
- **治理提案列表**：`revalidate = 600`（每 10 分钟）
- **用户余额/价格**：**ISR 不适用**（必须客户端实时获取）

### Server Wallet 的安全架构：KMS + 最小权限 + 多签

relayer 私钥的安全等级直接决定了 Server Action 的安全性：

```
L1: AWS KMS / GCP KMS（密钥不出 HSM，签名在硬件内完成）
L2: 环境变量（仅限测试网小额 gas）
L3: .env.local 文件（仅限本地开发）

访问控制链：
  用户请求 → Server Action → 验证用户签名 → KMS 签名 → 广播交易
                                  ↑ 第一道防线       ↑ 第二道防线
```

KMS 的核心价值：私钥从未离开 HSM（硬件安全模块）——签名请求发送到 KMS API，签名在 HSM 内部计算，只返回签名结果。即使服务器被完全攻破，攻击者也只能向 KMS 发送签名请求，无法导出私钥。结合速率限制（每用户每小时最多 N 次 gasless mint），可以将损失限制在可控范围。

## 面试痛点与核心逻辑

### Q1: Next.js 的 `"use client"` 组件在 SSR 阶段实际执行了什么？

**核心逻辑**：`"use client"` 组件不在服务端"真正执行"，而是在服务端"预渲染"（prerender）——Next.js 在服务端执行一次组件的初始渲染，生成 HTML。这个初始渲染时：(1) `useState` 的初始值生效；(2) `useEffect` 不执行（这是 hydration 后的事）；(3) `window` 是 undefined。CSS 和静态 JSX 结构正常输出，但动态逻辑（如钱包检测）要等到客户端 hydration。

### Q2: 为什么 `suppressHydrationWarning` 不是好方案？

**核心逻辑**：`suppressHydrationWarning` 告诉 React "别报错，差异是我的预期行为"。但它只是关掉了告警，没有解决根问题——用户仍会看到短暂的 UI 跳变（服务端 HTML 显示"未连接"，hydration 后变成"已连接"）。正确方案是：(1) 服务端渲染"连接前"的通用 UI（按钮文案"Connect Wallet"），(2) 客户端 hydration 后保持外观一致但激活交互，(3) 只有交互才改变 UI 状态（如弹窗、表单）。

### Q3: ISR（Incremental Static Regeneration）在 dApp 中的最佳实践？

**核心逻辑**：ISR 适合"慢变数据"：(1) 代币基础信息（name/symbol/decimals 几乎不变）；(2) 治理提案的文本内容（IPFS 数据不变）；(3) 合约代码/ABI（部署后不变）。不适合"快变数据"：价格、余额、Gas、AMM 的流动性。ISR 的 `revalidate` 设置建议：合约元数据=86400（1天），提案列表=600（10分钟），NFT 元数据=3600（1小时）。注意 ISR 的"stale-while-revalidate"语义——用户在重新生成期间看到旧版本。

### Q4: Server Actions 中的 Server Wallet 如何安全部署？

**核心逻辑**：(1) 最小权限原则——relayer 账户只打 gas（ETH），永远不持有用户资金；(2) 私钥不硬编码——从 AWS KMS / GCP Secret Manager / HashiCorp Vault 读取；(3) 速率限制——Server Action 的 relayer 操作应有 per-account 的速率限制（防止一被攻破就倾空 gas）；(4) 审计日志——每次 relayer 签名都记录（address、amount、tokenId、timestamp）；(5) 多签——高价值操作使用 2-of-3 relayer 多签而非单私钥。

### Q5: 如何为 dApp 做 SEO？（Google 能索引我的 dApp 吗？）

**核心逻辑**：Googlebot 支持 JavaScript 渲染（"dynamic rendering"），但有限制：(1) 不支持 `window.ethereum`——Googlebot 看不到钱包状态；(2) 45 秒渲染超时——复杂 dApp 可能超时被截断；(3) `meta` 标签和 `title` 最好在 SSR 中生成（Googlebot 优先读取服务端 HTML）。最佳实践：(1) landing page 全部 SSR（包括合约数据），(2) 交互功能用 CSR，(3) `generateMetadata` 生成每页的 OG tags，(4) 为爬虫提供 sitemap.xml 列出所有 NFT/代币页面。

## 参考资料

- [Next.js Rendering Documentation](https://nextjs.org/docs/app/building-your-application/rendering) — Next.js 渲染策略完整文档（SSR/SSG/ISR）
- [Next.js Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching) — App Router 数据获取模式
- [Next.js Caching](https://nextjs.org/docs/app/building-your-application/caching) — 请求记忆化、数据缓存、完整路由缓存、路由器缓存
- [React Hydration Documentation](https://react.dev/reference/react-dom/client/hydrateRoot) — React Hydration 官方参考
- [Next.js ISR](https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration) — ISR 增量静态再生成说明
- [Next.js 15 Partial Prerendering (PPR)](https://nextjs.org/docs/app/building-your-application/rendering/partial-prerendering) — PPR 部分预渲染实验功能
- [Vercel Edge Functions](https://vercel.com/docs/functions/edge-functions) — Edge Runtime 部署约束与功能
