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

### 🔥🔥🔥🔥 Q1: Next.js 的 `"use client"` 组件在 SSR 阶段实际执行了什么？

**核心逻辑**：`"use client"` 组件不在服务端"真正执行"，而是在服务端"预渲染"（prerender）——Next.js 在服务端执行一次组件的初始渲染，生成 HTML。这个初始渲染时：(1) `useState` 的初始值生效；(2) `useEffect` 不执行（这是 hydration 后的事）；(3) `window` 是 undefined。CSS 和静态 JSX 结构正常输出，但动态逻辑（如钱包检测）要等到客户端 hydration。

### 🔥🔥🔥🔥 Q2: 为什么 `suppressHydrationWarning` 不是好方案？

**核心逻辑**：`suppressHydrationWarning` 告诉 React "别报错，差异是我的预期行为"。但它只是关掉了告警，没有解决根问题——用户仍会看到短暂的 UI 跳变（服务端 HTML 显示"未连接"，hydration 后变成"已连接"）。正确方案是：(1) 服务端渲染"连接前"的通用 UI（按钮文案"Connect Wallet"），(2) 客户端 hydration 后保持外观一致但激活交互，(3) 只有交互才改变 UI 状态（如弹窗、表单）。

### 🔥🔥🔥 Q3: ISR（Incremental Static Regeneration）在 dApp 中的最佳实践？

**核心逻辑**：ISR 适合"慢变数据"：(1) 代币基础信息（name/symbol/decimals 几乎不变）；(2) 治理提案的文本内容（IPFS 数据不变）；(3) 合约代码/ABI（部署后不变）。不适合"快变数据"：价格、余额、Gas、AMM 的流动性。ISR 的 `revalidate` 设置建议：合约元数据=86400（1天），提案列表=600（10分钟），NFT 元数据=3600（1小时）。注意 ISR 的"stale-while-revalidate"语义——用户在重新生成期间看到旧版本。

### 🔥🔥🔥🔥 Q4: Server Actions 中的 Server Wallet 如何安全部署？

**核心逻辑**：(1) 最小权限原则——relayer 账户只打 gas（ETH），永远不持有用户资金；(2) 私钥不硬编码——从 AWS KMS / GCP Secret Manager / HashiCorp Vault 读取；(3) 速率限制——Server Action 的 relayer 操作应有 per-account 的速率限制（防止一被攻破就倾空 gas）；(4) 审计日志——每次 relayer 签名都记录（address、amount、tokenId、timestamp）；(5) 多签——高价值操作使用 2-of-3 relayer 多签而非单私钥。

### Q5: 如何为 dApp 做 SEO？（Google 能索引我的 dApp 吗？）

**核心逻辑**：Googlebot 支持 JavaScript 渲染（"dynamic rendering"），但有限制：(1) 不支持 `window.ethereum`——Googlebot 看不到钱包状态；(2) 45 秒渲染超时——复杂 dApp 可能超时被截断；(3) `meta` 标签和 `title` 最好在 SSR 中生成（Googlebot 优先读取服务端 HTML）。最佳实践：(1) landing page 全部 SSR（包括合约数据），(2) 交互功能用 CSR，(3) `generateMetadata` 生成每页的 OG tags，(4) 为爬虫提供 sitemap.xml 列出所有 NFT/代币页面。

### 🔥🔥🔥🔥🔥 Q6: SSR/SSG/ISR/CSR 四种渲染模式的底层区别？Next.js 如何选择？

**核心逻辑**：四种渲染模式对应不同的"数据新鲜度 / 首屏性能"权衡点：

```mermaid
graph TD
    User[用户请求页面] --> Decision{数据更新频率?}
    
    Decision -->|"几乎不变<br/>(合约ABI/白皮书)"| SSG[SSG 静态生成<br/>build 时生成 HTML<br/>CDN 边缘缓存]
    Decision -->|"小时级变化<br/>(NFT元数据/治理提案)"| ISR[ISR 增量静态再生成<br/>按 revalidate 间隔<br/>后台刷新缓存]
    Decision -->|"请求级变化<br/>(用户数据/个性化)"| SSR[SSR 服务端渲染<br/>每次请求实时生成<br/>HTML + RSC Payload]
    Decision -->|"纯客户端交互<br/>(钱包签名/链上写入)"| CSR[CSR 客户端渲染<br/>useEffect 中获取<br/>数据，完全动态]
    
    SSG --> CDN[CDN 边缘<br/>TTFB &lt; 50ms]
    ISR --> Cache{缓存过期?}
    Cache -->|否| Stale[返回旧版<br/>后台重新生成]
    Cache -->|是| Regenerate[服务端重新获取<br/>链上数据 → 新 HTML]
    SSR --> Server[服务端 fetch RPC<br/>生成 HTML 流]
    CSR --> Browser[客户端 fetch RPC<br/>渲染 Loading → Data]
    
    style SSG fill:#4ade80,color:#000
    style ISR fill:#fbbf24,color:#000
    style SSR fill:#60a5fa,color:#000
    style CSR fill:#f87171,color:#000
```

> 📖 **流程图解读**：Next.js 根据数据更新频率自动或手动选择渲染策略。SSG 适合"永不变化"的数据（合约 ABI），ISR 适合"偶尔变化"的数据（NFT 元数据），SSR 适合"每次请求不同"的数据（用户 dashboard），CSR 适合"纯浏览器端"的交互（钱包签名）。关键判断依据：**数据在用户打开页面的 1 秒内是否会过时？**

四种模式的底层机制：

| 维度 | SSG | ISR | SSR | CSR |
|------|-----|-----|-----|-----|
| 构建时机 | `next build` | build + 定时 | 每次请求 | 浏览器运行时 |
| 输出格式 | 纯静态 HTML | 静态 HTML + 后台刷新 | HTML + RSC Payload | JS 动态 DOM |
| TTFB | < 50ms（CDN） | < 50ms（CDN 缓存） | 100-500ms（RPC 查询） | 取决于 JS 包大小 |
| SEO | ✅ 完美 | ✅ 完美 | ✅ 完美 | ⚠️ 依赖 Googlebot JS |
| `window` 可用 | ❌（build 时） | ❌（build 时） | ❌（服务端） | ✅ |
| 数据新鲜度 | 部署时 | revalidate 间隔 | 请求时 | 实时 |
| Next.js 配置 | 默认（无配置） | `export const revalidate = N` | `export const dynamic = 'force-dynamic'` | `'use client'` + `useEffect` |

**面试深度**：面试官可能追问"ISR 的 `revalidate` 在并发请求中如何表现？"——答案：第一个触发重新生成的请求仍返回旧页面（stale-while-revalidate），后台生成新页面，后续请求获得新版本。这意味着高流量站点可能在新页面生成前服务数十个旧版本请求。

### 🔥🔥🔥🔥 Q7: Next.js App Router 的 RSC (React Server Components) 渲染流程？和 Pages Router 的本质区别？

**核心逻辑**：RSC 不是传统 SSR——SSR 输出 HTML 字符串，RSC 输出**可序列化的组件树**（RSC Payload），包含服务端已解析的 props 和已获取的 data。Pages Router 使用 `getServerSideProps` 在顶层获取数据并注入页面组件；App Router 中每个组件（Server Component）可以独立 `async/await` 获取数据，数据获取被"组件化"而非"页面化"。

```mermaid
sequenceDiagram
    participant Browser as 浏览器
    participant Server as Next.js Server
    participant RPC as RPC 节点
    
    rect rgb(40, 80, 40)
        Note over Browser,RPC: App Router (RSC) 渲染流程
    end
    
    Browser->>Server: GET /nft/123
    Server->>RPC: eth_call (tokenURI)
    RPC-->>Server: IPFS URL
    Server->>Server: fetch IPFS metadata
    Server->>Server: 序列化 Server Component 树<br/>→ RSC Payload
    Server-->>Browser: 流式传输 RSC Payload + HTML
    Browser->>Browser: 解析 RSC Payload<br/>重建 React 元素树
    Browser->>Browser: 挂载 Client Components<br/>(use client 边界)
    Note over Browser: ✅ 完整交互
    
    rect rgb(80, 40, 40)
        Note over Browser,RPC: Pages Router (传统 SSR) 渲染流程
    end
    
    Browser->>Server: GET /nft/[id]
    Server->>Server: getServerSideProps<br/>执行顶层数据获取
    Server->>RPC: eth_call (tokenURI)
    RPC-->>Server: IPFS URL
    Server->>Server: 注入 props → 渲染整页 HTML
    Server-->>Browser: 完整 HTML 页面
    Browser->>Browser: 下载完整 JS bundle
    Browser->>Browser: hydrateRoot 整页水合
    Note over Browser: ⚠️ 整页水合<br/>（所有组件都必须 JS）<br/>完成后才可交互
```

> 📖 **时序图解读**：App Router 的核心优势是**流式传输 + 组件级数据获取**——RSC Payload 可以分块传输，"use client" 边界精确控制哪些代码发送到客户端。Pages Router 需要整页 JS bundle 加载 + 整页 hydration，首屏可交互时间（TTI）显著高于 App Router。

本质区别对照：

| 维度 | Pages Router | App Router (RSC) |
|------|-------------|-------------------|
| 数据获取 | `getServerSideProps` / `getStaticProps`（页面级） | 组件内 `async/await`（组件级） |
| 默认组件类型 | 全部是 Client Component | Server Component（默认） |
| 客户端 JS 体积 | 整页 bundle | 自动拆分（仅 "use client" 边界内） |
| 缓存粒度 | 页面级别 | 组件级别（`cache()` + `revalidate`） |
| 流式传输 | ❌ | ✅ Suspense + Streaming |
| 服务端互操作性 | 无 | Server Actions（服务端函数直接调用） |
| 迁移路径 | 稳定，维护模式 | 未来方向，Next.js 主力更新 |

**面试深度**：面试官可能追问"RSC Payload 的格式是什么？"——答案：RSC Payload 是一个二进制格式的序列化 React 元素树（类似 JSON 但支持 Promise、Symbol 等 JS 原生类型），包含：(1) 组件树结构，(2) 已解析的 props，(3) Client Component 的引用标记（告诉客户端"这里需要 JS bundle chunk #X"），(4) Suspense 边界的 fallback 占位符。

## 参考资料

- [Next.js Rendering Documentation](https://nextjs.org/docs/app/building-your-application/rendering) — Next.js 渲染策略完整文档（SSR/SSG/ISR）
- [Next.js Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching) — App Router 数据获取模式
- [Next.js Caching](https://nextjs.org/docs/app/building-your-application/caching) — 请求记忆化、数据缓存、完整路由缓存、路由器缓存
- [React Hydration Documentation](https://react.dev/reference/react-dom/client/hydrateRoot) — React Hydration 官方参考
- [Next.js ISR](https://nextjs.org/docs/app/building-your-application/data-fetching/incremental-static-regeneration) — ISR 增量静态再生成说明
- [Next.js 15 Partial Prerendering (PPR)](https://nextjs.org/docs/app/building-your-application/rendering/partial-prerendering) — PPR 部分预渲染实验功能
- [Vercel Edge Functions](https://vercel.com/docs/functions/edge-functions) — Edge Runtime 部署约束与功能
