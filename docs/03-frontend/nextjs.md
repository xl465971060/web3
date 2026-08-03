# Next.js 在 Web3 dApp 中的应用

## 背景与痛点

2023 年 Next.js 13.4 发布的 App Router 是一次巨大的范式转变——从 Pages Router 的 `getServerSideProps`/`getStaticProps` 迁移到 React Server Components (RSC) + Server Actions。对于 dApp 开发者，这意味着：

- **SSR/SSG 的复杂性降到零**：不再需要在 `getServerSideProps` 中手动处理 `window undefined` 和 hydration mismatch。Server Components 天然运行在服务端
- **钱包连接的边界问题**：Server Components 不能使用 hooks 或浏览器 API，但钱包连接本质上是客户端操作
- **"use client" 分界线**：dApp 需要精确定义哪些数据可以 SSR（合约元数据、提案内容），哪些必须有客户端状态（钱包、签名、交易）
- **Server Actions 与链上交互**：为 relayer 模式提供了原生的服务端事务支持，但调试困难

## 核心模块

### 1. App Router 目录结构

```
my-dapp/
├── app/
│   ├── layout.tsx          # 根布局
│   ├── page.tsx            # 首页
│   ├── loading.tsx         # 加载态
│   ├── error.tsx           # 错误边界
│   ├── providers.tsx       # Client Provider 包装
│   ├── explore/
│   │   ├── page.tsx        # /explore — Server Component
│   │   └── [slug]/
│   │       └── page.tsx    # 动态路由
│   └── api/
│       └── webhook/
│           └── route.ts    # API Route
├── components/
│   ├── WalletButton.tsx    # "use client"
│   └── TokenCard.tsx       # Server Component
└── lib/
    └── web3.ts             # viem/wagmi 配置
```

### 2. Server Component 读取链上数据

```typescript
// app/explore/page.tsx — 默认是 Server Component
import { createPublicClient, http } from "viem";
import { mainnet } from "viem/chains";

const client = createPublicClient({
  chain: mainnet,
  transport: http(process.env.RPC_URL),
});

export default async function ExplorePage() {
  // ✅ 服务端直接查询链上数据
  const totalSupply = await client.readContract({
    address: "0x...",
    abi: erc20Abi,
    functionName: "totalSupply",
  });

  return (
    <div>
      <h1>Total Supply: {totalSupply.toString()}</h1>
      <MintButton supply={totalSupply.toString()} />
    </div>
  );
}
```

### 3. Client Component — 钱包交互

```typescript
// components/MintButton.tsx
"use client";

import { useAccount, useWriteContract } from "wagmi";

export function MintButton({ supply }: { supply: string }) {
  const { isConnected } = useAccount();
  const { writeContract } = useWriteContract();

  if (!isConnected) return <p>Connect wallet to mint</p>;

  return (
    <button onClick={() => writeContract({
      address: "0x...", abi, functionName: "mint", args: [1n],
    })}>
      Mint NFT
    </button>
  );
}
```

### 4. Providers 包装模式

```typescript
// app/providers.tsx
"use client";

import { WagmiProvider } from "wagmi";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { RainbowKitProvider } from "@rainbowkit/rainbowkit";
import { config } from "@/lib/wagmi";

const queryClient = new QueryClient();

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        <RainbowKitProvider>{children}</RainbowKitProvider>
      </QueryClientProvider>
    </WagmiProvider>
  );
}

// app/layout.tsx
import { Providers } from "./providers";
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body><Providers>{children}</Providers></body>
    </html>
  );
}
```

### 5. Server Actions — 服务端 relayer 模式

```typescript
// app/actions/swap.ts
"use server";

import { createWalletClient, http, parseEther } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { mainnet } from "viem/chains";
import { revalidatePath } from "next/cache";

export async function executeSwap(fromToken: string, toToken: string, amount: string) {
  const account = privateKeyToAccount(process.env.RELAYER_PRIVATE_KEY as `0x${string}`);
  const walletClient = createWalletClient({
    account, chain: mainnet, transport: http(process.env.RPC_URL),
  });

  const hash = await walletClient.sendTransaction({
    to: "0x...", value: parseEther(amount), data: "0x...",
  });

  revalidatePath("/portfolio"); // 刷新缓存
  return hash;
}
```

### 6. Middleware — 请求拦截

```typescript
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // 速率限制 Server Actions
  if (pathname.startsWith("/api/")) {
    const ip = request.headers.get("x-forwarded-for") || "unknown";
    // 调用 Redis 限流...
  }

  // 钱包地址校验 + 重定向
  if (pathname.startsWith("/profile/")) {
    const address = pathname.split("/")[2];
    if (!/^0x[0-9a-fA-F]{40}$/.test(address)) {
      return NextResponse.redirect(new URL("/404", request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/api/:path*", "/profile/:path*"],
};
```

## 核心原理

### App Router 的渲染模型：三种组件的边界与协作

Next.js 13+ App Router 引入 React Server Components (RSC) 作为默认渲染模式。理解其渲染流程需要先区分三种组件类型：

| 类型 | 渲染位置 | 可用的 API | 典型场景 | Web3 示例 |
|------|---------|-----------|---------|----------|
| **Server Components**（默认） | 服务端 | 数据库、文件系统、`fetch`、`async/await` | 数据获取、SEO | 读取合约元数据、NFT 详情页 |
| **Client Components**（`"use client"`） | 客户端 | `useState`、`useEffect`、浏览器 API、`window` | 交互、事件处理 | 钱包连接按钮、交易确认弹窗 |
| **Shared Components** | 两者 | 仅 JSX 逻辑（无 hooks、无浏览器 API） | UI 组件库 | TokenCard（接收 props 渲染，不含数据获取） |

```mermaid
sequenceDiagram
    participant Browser as 浏览器
    participant NextServer as Next.js Server
    participant RPC as RPC Node

    Browser->>NextServer: GET /nft/123
    
    rect rgb(40, 80, 40)
        Note over NextServer: Server Component 执行阶段
    end
    NextServer->>RPC: eth_call (tokenURI, ownerOf)
    RPC-->>NextServer: metadata + owner address
    NextServer->>NextServer: 执行 Server Components<br/>async 数据获取 → 序列化
    NextServer->>NextServer: 标记 "use client" 边界<br/>→ 生成 RSC Payload
    
    NextServer-->>Browser: 流式传输 RSC Payload + HTML
    
    rect rgb(80, 60, 40)
        Note over Browser: Client 处理阶段
    end
    Browser->>Browser: 解析 RSC Payload<br/>重建 React 元素树
    Browser->>Browser: 识别 Client Component 标记<br/>加载对应 JS chunk
    
    rect rgb(60, 40, 80)
        Note over Browser: Hydration 阶段
    end
    Browser->>Browser: 挂载 "use client" 组件<br/>执行 useEffect / useState
    Note over Browser: ✅ 交互完全可用<br/>(钱包按钮可点击、表单可填写)
```

> 📖 **时序图解读**：三个关键阶段——(1) Server Component 在服务端执行（可调用 RPC、数据库），输出可序列化的组件树；(2) Client 接收 RSC Payload 后重建元素树（无需下载 Server Component 的 JS）；(3) 仅在 `"use client"` 边界内加载 JS 并执行 hydration。**核心性能优势**：Server Component 的代码永不发送到客户端，大幅减少 JS bundle 大小。

**"use client" 边界的真实含义**：

`"use client"` 不是"这个组件在客户端渲染"，而是**"从这里开始，子组件树进入客户端环境"**。所有被 `"use client"` 组件引用的子组件（无论是 Server 还是 Client）都会被打包发送到客户端。因此：
- 把 `"use client"` 边界推到组件树的"叶子"节点（如：不要在整个 Layout 上加 `"use client"`，只在连接按钮上加）
- Server Component 可以 import Client Component，但 Client Component 不能 import Server Component
- 常见模式：Server Component 通过 `children` prop 传递内容给 Client Component 包装器

### RSC 渲染流水线

Server Components 的"服务端"不是传统 SSR 的 HTML 字符串生成，而是一种**可序列化的组件树传输协议**：

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Next.js Server
    participant R as RPC Node

    B->>S: GET /explore
    S->>S: Run Server Component
    S->>R: eth_call query contract
    R-->>S: balanceOf = 1000
    S->>S: Serialize to RSC Payload
    S-->>B: HTML + RSC Payload (stream)
    B->>B: Parse RSC Payload
    B->>B: Mount Client Components
    Note over B: hydration done, ready
```

> 流程说明：浏览器请求 → 服务端执行 Server Component → 调用 RPC 查询链上数据 → 序列化为 RSC Payload → 流式返回 → 客户端挂载交互组件

**RSC Payload vs 传统 SSR**：

| 特性 | 传统 SSR | RSC (Next.js 14+) |
|------|---------|-------------------|
| 输出格式 | HTML 字符串 | RSC Payload + HTML |
| 客户端 JS | 全部发送 | 自动拆分 (仅 Client Components) |
| 数据获取 | 手动 getServerSideProps | 组件函数直接 async/await |
| 缓存粒度 | 页面级别 | 组件级别 (cache / revalidate) |
| 更新方式 | 整页刷新 | 流式局部更新 |

### Server Actions 的事务模型

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server
    participant C as Chain

    U->>B: Click Swap
    B->>S: POST Server Action
    S->>S: Validate params
    S->>S: Relayer sign tx
    S->>C: Broadcast tx
    C-->>S: tx hash
    S->>C: Wait confirm
    C-->>S: receipt
    S->>S: revalidatePath
    S-->>B: Stream new UI
    B->>U: Show result
```

> 事务流程：用户点击 → 服务端验证 → Relayer 签名 → 广播 → 等待确认 → 刷新缓存 → 推送新 UI

### SSR 环境下的钱包状态水合

Next.js 的 SSR + wagmi 组合面临一个核心矛盾：服务端需要知道连接状态但 `window` 不可用。解决方案是 **Cookie 双向同步**：

```
客户端: wagmi store 状态变化
          ↓
      序列化到 cookie (1秒轮询)
          ↓
服务端: 从请求 cookie 读取初始状态
          ↓
      WagmiProvider 用 cookie 初始化
          ↓
客户端: hydration 时同步状态
```

## 面试痛点与核心逻辑

### 🔥🔥🔥🔥 Q1: Server Components 中为什么不能直接用 wagmi？

**核心逻辑**：wagmi 依赖 React hooks（`useAccount`、`useConnect`）和 `window.ethereum`。Server Components 运行在 Node.js，没有 DOM、没有 window、没有 hooks 运行时。必须在 `"use client"` 边界内使用 wagmi，通过 props 传递数据给 Server Components。

### 🔥🔥🔥 Q2: Middleware 在 dApp 中的典型用途？

**核心逻辑**：(1) 地理路由——根据 IP 分配不同 RPC；(2) 地址校验——路由参数中的地址格式验证；(3) 速率限制——保护 API Routes 和 Server Actions；(4) 认证——JWT/SIWE token 校验。注意 Middleware 运行在 Edge Runtime，不支持 Node.js crypto。

### 🔥🔥🔥 Q3: 什么场景用 SSG 而不是 SSR？

**核心逻辑**：SSG 适合变化频率低的数据——合约 ABI、代币元数据（name/symbol）、白皮书/文档。使用 `generateStaticParams` 预生成热门页面，`revalidate = 3600` 做 ISR 折中。但价格、余额、流动性必须 SSR 或 CSR 实时获取。

### 🔥🔥🔥🔥 Q4: Server Actions 做链上交易的利弊？

**核心逻辑**：好处——隐私（用户 IP 不泄露）、自动化（relayer 签名）、原子化（多步操作在一个请求中）。风险——只支持 POST、调试困难、relayer 私钥是单点故障。

### 🔥🔥🔥🔥 Q5: hydration 错误的常见原因？

**核心逻辑**：(1) SSR 时 `window.ethereum` undefined → 用 `typeof window === "undefined"` 守卫；(2) wagmi 连接状态不一致 → `isMounted` 标记控制首次渲染；(3) 时间戳/随机数 → `suppressHydrationWarning`。

### 🔥🔥🔥🔥🔥 Q6: Next.js 的渲染策略决策树——什么时候用 SSR/SSG/ISR/CSR？

**核心逻辑**：选择渲染策略不是凭直觉，而是根据**数据新鲜度需求、SEO 重要性和交互复杂度**三者权衡：

```mermaid
graph TD
    Start[开始：选择渲染策略] --> Q1{页面是否需要 SEO<br/>且首次访问不需要钱包?}
    
    Q1 -->|否| CSR[CSR 客户端渲染<br/>useEffect + wagmi<br/>完全动态]
    Q1 -->|是| Q2{数据变化频率?}
    
    Q2 -->|"几乎不变<br/>(合约ABI、白皮书)"| SG[SSG 静态生成<br/>next build 时生成<br/>CDN 永久缓存]
    Q2 -->|"小时/天级变化<br/>(NFT元数据、提案)"| ISR[ISR 增量静态再生成<br/>revalidate = 3600<br/>按间隔后台刷新]
    Q2 -->|"每次请求不同<br/>(用户Dashboard)"| SSR[SSR 服务端渲染<br/>dynamic = force-dynamic<br/>每次实时生成]
    
    SG --> Tips1["✅ TTFB < 50ms<br/>✅ 零服务端成本<br/>❌ 数据更新需重新部署"]
    ISR --> Tips2["✅ TTFB < 50ms(缓存命中)<br/>✅ 自动刷新<br/>⚠️ stale-while-revalidate"]
    SSR --> Tips3["✅ 数据最新<br/>✅ SEO 完美<br/>⚠️ TTFB 100-500ms<br/>❌ window 不可用"]
    CSR --> Tips4["✅ 钱包直接可用<br/>✅ 实时交互<br/>❌ SEO 依赖 Googlebot JS<br/>❌ 首屏白屏"]
    
    style SG fill:#4ade80,color:#000
    style ISR fill:#fbbf24,color:#000
    style SSR fill:#60a5fa,color:#000
    style CSR fill:#f87171,color:#000
```

> 📖 **决策树解读**：两个关键判断——(1) 是否需要 SEO？不需要 → CSR（钱包相关页面）；(2) 数据变化频率？几乎不变 → SSG，小时/天级 → ISR，请求级 → SSR。**常见面试陷阱**：很多人说"dApp 不需要 SEO"——但 NFT marketplace 的商品页、DAO 的提案页、DeFi 的 protocol landing page 都有强 SEO 需求。

**dApp 典型场景对应**：

| 页面类型 | 推荐策略 | 理由 |
|---------|---------|------|
| Landing Page | SSG | 静态内容，SEO 最重要 |
| NFT 详情页 | ISR（revalidate=3600） | 元数据小时级变化，需要 SEO（OpenSea 预览） |
| 治理提案列表 | ISR（revalidate=600） | 10 分钟刷新足够 |
| 用户 Dashboard | SSR | 每次请求不同，需要 SEO（个人主页） |
| Swap 界面 | CSR | 纯交互，不需要 SEO |
| 钱包连接弹窗 | CSR（dynamic ssr:false） | 完全依赖 window.ethereum |
| 合约交互（Mint/Swap） | CSR | 需要钱包签名 |
| 代币价格图表 | CSR + SWR/React Query | 实时数据，客户端轮询 |

**面试深度**：面试官可能追问"如果 SEO 和实时数据都需要怎么办？"——答案是用**SSR Shell + CSR Islands**（也被称为"Partial Prerendering"）：服务端渲染 SEO 关键内容（title、description、OG tags、静态内容），客户端 Suspense 边界内流式加载实时数据（价格、余额）。Next.js 14+ 的 PPR（Partial Prerendering）正式支持此模式。

## 参考资料

- [Next.js 官方文档](https://nextjs.org/docs) — App Router、SSR、Middleware 完整指南
- [React Server Components 文档](https://react.dev/reference/rsc/server-components) — React 官方 RSC 参考
- [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) — Middleware 配置和使用
- [Next.js Caching](https://nextjs.org/docs/app/building-your-application/caching) — 四种缓存策略详解
- [vercel/next.js GitHub](https://github.com/vercel/next.js) — Next.js 源码仓库
- [Next.js with wagmi 示例](https://wagmi.sh/react/guides/ssr) — wagmi SSR 集成官方指南
