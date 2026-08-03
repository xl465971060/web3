# SIWE (Sign-In with Ethereum) 签名登录：EIP-4361 标准实现

## 学习路线图

```mermaid
graph TD
    START["🚀 SIWE 签名登录"] --> EIP["1. EIP-4361 标准<br/>消息格式规范"]
    EIP --> FLOW["2. 签名流程<br/>connect → nonce → sign → verify"]
    FLOW --> FRONTEND["3. 前端实现<br/>React + wagmi + viem"]
    FLOW --> BACKEND["4. 后端验证<br/>verifySignature + nonce + expiry"]
    FRONTEND --> FULL["5. 完整示例<br/>端到端可运行代码"]
    BACKEND --> FULL
    FULL --> SECURITY["6. 安全考量<br/>域名绑定 · chainId · 重放防护"]
    SECURITY --> INTERVIEW["🎯 面试 3 题"]

    style START fill:#10b981,color:#fff
    style EIP fill:#3b82f6,color:#fff
    style FLOW fill:#8b5cf6,color:#fff
    style FRONTEND fill:#f59e0b,color:#000
    style BACKEND fill:#f59e0b,color:#000
    style FULL fill:#ef4444,color:#fff
    style SECURITY fill:#dc2626,color:#fff
    style INTERVIEW fill:#6b7280,color:#fff
```

> 🔑 SIWE 是以太坊生态的"用钱包登录"标准——替代传统的邮箱/密码注册，让用户用一个签名就能证明身份。理解 EIP-4361 规范 → 掌握前后端完整实现 → 关注安全细节——循序渐进即可。

---

## 背景与痛点

Web3 dApp 的用户认证面临独特挑战：

- **传统登录不适用**：邮箱 + 密码的 Web2 模式与去中心化理念冲突，用户已经在钱包中持有身份（地址），为什么要再创建一套凭据？
- **"连接钱包 ≠ 登录"**：MetaMask 连接只证明用户"有这个地址"，不证明用户"是这个地址的持有者"。任何人都可以 claiming 任意地址。
- **签名即身份**：以太坊账户的本质是公私钥对——能用私钥签名的就是持有者。这天然适合做身份认证。
- **JWT 会话管理**：签名验证通过后，后端签发 JWT session token，后续 API 请求用 JWT 鉴权——与传统 Web2 完全兼容。

**EIP-4361（Sign-In with Ethereum，简称 SIWE）** 定义了一套标准化的签名消息格式和验证流程。它让"用钱包登录"变得像 OAuth 一样标准化，被各大 dApp（OpenSea、Uniswap、Aave）广泛采用。

---

## 一、EIP-4361 消息格式详解

### 1.1 标准消息结构

SIWE 定义了一条结构化的、人类可读的签名消息，所有字段用换行符分隔。一个完整的 SIWE 消息如下：

```
example.com wants you to sign in with your Ethereum account:
0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2

Welcome to Web3 dApp! Signing this message proves you own this wallet.

URI: https://example.com/login
Version: 1
Chain ID: 1
Nonce: 3284571
Issued At: 2024-12-15T08:30:00Z
Expiration Time: 2024-12-15T12:30:00Z
Not Before: 2024-12-15T08:00:00Z
Request ID: my-request-abc123
Resources:
- ipfs://bafybeiemxf5abjwjbikoz4mc3a3dla6ual3jsgpdr4cjr3oz3evfyavhwq/
- https://example.com/my-web2-resource
```

### 1.2 各字段详解

| 字段 | 必填 | 格式 | 说明 |
|------|:---:|------|------|
| **第一行（域名）** | ✅ | `{domain} wants you to sign in...` | 声明签名的上下文域名，前端必须展示给用户 |
| **第二行（地址）** | ✅ | 0x 开头的 40 字符 hex | 签发签名的以太坊地址 |
| **第三行（声明）** | ❌ | 自由文本 | 可选声明（如 "Welcome back!"） |
| **第四行（空行）** | ✅ | `\n` | 声明部分与字段部分的视觉分隔 |
| **URI** | ✅ | RFC 3986 URI | 发起签名请求的 dApp URI |
| **Version** | ✅ | `"1"` | SIWE 标准版本号 |
| **Chain ID** | ✅ | 整数 | EIP-155 链 ID，防止跨链重放 |
| **Nonce** | ✅ | 随机字符串 | 防重放的核心——每次签名必须不同 |
| **Issued At** | ✅ | ISO 8601 | 消息签发时间 |
| **Expiration Time** | ❌ | ISO 8601 | 签名过期时间（超过后签名无效） |
| **Not Before** | ❌ | ISO 8601 | 签名在此时间之前无效 |
| **Request ID** | ❌ | 字符串 | 请求追踪 ID |
| **Resources** | ❌ | URI 列表 | 签名授权的资源（可多个） |

### 1.3 为什么需要这么多字段？

```
传统签名: "Login: 123456" + sign(msg)
  └─ 问题: 签名可以被重放到任何网站，无法区分上下文

SIWE 签名: "myapp.com wants you to sign in...\nURI: https://myapp.com\nNonce: 123\n..."
  └─ 每条签名都绑定到特定域名 + 链 + 时间 + 一次性 nonce
  └─ 签名在 example.com 有效，在 attacker.com 无效
  └─ 签名仅在一次登录流程中有效，nonce 用完即作废
```

---

## 二、前端签名流程

### 2.1 完整流程

```
┌─ 用户 ───────────┐    ┌─ 前端 ────────────┐    ┌─ 后端 ───────────┐
│                   │    │                    │    │                   │
│ 1. 点击 "Connect  │───▶│ wagmi connect      │    │                   │
│    Wallet"        │    │ (MetaMask 弹窗)    │    │                   │
│                   │    │                    │    │                   │
│ 2. 批准连接       │◀───│ address 返回       │    │                   │
│                   │    │                    │    │                   │
│ 3. 点击 "Sign In" │───▶│ GET /api/auth/nonce│───▶│ 生成随机 nonce    │
│                   │    │                    │    │ 存入 session/DB   │
│                   │    │◀─────────────────────│ 返回 nonce         │
│                   │    │                    │    │                   │
│                   │    │ 构造 SIWE 消息      │    │                   │
│                   │    │ signMessage(msg) ──▶│    │                   │
│                   │    │ (MetaMask 签名弹窗)  │    │                   │
│                   │    │                    │    │                   │
│ 4. 批准签名       │◀───│ signature 返回      │    │                   │
│                   │    │                    │    │                   │
│                   │    │ POST /api/auth/    │    │                   │
│                   │    │   verify           │───▶│ 解析 SIWE 消息    │
│                   │    │ {message, sig}     │    │ 验证签名 ✅        │
│                   │    │                    │    │ 验证 nonce ✅      │
│                   │    │                    │    │ 验证过期 ✅        │
│                   │    │                    │    │ 验证域名 ✅        │
│                   │    │                    │    │ 验证 chainId ✅    │
│                   │    │◀─────────────────────│ 签发 JWT           │
│                   │    │                    │    │                   │
│                   │    │ JWT → localStorage  │    │                   │
│ 5. 登录成功       │◀───│ 重定向到 /dashboard │    │                   │
│                   │    │                    │    │                   │
└───────────────────┘    └────────────────────┘    └───────────────────┘
```

### 2.2 关键步骤

1. **获取 Nonce**：前端请求后端生成一次性随机数。这是防重放攻击的核心——同一个签名只能用一次。
2. **构造 SIWE 消息**：前端用标准格式拼接消息字符串，包含域名、地址、nonce、chainId、时间戳等。
3. **用户签名**：使用 wagmi 的 `signMessage` 调用 MetaMask，用户在钱包中确认签名（能看到完整的 SIWE 消息内容）。
4. **发送验证**：将消息原文 + 签名结果发送到后端，后端解析并验证所有字段。
5. **获取 JWT**：验证通过后后端签发 JWT token，前端存储用于后续 API 请求鉴权。

---

## 三、完整代码实现

### 3.1 安装依赖

```bash
npm install wagmi viem @wagmi/core @wagmi/connectors siwe
```

`siwe` 是官方提供的 SIWE 解析/验证库，支持前后端。

### 3.2 前端：React + wagmi 完整实现

```tsx
// components/SiweLogin.tsx
import { useState } from 'react';
import { useAccount, useConnect, useDisconnect, useSignMessage } from 'wagmi';
import { injected } from 'wagmi/connectors';
import { SiweMessage } from 'siwe';

interface AuthState {
  address: string;
  nonce: string;
}

export function SiweLogin() {
  const { address, isConnected } = useAccount();
  const { connect } = useConnect();
  const { disconnect } = useDisconnect();
  const { signMessageAsync } = useSignMessage();

  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [token, setToken] = useState<string | null>(null);

  // 步骤 1 & 2：获取 nonce 并构造 SIWE 消息进行签名
  async function handleSignIn() {
    if (!address) return;
    setLoading(true);
    setError(null);

    try {
      // --- Step 1: 从后端获取 nonce ---
      const nonceRes = await fetch('/api/auth/nonce', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ address }),
      });
      const { nonce } = await nonceRes.json();

      // --- Step 2: 构造 SIWE 消息 ---
      const siweMessage = new SiweMessage({
        domain: window.location.host,                     // 域名绑定
        address: address,                                 // 钱包地址
        statement: 'Welcome to Web3 dApp! Sign to prove you own this wallet.',
        uri: window.location.origin,                      // dApp URI
        version: '1',
        chainId: 1,                                       // 主网
        nonce: nonce,                                     // 一次性随机数
        issuedAt: new Date().toISOString(),
        expirationTime: new Date(Date.now() + 4 * 60 * 60 * 1000).toISOString(),  // 4小时过期
      });

      const message = siweMessage.prepareMessage();       // 格式化为标准 ABNF 消息

      // --- Step 3: 用户签名 ---
      const signature = await signMessageAsync({ message });

      // --- Step 4: 发送后端验证 ---
      const verifyRes = await fetch('/api/auth/verify', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message, signature }),
      });

      if (!verifyRes.ok) {
        const { error: errMsg } = await verifyRes.json();
        throw new Error(errMsg || 'Verification failed');
      }

      const { token: jwt } = await verifyRes.json();

      // --- Step 5: 存储 JWT ---
      localStorage.setItem('auth_token', jwt);
      setToken(jwt);

    } catch (err: any) {
      // 用户拒绝签名会抛出 4001
      if (err?.code === 4001) {
        setError('You rejected the signature request.');
      } else if (err?.message?.includes('nonce')) {
        setError('Session expired. Please refresh and try again.');
      } else {
        setError(err?.message || 'Login failed');
      }
    } finally {
      setLoading(false);
    }
  }

  // 未连接钱包 — 显示连接按钮
  if (!isConnected) {
    return (
      <button onClick={() => connect({ connector: injected() })}>
        Connect Wallet
      </button>
    );
  }

  // 已登录 — 显示用户信息
  if (token) {
    return (
      <div>
        <p>✅ Signed in as {address?.slice(0, 6)}...{address?.slice(-4)}</p>
        <button onClick={() => {
          localStorage.removeItem('auth_token');
          setToken(null);
          disconnect();
        }}>
          Sign Out
        </button>
      </div>
    );
  }

  // 已连接但未登录 — 显示签名登录按钮
  return (
    <div>
      <p>Wallet: {address?.slice(0, 6)}...{address?.slice(-4)}</p>
      <button onClick={handleSignIn} disabled={loading}>
        {loading ? 'Signing...' : 'Sign In with Ethereum'}
      </button>
      {error && <p style={{ color: 'red' }}>{error}</p>}
    </div>
  );
}
```

### 3.3 前端：与 wagmi 配置集成

```tsx
// config/wagmi.ts
import { http, createConfig } from 'wagmi';
import { mainnet, sepolia } from 'wagmi/chains';
import { injected, walletConnect } from 'wagmi/connectors';

export const config = createConfig({
  chains: [mainnet, sepolia],
  connectors: [
    injected(),                                                       // MetaMask / Rabby
    walletConnect({ projectId: import.meta.env.VITE_WC_PROJECT_ID }), // WalletConnect v2
  ],
  transports: {
    [mainnet.id]: http(),
    [sepolia.id]: http(),
  },
});

// app/layout.tsx — 包裹 WagmiProvider
import { WagmiProvider } from 'wagmi';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { config } from '@/config/wagmi';

const queryClient = new QueryClient();

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={config}>
      <QueryClientProvider client={queryClient}>
        {children}
      </QueryClientProvider>
    </WagmiProvider>
  );
}
```

---

## 四、后端验证实现

### 4.1 Node.js + Express 示例

```typescript
// server/auth.ts
import express from 'express';
import { SiweMessage } from 'siwe';
import { randomBytes } from 'crypto';
import jwt from 'jsonwebtoken';

const app = express();
app.use(express.json());

const JWT_SECRET = process.env.JWT_SECRET || 'your-secret-key';
const NONCE_TTL = 5 * 60 * 1000;  // nonce 5 分钟有效

// 内存存储 nonce（生产环境用 Redis）
const nonceStore = new Map<string, { nonce: string; expires: number }>();

// ────────── GET /api/auth/nonce ──────────
app.post('/api/auth/nonce', (req, res) => {
  const { address } = req.body;

  if (!address || !/^0x[a-fA-F0-9]{40}$/.test(address)) {
    return res.status(400).json({ error: 'Invalid address' });
  }

  // 生成 32 字节随机 nonce
  const nonce = randomBytes(32).toString('hex');

  // 存储 nonce（绑定到地址，5 分钟过期）
  nonceStore.set(address.toLowerCase(), {
    nonce,
    expires: Date.now() + NONCE_TTL,
  });

  res.json({ nonce });
});

// ────────── POST /api/auth/verify ──────────
app.post('/api/auth/verify', async (req, res) => {
  const { message, signature } = req.body;

  if (!message || !signature) {
    return res.status(400).json({ error: 'Missing message or signature' });
  }

  try {
    // 1. 解析 SIWE 消息
    const siweMessage = new SiweMessage(message);

    // 2. 验证签名（siwe 库内部调用 ecrecover）
    const { data: fields } = await siweMessage.verify({ signature });

    const userAddress = fields.address.toLowerCase();

    // 3. 验证 nonce（防重放）
    const stored = nonceStore.get(userAddress);
    if (!stored) {
      return res.status(401).json({ error: 'Nonce not found. Request a new one.' });
    }
    if (Date.now() > stored.expires) {
      nonceStore.delete(userAddress);
      return res.status(401).json({ error: 'Nonce expired. Request a new one.' });
    }
    if (stored.nonce !== fields.nonce) {
      return res.status(401).json({ error: 'Invalid nonce.' });
    }

    // 4. 验证过期时间
    if (fields.expirationTime && new Date(fields.expirationTime) < new Date()) {
      return res.status(401).json({ error: 'Signature expired.' });
    }

    // 5. 验证域名（防跨站重放）
    if (fields.domain !== 'localhost:3000' && fields.domain !== 'yourdomain.com') {
      return res.status(401).json({ error: `Invalid domain: ${fields.domain}` });
    }

    // 6. 验证 chainId（根据你的业务需要）
    const ALLOWED_CHAINS = [1, 11155111];  // Mainnet + Sepolia
    if (!ALLOWED_CHAINS.includes(fields.chainId)) {
      return res.status(401).json({ error: `Invalid chain ID: ${fields.chainId}` });
    }

    // 7. 验证通过 → 删除 nonce（一次性使用）→ 签发 JWT
    nonceStore.delete(userAddress);

    const token = jwt.sign(
      {
        sub: userAddress,                   // JWT sub = 用户地址
        chainId: fields.chainId,
        iat: Math.floor(Date.now() / 1000),
      },
      JWT_SECRET,
      { expiresIn: '4h' }                  // JWT 有效期 4 小时
    );

    res.json({ token });

  } catch (err: any) {
    console.error('SIWE verification failed:', err);
    res.status(401).json({ error: 'Verification failed' });
  }
});

// ────────── JWT 鉴权中间件 ──────────
export function authMiddleware(req: any, res: any, next: any) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'Missing token' });
  }

  try {
    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, JWT_SECRET);
    req.user = decoded;  // { sub: '0x...', chainId: 1, iat: ..., exp: ... }
    next();
  } catch {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}

// 使用中间件保护 API 路由
app.get('/api/user/profile', authMiddleware, (req: any, res) => {
  res.json({ address: req.user.sub, message: 'Protected data' });
});
```

### 4.2 nonce 管理策略

| 方案 | 适用场景 | 优缺点 |
|------|---------|--------|
| **内存 Map** | 单实例开发/测试 | ✅ 简单、零依赖；❌ 重启丢失、不适用多实例 |
| **Redis** | 生产环境 | ✅ 持久化、分布式、支持 TTL；❌ 额外基础设施 |
| **数据库（PostgreSQL）** | 中小项目 | ✅ 不需要额外服务；❌ 需要定期清理过期 nonce |

**Redis 实现**：

```typescript
import Redis from 'ioredis';
const redis = new Redis(process.env.REDIS_URL);

// 生成 nonce
async function createNonce(address: string): Promise<string> {
  const nonce = randomBytes(32).toString('hex');
  await redis.setex(`siwe:nonce:${address.toLowerCase()}`, 300, nonce);  // 5min TTL
  return nonce;
}

// 验证并消耗 nonce
async function verifyNonce(address: string, nonce: string): Promise<boolean> {
  const script = `
    if redis.call('get', KEYS[1]) == ARGV[1] then
      return redis.call('del', KEYS[1])
    else
      return 0
    end
  `;
  const result = await redis.eval(script, 1, `siwe:nonce:${address.toLowerCase()}`, nonce);
  return result === 1;
}
```

Lua 脚本保证 get+delete 的原子性——nonce 被验证后立即删除，防止并发竞争。

---

## 五、安全考量

### 5.1 域名绑定（Domain Binding）

SIWE 消息必须包含发起签名的域名。后端验证时严格检查 `domain` 字段：

```typescript
// ❌ 不安全的通配符验证
if (fields.domain.includes('trusted')) { /* ... */ }

// ✅ 严格白名单验证
const ALLOWED_DOMAINS = ['app.yourapp.com', 'localhost:3000'];
if (!ALLOWED_DOMAINS.includes(fields.domain)) {
  throw new Error('Invalid domain');
}
```

**原理**：如果 `attacker.com` 诱导用户签署了一份 SIWE 消息，该消息的 `domain` 字段会是 `attacker.com`。后端检查 domain 后拒绝，攻击者无法将签名重放到你的服务器。

### 5.2 chainId 验证

```typescript
const ALLOWED_CHAINS = [1, 11155111, 137, 42161];  // 只接受特定链的签名

if (!ALLOWED_CHAINS.includes(fields.chainId)) {
  throw new Error(`Unsupported chain: ${fields.chainId}`);
}
```

防止攻击者用测试网（Sepolia）或陌生链的签名冒充主网用户。不同链上相同地址可能属于不同的人。

### 5.3 issuedAt / expirationTime

```typescript
const MAX_MESSAGE_AGE = 5 * 60 * 1000;  // 消息最大 5 分钟

const issuedAt = new Date(fields.issuedAt);
const now = new Date();

// 签名不能来自未来（时钟偏移）
if (issuedAt.getTime() > now.getTime() + 30_000) {
  throw new Error('IssuedAt is in the future');
}

// 签名不能太旧
if (now.getTime() - issuedAt.getTime() > MAX_MESSAGE_AGE) {
  throw new Error('Message too old');
}

// 如果设置了 expirationTime，也要检查
if (fields.expirationTime && new Date(fields.expirationTime) < now) {
  throw new Error('Signature expired');
}
```

### 5.4 签名消息的不可见性

MetaMask 等钱包在签名时展示的是原始消息文本。SIWE 的人类可读格式是一个安全特性——用户可以实际阅读并验证：

- "这个网站是 app.uniswap.org 吗？"
- "我确实在登录这个网站吗？"

**不要混淆的是**：用户看到的是 `signMessage` 的内容，不是 `personal_sign` 的十六进制前缀版本。使用 `signMessageAsync` 时 wagmi 默认使用 `personal_sign`，但消息内容仍会以纯文本展示给用户。

### 5.5 常见攻击总结

| 攻击方式 | 描述 | SIWE 防护机制 |
|---------|------|-------------|
| **跨站重放** | 攻击者在 site-B 重放 site-A 的签名 | `domain` 字段绑定、`uri` 验证 |
| **跨链重放** | 攻击者在 Polygon 重放 Mainnet 签名 | `chainId` 验证 |
| **签名过期利用** | 使用旧签名反复登录 | `nonce` 一次性使用、`expirationTime` |
| **中间人篡改 nonce** | 攻击者替换 nonce 后让用户签名 | 用户可读的消息展示（钱包中看到完整消息） |
| **前端 nonce 注入** | 恶意 JavaScript 替换 nonce | 后端验证 nonce 是否为服务器签发 |

---

## 六、高频面试题

### Q1: SIWE 和传统的"连接钱包"有什么区别？为什么 dApp 需要 SIWE？

**参考答案**：

- **连接钱包**（`eth_requestAccounts`）：证明用户**可以访问**某个地址的私钥（MetaMask 解锁了），但不证明用户**愿意**代表该地址执行操作。
- **SIWE 签名登录**：用户主动用私钥签名一条包含域名、nonce、时间戳的结构化消息，证明：
  1. 用户持有地址的私钥（密码学证明）
  2. 用户正在与*你的 dApp*交互（域名绑定）
  3. 用户正在*当前会话*中交互（nonce 一次性）
  4. 用户在*有效时间窗口*内交互（expirationTime）

dApp 需要 SIWE 的场景：用户专属功能（个人信息、订单历史）、会话管理（JWT auth）、服务端鉴权（API rate limiting 按地址）。

### Q2: SIWE 的 nonce 为什么重要？后端如何处理 nonce？

**参考答案**：

Nonce 是防重放攻击的核心。如果没有 nonce：

```
用户签名 "login to mydapp.com" → signature_A
攻击者截获 signature_A → 在任何时间重放到后端 → 后端通过验证 → 攻击者以用户身份登录
```

有了 nonce：

```
后端生成 random_nonce_1，发给前端
用户签名 "login to mydapp.com\nNonce: random_nonce_1" → signature_B
后端验证: nonce(random_nonce_1) 存在 → 验证通过 → 删除 nonce
攻击者重放 signature_B → 后端: nonce 不存在 → 拒绝
```

**后端处理 nonce 的最佳实践**：
1. 生成：`crypto.randomBytes(32).toString('hex')`
2. 存储：Redis `SETEX siwe:nonce:{address} 300 {nonce}`（5 分钟 TTL）
3. 验证+删除用 Lua 脚本保证原子性（防止竞态条件）
4. 定期清理过期 nonce（Redis TTL 自动处理，数据库需要 cron job）

### Q3: SIWE 签名可以跨 dApp 使用吗？如何防止？

**参考答案**：

**不能**——这正是 SIWE 设计的核心安全特性。每条 SIWE 消息都包含 `domain` 和 `uri` 字段，后端验证时必须严格检查：

1. **domain 字段**：消息第一行就是域名，比如 `app.uniswap.org wants you to sign in...`。如果用户在 `phishing-uniswap.com` 签名，消息中的 domain 会是 `phishing-uniswap.com`，后端验证时必然失败。
2. **uri 字段**：进一步限定签名上下文到具体的 URI。
3. **nonce 一次性使用**：即使攻击者获取了合法签名，nonce 已被消耗，不能再次使用。

相比传统 JWT 无状态令牌，SIWE 签名天然绑定了**时间、地点、人、目的**（when/where/who/why），使其无法被跨站移植。

> 💡 扩展：如果你想实现"一次签名，多 dApp 通用"的 SSO，可以基于 SIWE 构建一个中心化的身份服务（类似 Web3Auth），但这不是 EIP-4361 的原生目标。SIWE 的标准域是单站点认证。

---

## 扩展阅读

- **[EIP-4361 规范原文](https://eips.ethereum.org/EIPS/eip-4361)**：完整的 ABNF 语法、安全考量
- **[siwe 官方库](https://github.com/spruceid/siwe)**：前后端通用的解析/验证库
- **[wagmi signMessage 文档](https://wagmi.sh/react/api/hooks/useSignMessage)**：React Hooks 签名 API
- **[二、合约安全概述 →](../02-smart-contracts/security-overview)**：合约层面的安全基础
- **[十、安全模块 →](../10-security/vulnerabilities)**：系统学习 Web3 安全

> 💡 SIWE 是以太坊生态的"OAuth"——掌握它不仅仅是学一个 API，而是理解链上身份认证的核心范式：**私钥即身份，签名即授权**。
