# 钱包连接方案对比：RainbowKit、ConnectKit、AppKit、Privy

## 背景与痛点

钱包连接是 dApp 的"登录页面"。如果用户连不上钱包，你的 DeFi 协议、NFT 市场、DAO 工具都是摆设。但这个看似简单的需求异常复杂：

- **钱包碎片化**：MetaMask（60%+ 市场份额）、Rabby、Coinbase Wallet、Trust Wallet、Ledger、WalletConnect——每个的连接方式、API 行为和支持的链都不同
- **移动端噩梦**：iOS 强制使用 Safari/WebKit，`window.ethereum` 不存在。WalletConnect 的 QR 码扫描是移动端的唯一可靠方案，但 UX 极差（跳出应用、扫码、跳回）
- **多钱包冲突**：用户同时安装了 MetaMask 和 Rabby，`window.ethereum` 指向哪个？EIP-6963 尝试标准化多钱包发现，但 2024 年仍有大量钱包未实现
- **社交登录 vs 自托管**：Privy 提供"邮箱/Google 登录 → 自动创建钱包"的渐进式上手路径，而传统方案要求用户已拥有钱包。这是 mass adoption 的关键抉择

## 核心模块

### 1. RainbowKit（最流行的钱包连接组件）

```typescript
// app/providers.tsx — 与 wagmi 集成
"use client";

import "@rainbow-me/rainbowkit/styles.css";
import { RainbowKitProvider, getDefaultConfig, darkTheme } from "@rainbow-me/rainbowkit";
import { WagmiProvider } from "wagmi";
import { mainnet, arbitrum, base, optimism } from "wagmi/chains";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const config = getDefaultConfig({
  appName: "My dApp",
  projectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
  chains: [mainnet, arbitrum, base, optimism],
  ssr: true,
});

const queryClient = new QueryClient();

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        <RainbowKitProvider
          theme={darkTheme({
            accentColor: "#4c82fb",
            borderRadius: "medium",
          })}
          coolMode // 🎉 交易确认时下雨特效
          showRecentTransactions={true}
        >
          {children}
        </RainbowKitProvider>
      </QueryClientProvider>
    </WagmiProvider>
  );
}
```

```tsx
// 使用 ConnectButton
import { ConnectButton } from "@rainbow-me/rainbowkit";

function Header() {
  return (
    <header className="flex justify-between items-center p-4">
      <h1>My dApp</h1>
      <ConnectButton
        showBalance={true}
        chainStatus="icon"    // full | icon | name | none
        accountStatus="address"
      />
    </header>
  );
}

// 自定义 ConnectButton（完全控制 UI）
import { ConnectButton as RainbowConnectButton } from "@rainbow-me/rainbowkit";

function CustomConnectButton() {
  return (
    <RainbowConnectButton.Custom>
      {({ account, chain, openAccountModal, openChainModal, openConnectModal, mounted }) => {
        const ready = mounted;
        const connected = ready && account && chain;

        return (
          <div {...(!ready && { "aria-hidden": true })}>
            {connected ? (
              <div className="flex gap-2">
                <button onClick={openChainModal} className="btn">
                  {chain.hasIcon && chain.iconUrl && (
                    <img src={chain.iconUrl} alt={chain.name} className="w-5 h-5" />
                  )}
                  {chain.name}
                </button>
                <button onClick={openAccountModal} className="btn">
                  {account.displayName}
                </button>
              </div>
            ) : (
              <button onClick={openConnectModal} className="btn-primary">
                Connect
              </button>
            )}
          </div>
        );
      }}
    </RainbowConnectButton.Custom>
  );
}
```

### 2. ConnectKit（轻量级替代）

```typescript
// ConnectKit 比 RainbowKit 更简洁
import { ConnectKitProvider, getDefaultConfig } from "connectkit";

const config = createConfig({
  ...getDefaultConfig({
    appName: "My dApp",
    walletConnectProjectId: process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!,
    chains: [mainnet, arbitrum],
  }),
});

// 使用
import { ConnectKitButton } from "connectkit";

<ConnectKitButton.Custom>
  {({ isConnected, show, truncatedAddress, ensName }) => (
    <button onClick={show}>
      {isConnected ? (ensName ?? truncatedAddress) : "Connect"}
    </button>
  )}
</ConnectKitButton.Custom>

// ConnectKit 的优势：
// ✅ 更小的 bundle (~25KB vs RainbowKit ~80KB)
// ✅ 内置 ENS 头像 + truncate
// ❌ 主题定制不如 RainbowKit 灵活
// ❌ 社区插件/教程更少
```

### 3. Reown AppKit（原 WalletConnect Web3Modal v3）

```typescript
// AppKit v3：基于 wagmi v2 + WalletConnect v3
import { createAppKit } from "@reown/appkit/react";
import { WagmiAdapter } from "@reown/appkit-adapter-wagmi";
import { mainnet, arbitrum } from "@reown/appkit/networks";

const projectId = process.env.NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID!;

const wagmiAdapter = new WagmiAdapter({
  networks: [mainnet, arbitrum],
  projectId,
});

createAppKit({
  adapters: [wagmiAdapter],
  networks: [mainnet, arbitrum],
  projectId,
  metadata: {
    name: "My dApp",
    description: "A Web3 application",
    url: "https://mydapp.com",
    icons: ["https://mydapp.com/icon.png"],
  },
  features: {
    email: true,      // 邮箱登录（Magic Link）
    socials: ["google", "x", "github"],  // 社交登录
    analytics: true,
  },
});

// 使用
export function AppKitButton() {
  return <appkit-button />;  // Web Component（框架无关）
}

// AppKit 的优势：
// ✅ 多框架支持（React / Vue / vanilla JS）
// ✅ 内置社交登录和邮箱登录
// ❌ 耦合 WalletConnect —— 必须注册 projectId
// ❌ 轻量场景 overkill
```

### 4. Privy（嵌入式钱包 + 渐进式上手）

```typescript
// Privy 的特色：允许用户用邮箱/Google 登录，自动创建嵌入式钱包
import { PrivyProvider } from "@privy-io/react-auth";
import { mainnet, base } from "viem/chains";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <PrivyProvider
      appId={process.env.NEXT_PUBLIC_PRIVY_APP_ID!}
      config={{
        loginMethods: ["email", "google", "twitter", "wallet"],
        embeddedWallets: {
          createOnLogin: "users-without-wallets", // 没有钱包的用户自动创建一个
        },
        defaultChain: base,
        supportedChains: [mainnet, base],
        appearance: {
          theme: "dark",
          accentColor: "#4c82fb",
        },
      }}
    >
      {children}
    </PrivyProvider>
  );
}

// 使用
import { usePrivy, useWallets } from "@privy-io/react-auth";

function WalletWidget() {
  const { login, authenticated, ready } = usePrivy();
  const { wallets } = useWallets();

  if (!ready) return null;

  if (!authenticated) {
    return <button onClick={login}>Log in</button>;
  }

  const embeddedWallet = wallets.find(w => w.walletClientType === "privy");
  // embeddedWallet 可以像普通 EOA 一样签名/发送交易

  return <p>Logged in: {embeddedWallet?.address}</p>;
}

// Privy 的优势：
// ✅ 不需要 MetaMask —— 用邮箱登录即可获得钱包
// ✅ 渐进式：先邮箱，后可选连接外部钱包
// ❌ 不支持所有链（以 EVM L2 为主）
// ❌ 服务端托管钱包 —— 非完全自托管
```

### 5. 四种方案对比

| 特性 | RainbowKit | ConnectKit | AppKit (Reown) | Privy |
|------|-----------|------------|----------------|-------|
| Bundle 大小 | ~80KB | ~25KB | ~60KB | ~120KB |
| 主题定制 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| 多链支持 | wagmi chains | wagmi chains | AppKit networks | 有限 |
| 社交登录 | ❌ | ❌ | ✅ | ✅ |
| 嵌入式钱包 | ❌ | ❌ | ❌ | ✅ |
| EIP-6963 | ✅ | ✅ | ✅ | ❌ |
| 最佳场景 | 标准 dApp | 轻量 dApp | 多平台 | 大众用户 |

## 核心原理

### EIP-6963：多钱包发现的标准化事件协议

`window.ethereum` 是单一提供者模式——如果用户同时安装 MetaMask 和 Rabby，只有一个能在 `window.ethereum` 中。EIP-6963 通过**发布-订阅模式**解决这个根本问题：

```mermaid
sequenceDiagram
    participant dApp as dApp (监听器)
    participant MM as MetaMask
    participant Rabby as Rabby Wallet
    participant CB as Coinbase Wallet

    dApp->>dApp: 注册监听器<br/>window.addEventListener("eip6963:announceProvider")
    dApp->>dApp: 发送请求<br/>window.dispatchEvent(new Event("eip6963:requestProvider"))
    
    MM->>dApp: eip6963:announceProvider<br/>{ rdns: "io.metamask", uuid, provider }
    Rabby->>dApp: eip6963:announceProvider<br/>{ rdns: "com.rabby", uuid, provider }
    CB->>dApp: eip6963:announceProvider<br/>{ rdns: "com.coinbase.wallet", uuid, provider }
    
    dApp->>dApp: 展示所有已安装钱包列表<br/>用户选择
```

核心字段：
- **rdns**：反向域名标识（`io.metamask`、`com.rabby`）——唯一且不可伪造（由浏览器扩展的 manifest 确定）
- **uuid**：此提供者实例的唯一标识（防重连）
- **provider**：EIP-1193 兼容的 provider（`request`、`on`、`removeListener`）

### WalletConnect v2 的中继协议与 session 管理

WalletConnect v2 使用 **JSON-RPC over WebSocket relay** 协议，而非直接的 P2P 连接：

```
dApp ←→ Relay (bridge.walletconnect.com) ←→ Wallet (手机端)
         ↑ 中继服务器：转发加密消息
```

**pairing 与 session 的区别**：
- **Pairing**：dApp 和 Wallet 之间的一次性"握手"，生成对称密钥用于后续加密通信
- **Session**：在此 pairing 上建立的具体连接会话——一个 pairing 可以有多个 session（多链场景）

```mermaid
graph TD
    dApp["dApp<br/>(浏览器)"] -->|"wc: URI<br/>(QR码/Deep Link)"| QR["扫码连接"]
    QR --> Wallet["Wallet<br/>(手机)"]
    
    Wallet -->|"session_proposal"| Relay["Relay Server"]
    Relay -->|"转发"| dApp
    
    dApp -->|"session_approve<br/>(批准的链、账户)"| Relay
    Relay -->|"转发"| Wallet
    
    Wallet -->|"session_request<br/>(签名/交易请求)"| Relay
    Relay -->|"转发"| dApp
    
    dApp -->|"session_response<br/>(签名结果)"| Relay
    Relay -->|"转发"| Wallet
```

### Privy 的 MPC 密钥分片架构

Privy 使用 **MPC（多方计算）+ TEE（可信执行环境）**来管理嵌入式钱包的私钥：

```
私钥 = Share_A ⊕ Share_B ⊕ Share_C（XOR 恢复）

Share_A: 存储在 AWS us-east-1 的 Nitro Enclave (TEE)
Share_B: 存储在 AWS eu-west-1 的 Nitro Enclave
Share_C: 存储在 GCP asia-southeast-1 的 HSM

认证流程：
  1. 用户登录（Google/Email）→ 获得 JWT token
  2. 向每个 Enclave 发送 token + 签名请求
  3. 每个 Enclave 本地验证 token 后用自己持有的 share 执行部分签名
  4. 合并部分签名 → 生成完整签名 → 返回给用户
```

这种架构的安全性：
- 任何单一 Enclave/HSM 被攻破不能恢复完整私钥（需要攻破 3 个地域的独立系统）
- 签名在 Enclave 内完成（TEE 保证代码不可篡改，外部无法读取内存）
- 用户认证和私钥恢复是分离的（JWT 泄露不等于私钥泄露）

## 面试痛点与核心逻辑

### Q1: EIP-6963 解决了什么问题？为什么 `window.ethereum` 不够？

**核心逻辑**：`window.ethereum` 是单提供者设计——如果用户装了 MetaMask 和 Rabby，只有最后一个注入的插件的 provider 在 `window.ethereum` 上。EIP-6963 定义了一个标准化事件 `eip6963:announceProvider`，每个钱包广播自己的 `rdns` + `uuid` + `provider`，dApp 监听并展示所有已安装钱包列表让用户选择。这解决了"只能连 MetaMask"的痛点，但 2024 年仍需 fallback 支持未实现 EIP-6963 的旧版钱包。

### Q2: WalletConnect v2 vs v3 的核心变化？

**核心逻辑**：v2 使用 `@walletconnect/web3wallet` + 自定义 relay，需要 dApp 管理 session 和 pairing。v3（AppKit）大幅简化，使用单一 `createAppKit` 调用。但 v3 目前 beta，且强依赖 WalletConnect Cloud（必须注册 projectId）。v2 的优势是完全去中心化（可自建 relay），v3 的优势是开箱即用。安全视角：bridge server 是中心化风险——bridge 能看到连接信息（不含私钥）。

### Q3: 移动端钱包连接的挑战和最佳实践？

**核心逻辑**：移动端浏览器不支持扩展（除了少数如 MetaMask Browser），方案有：(1) WalletConnect QR 码（慢但通用）；(2) Deep Link（`metamask://` 唤起钱包应用——iOS 对非 https scheme 有限制）；(3) 渐进式 Web 应用（PWA）中可以使用 Trust Wallet 的 `trustwallet://` deep link。最佳实践是 fallback 链：先尝试 `window.ethereum`，若不存在则展示 WalletConnect QR + Deep Link 按钮。

### Q4: Privy 的嵌入式钱包安全性——用户的私钥在哪？

**核心逻辑**：Privy 使用 MPC（多方计算）+ TEE（可信执行环境）管理私钥分片——用户的私钥分为多份存储在不同 AWS region 的 HSM 中。登录时通过认证 token 重组签名。用户不可导出私钥（除非开启 recovery 模式）。安全等级介于托管交易所和自托管钱包之间——对 mass adoption 足够但对大额 DeFi 不够。Privy 也支持用户连接外部钱包覆盖嵌入式钱包。

### Q5: 如何处理用户切换钱包账户（Accounts Changed）事件？

**核心逻辑**：MetaMask 等钱包通过 `accountsChanged` 事件通知 dApp 用户切换了账户。wagmi 默认监听此事件，自动更新 `useAccount` 的返回值。但 RainbowKit 在此基础上做了 UX 优化：切换账户后自动保持连接（不弹出重新签名请求）。问题：用户切换账户后，之前签名的 permit 已失效，UI 中的 allowance 需要重新获取——`useReadContract` 应设置合适的 `staleTime` 来确保数据刷新。

### 🔥🔥🔥🔥🔥 Q6: MetaMask 的 `window.ethereum` 注入机制？EIP-1193 和 EIP-6963 有什么区别？

**核心逻辑**：`window.ethereum` 是浏览器扩展通过**内容脚本（content script）**向页面注入的全局对象。注入时机是在 DOM 加载完成后（`DOMContentLoaded` 之前），通过 `window.postMessage` 或直接操作页面 JavaScript 环境。由于浏览器扩展共享同一个 `window` 命名空间，多个钱包扩展会互相覆盖——**最后注入的扩展独占 `window.ethereum`**。

```mermaid
sequenceDiagram
    participant Page as dApp 页面
    participant CS as Content Script<br/>(MetaMask)
    participant CS2 as Content Script<br/>(Rabby)
    participant BG as Background Script<br/>(Service Worker)
    
    Note over Page: 页面开始加载
    Page->>Page: DOM 解析中...
    
    CS-->>Page: inject script → window.ethereum<br/>(MetaMask 先注入)
    Note over Page: window.ethereum = MetaMask provider
    
    CS2-->>Page: inject script → window.ethereum<br/>(Rabby 后注入，覆盖！)
    Note over Page: window.ethereum = Rabby provider<br/>⚠️ MetaMask 被覆盖！
    
    Page->>Page: dApp 代码执行<br/>只能看到 Rabby
    
    rect rgb(60, 80, 60)
        Note over Page,CS2: EIP-6963 方案：多钱包共存
    end
    
    Page->>Page: 注册 eip6963:announceProvider 监听器
    CS-->>Page: dispatchEvent(announceProvider)<br/>{rdns: "io.metamask", provider}
    CS2-->>Page: dispatchEvent(announceProvider)<br/>{rdns: "com.rabby", provider}
    Note over Page: dApp 获得所有钱包列表<br/>用户自由选择
```

> 📖 **时序图解读**：传统 `window.ethereum` 模式下只有最后一个注入的钱包可见。EIP-6963 通过事件机制让每个钱包独立广播，dApp 监听并收集所有钱包供用户选择——这是从"赢家通吃"到"共生共存"的范式转变。

**EIP-1193 vs EIP-6963 核心区别**：

| 维度 | EIP-1193 | EIP-6963 |
|------|----------|----------|
| 角色 | 定义 Provider API 规范 | 定义多钱包发现协议 |
| 内容 | `request({method, params})`、`on`、`removeListener` | `announceProvider` / `requestProvider` 事件 |
| 解决的问题 | 钱包如何与 dApp 通信 | 用户如何从多个钱包中选择 |
| 钱包数量 | 单一（`window.ethereum` 只有一个） | 多个（每个钱包独立 announce） |
| 字段 | `chainId`、`networkVersion`、`selectedAddress` | `rdns`（反向域名）、`uuid`、`icon`、`name` |
| 2024 采用率 | 100%（所有钱包） | ~60%（MetaMask、Rabby、OKX；Trust Wallet、Coinbase 部分支持） |

**面试深度**：面试官可能追问"内容脚本如何注入 `window.ethereum`？"——技术上有两种方式：(1) **直接注入 `<script>` 标签**：content script 创建一个 `<script>` 元素，设置其 `src` 为扩展内的 `inpage.js`，插入页面 DOM。这个脚本运行在页面的 JavaScript 上下文中（非扩展的隔离上下文），可以直接赋值 `window.ethereum`。(2) **`window.postMessage` 桥接**：inpage script 和 content script 通过 `window.postMessage` 通信，content script 再通过 `chrome.runtime.sendMessage` 与 background script 通信。

### 🔥🔥🔥🔥 Q7: WalletConnect v2 的配对（Pairing）和会话（Session）管理流程？

**核心逻辑**：WalletConnect v2 使用**中继服务器（Relay Server）**作为 dApp 和 Wallet 之间的消息代理，而非直接 P2P 连接。核心概念区分：
- **Pairing**：一次性握手，生成对称加密密钥（`symKey`），用于后续 session 的所有加密通信
- **Session**：在 pairing 之上建立的具体连接，包含批准的链（`chains`）、账户（`accounts`）、方法（`methods`）

```mermaid
sequenceDiagram
    participant dApp as dApp<br/>(浏览器)
    participant Relay as Relay Server<br/>(bridge.walletconnect.com)
    participant Wallet as Wallet<br/>(手机 App)
    
    rect rgb(40, 60, 80)
        Note over dApp,Wallet: Phase 1: Pairing（配对）
    end
    
    dApp->>dApp: 生成 pairing topic + symKey
    dApp->>dApp: 构造 wc: URI<br/>(含 relay protocol, symKey, handshake topic)
    dApp-->>Wallet: wc: URI 传输<br/>(QR码 / Deep Link / 剪贴板)
    Wallet->>Wallet: 解析 URI，提取 symKey
    Wallet->>Relay: subscribe(pairing topic)
    Note over dApp,Wallet: Pairing 建立 ✅<br/>后续消息用 symKey 加密
    
    rect rgb(60, 40, 80)
        Note over dApp,Wallet: Phase 2: Session Proposal（会话提议）
    end
    
    dApp->>dApp: 构造 session_proposal<br/>(required chains, methods, events)
    dApp->>Relay: publish(pairing topic, encrypted proposal)
    Relay->>Wallet: 转发 encrypted proposal
    Wallet->>Wallet: 解密 → 用户确认<br/>选择账户 + 链
    
    rect rgb(80, 40, 60)
        Note over dApp,Wallet: Phase 3: Session Approval（会话批准）
    end
    
    Wallet->>Wallet: 生成 session topic
    Wallet->>Relay: publish(pairing topic, encrypted session_approve)
    Relay->>dApp: 转发 encrypted session_approve
    dApp->>dApp: 解密 → 提取 session topic<br/>+ 批准的 accounts/chains
    dApp->>Relay: subscribe(session topic)
    Note over dApp,Wallet: Session 建立 ✅<br/>可以发送签名/交易请求
    
    rect rgb(80, 60, 40)
        Note over dApp,Wallet: Phase 4: Request/Response（请求响应）
    end
    
    dApp->>Relay: publish(session topic, encrypted<br/>eth_sendTransaction request)
    Relay->>Wallet: 转发
    Wallet->>Wallet: 解密 → 用户签名
    Wallet->>Relay: publish(session topic, encrypted response)
    Relay->>dApp: 转发签名结果
    Note over dApp,Wallet: 所有消息端到端加密<br/>Relay 无法读取内容
```

> 📖 **时序图解读**：四个阶段对应四个独立的加密通道。Pairing 是一次性握手（可复用），Session 是每次连接的具体会话。核心安全属性：Relay 只做消息转发，无法解密消息内容（端到端加密）；symKey 通过 QR 码传输（物理隔离，无法被网络中间人截获）。

**Session 的生命周期管理**：

| 事件 | 触发方 | 含义 |
|------|-------|------|
| `session_proposal` | dApp | dApp 请求建立新 session |
| `session_approve` | Wallet | 用户批准 session |
| `session_reject` | Wallet | 用户拒绝 |
| `session_update` | 任一方 | 更新 chains/accounts/methods |
| `session_delete` | 任一方 | 断开连接（用户主动断开 或 dApp 调用 disconnect） |
| `session_expire` | 自动 | Session 超时（默认 7 天无活动） |

### 🔥🔥🔥 Q8: 为什么移动端 Web3 dApp 必须用 WalletConnect 而不是 injected provider？

**核心逻辑**：移动端浏览器的根本限制——**iOS Safari 和 Android Chrome 不支持浏览器扩展**。因此没有 `window.ethereum`。解决方案栈：

| 方案 | 原理 | 体验 | 适用场景 |
|------|------|------|---------|
| **WalletConnect QR** | 扫码配对 → relay 通信 | ⭐⭐⭐ 跳出应用 | 通用方案，所有手机 |
| **Deep Link** (`metamask://`) | URL Scheme 唤起钱包 App | ⭐⭐⭐⭐ 一键跳转 | iOS Universal Links / Android App Links 支持时 |
| **MetaMask Mobile Browser** | 内置 dApp 浏览器，自带 `window.ethereum` | ⭐⭐⭐⭐⭐ 原生体验 | 仅 MetaMask 用户 |
| **PWA + Trust Wallet** | `trustwallet://` deep link | ⭐⭐⭐ | iOS 对非 https scheme 有限制 |
| **WalletConnect 推送** | 推送通知 → 点击唤起钱包 | ⭐⭐⭐⭐ 被动触发 | 需要钱包支持通知推送 |

**最佳实践（fallback 链）**：

```typescript
// 移动端钱包连接 fallback 策略
async function connectMobile() {
  // 1. 先检查是否有 injected provider（如 MetaMask Mobile Browser）
  if (typeof window !== "undefined" && window.ethereum) {
    return connectInjected(); // 直接注入
  }
  
  // 2. 用 WalletConnect QR（通用方案）
  const wcUri = await walletConnectClient.connect({
    pairingTopic: await createPairing(),
  });
  
  // 3. 展示 QR 码 + Deep Link 按钮（fallback）
  showQRCode(wcUri);
  
  // 4. 尝试 Deep Link（如果安装了钱包 App）
  const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
  if (isMobile) {
    // iOS 用 Universal Link，Android 用 Intent URL
    window.location.href = `https://metamask.app.link/wc?uri=${encodeURIComponent(wcUri)}`;
  }
}
```

**面试深度**：面试官可能追问"WalletConnect 的 QR 码包含什么信息？"——答案：QR 码编码了 `wc:` URI，包含：(1) `protocol`（如 `wc` 或 `ethereum`），(2) `handshakeTopic`（配对主题，用于 relay 订阅），(3) `symKey`（32 字节对称密钥，base64 编码），(4) `relay`（中继服务器地址）。之所以能通过"扫一扫"来交换加密密钥，正是利用了 QR 码的物理隔离特性——攻击者无法通过网络嗅探获取 QR 内容。

### 🔥🔥🔥🔥 Q9: EIP-6963 多钱包发现机制解决了什么问题？底层原理是什么？

**核心逻辑**：EIP-6963 定义了两个标准化事件，构成一个"发布-订阅"协议：

1. **`eip6963:announceProvider`**（发布）：钱包扩展启动时通过 `window.dispatchEvent()` 广播自己的 `provider` 对象，附带：
   - `rdns`（Reverse Domain Name）：如 `io.metamask`、`com.rabby`，由 Chrome 扩展的 manifest.json 中的 `externally_connectable` 字段确保唯一性和不可伪造性
   - `uuid`：每次注入的全局唯一标识（防止重连时重复处理）
   - `name`：钱包人类可读名称（如 "MetaMask"）
   - `icon`：钱包图标的 data URI
   - `provider`：EIP-1193 兼容的 provider 对象

2. **`eip6963:requestProvider`**（请求）：dApp 主动请求所有已安装钱包重新广播——适用于 dApp 在钱包注入后加载的场景（延迟加载/SPA 路由切换）

```mermaid
graph TD
    subgraph dApp["dApp 端"]
        Listen["注册监听器<br/>window.addEventListener<br/>('eip6963:announceProvider', handler)"]
        Store["存储到 Map<br/>rdns → {provider, name, icon, uuid}"]
        UI["渲染钱包选择列表<br/>用户点击选择"]
        Dispatch["dispatchEvent<br/>(new Event<br/>('eip6963:requestProvider'))"]
    end
    
    subgraph Wallet1["MetaMask 扩展"]
        MM_Inpage["inpage.js 执行"]
        MM_Event["dispatchEvent<br/>(CustomEvent('announceProvider',<br/>{detail: {rdns:'io.metamask',...}}))"]
    end
    
    subgraph Wallet2["Rabby 扩展"]
        Rabby_Inpage["inpage.js 执行"]
        Rabby_Event["dispatchEvent<br/>(CustomEvent('announceProvider',<br/>{detail: {rdns:'com.rabby',...}}))"]
    end
    
    Listen --> Store
    MM_Inpage --> MM_Event
    Rabby_Inpage --> Rabby_Event
    MM_Event --> Listen
    Rabby_Event --> Listen
    Store --> UI
    Dispatch --> MM_Event
    Dispatch --> Rabby_Event
    
    style dApp fill:#4ade80,color:#000
    style Wallet1 fill:#f59e0b,color:#000
    style Wallet2 fill:#3b82f6,color:#000
```

> 📖 **流程图解读**：dApp 注册监听器后，所有已安装的钱包扩展各自独立广播，dApp 收集到完整列表。`requestProvider` 事件用于处理"dApp 晚于钱包加载"的场景——dApp 发出请求后，钱包重新 announce。

**解决的问题对比**：

| 问题 | 无 EIP-6963 | 有 EIP-6963 |
|------|-----------|-----------|
| 多钱包共存 | ❌ 最后注入的独占 `window.ethereum` | ✅ 每个钱包独立 announce |
| 用户选择权 | ❌ 只能连 MetaMask（默认） | ✅ 列出所有钱包供选择 |
| 钱包身份伪造 | ⚠️ 任何扩展都能覆盖 `window.ethereum` | ✅ `rdns` 由扩展 manifest 保证唯一性 |
| 动态注入 | ⚠️ 注入时机不可控 | ✅ `requestProvider` 主动拉取 |
| 向后兼容 | ✅ 所有钱包支持 EIP-1193 | ⚠️ 需要 fallback 到 `window.ethereum` |

**面试深度**：面试官可能追问"EIP-6963 的 `rdns` 如何保证不可伪造？"——答案：Chrome 扩展的 `manifest.json` 中的 `externally_connectable` 字段限制了哪些网页可以和扩展通信。`rdns` 对应扩展的 Chrome Web Store ID（如 `nkbihfbeogaeaoehlefnkodbefgpgknn` 是 MetaMask 的 ID），这个 ID 在 Chrome Web Store 中全局唯一。其他扩展无法声明相同的 `externally_connectable` 源——即使它们声明了 `io.metamask` 作为 `rdns`，它们无法伪装 MetaMask 的扩展 ID，因此无法通过 `externally_connectable` 验证。

## 参考资料

- [WalletConnect Documentation](https://docs.walletconnect.com/) — WalletConnect 官方文档（Web3Wallet、Sign、Chat）
- [EIP-6963: Multi Injected Provider Discovery](https://eips.ethereum.org/EIPS/eip-6963) — 多钱包注入提供者发现标准
- [EIP-1193: Ethereum Provider JavaScript API](https://eips.ethereum.org/EIPS/eip-1193) — `window.ethereum` 提供者 API 标准
- [WalletConnect Web3Modal](https://docs.walletconnect.com/appkit/react/core/installation) — Web3Modal/AppKit 集成文档
- [MetaMask Provider API](https://docs.metamask.io/wallet/reference/provider-api/) — MetaMask 对 EIP-1193 的实现参考
- [RainbowKit Custom Wallets](https://www.rainbowkit.com/docs/custom-wallet-list) — 自定义钱包列表（EIP-6963 集成）
- [wagmi Wallet Connection Guide](https://wagmi.sh/react/guides/connect-wallet) — wagmi 钱包连接完整指南
