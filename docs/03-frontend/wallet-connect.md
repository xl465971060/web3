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

## 参考资料

- [WalletConnect Documentation](https://docs.walletconnect.com/) — WalletConnect 官方文档（Web3Wallet、Sign、Chat）
- [EIP-6963: Multi Injected Provider Discovery](https://eips.ethereum.org/EIPS/eip-6963) — 多钱包注入提供者发现标准
- [EIP-1193: Ethereum Provider JavaScript API](https://eips.ethereum.org/EIPS/eip-1193) — `window.ethereum` 提供者 API 标准
- [WalletConnect Web3Modal](https://docs.walletconnect.com/appkit/react/core/installation) — Web3Modal/AppKit 集成文档
- [MetaMask Provider API](https://docs.metamask.io/wallet/reference/provider-api/) — MetaMask 对 EIP-1193 的实现参考
- [RainbowKit Custom Wallets](https://www.rainbowkit.com/docs/custom-wallet-list) — 自定义钱包列表（EIP-6963 集成）
- [wagmi Wallet Connection Guide](https://wagmi.sh/react/guides/connect-wallet) — wagmi 钱包连接完整指南
