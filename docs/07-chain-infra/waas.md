# WaaS（钱包即服务 / Thirdweb / Privy / Magic）

## 背景与痛点

"助记词"是 Web3 用户增长的最大障碍——要求普通用户管理 12 个单词的助记词，等于把金融级安全责任转嫁给终端用户。WaaS（Wallet-as-a-Service）通过社交登录 + MPC/AA 钱包解决了这个问题，但工程实践中痛点不少：

1. **托管 vs 非托管的权衡**：完全托管（Magic Link 类型）用户体验好但服务商掌握私钥；MPC 非托管但复杂度高且有延迟。
2. **多链支持的碎片化**：某 WaaS 平台支持以太坊但不支持 Solana，用户 A 用邮箱生成的地址在 Solana 上是另一个地址——身份割裂。
3. **Gas 补贴的可持续性**：免费 Gas 可以靠平台补贴，但 100 万 DAU 的 Gas 成本是天价——智能合约钱包（ERC-4337）的 Paymaster 机制能解耦 Gas 支付。
4. **跨应用钱包互通**：用户在 App A 通过 WaaS 创建的钱包，在 App B 上不可用——各 WaaS 平台的私钥恢复机制不互通。
5. **合规与 KYC**：托管钱包服务商需要 KYC/AML，不同司法管辖区的合规要求不同——全球部署需面对监管碎片化。

## 核心模块（含Demo代码）

### Thirdweb — 嵌入式钱包 + 智能账户

```typescript
// thirdweb-embedded-wallet.ts
import { ThirdwebSDK } from "@thirdweb-dev/sdk";
import { LocalWallet, EmbeddedWallet } from "@thirdweb-dev/wallets";

// 1. 初始化 SDK
const sdk = new ThirdwebSDK("ethereum", {
  clientId: process.env.THIRDWEB_CLIENT_ID,
  secretKey: process.env.THIRDWEB_SECRET_KEY,
});

// 2. 创建嵌入式钱包（用户用邮箱/社交登录）
async function createEmbeddedWallet(email: string): Promise<string> {
  const embeddedWallet = new EmbeddedWallet({
    clientId: process.env.THIRDWEB_CLIENT_ID,
    chain: "ethereum",
  });

  // 发送验证码到邮箱
  await embeddedWallet.sendVerificationEmail({ email });

  // 用户输入验证码
  const verificationCode = "123456"; // 实际来自用户输入

  const wallet = await embeddedWallet.connect({
    strategy: "email_verification",
    email,
    verificationCode,
  });

  const address = await wallet.getAddress();
  console.log(`Wallet created: ${address}`);
  return address;
}

// 3. 升级为智能账户（ERC-4337）
async function upgradeToSmartAccount(
  personalWallet: EmbeddedWallet,
  sponsorGas: boolean = true
) {
  const smartWallet = new SmartWallet({
    chain: "ethereum",
    personalWallet: personalWallet,
    factoryAddress: "0x...",  // AccountFactory
    gasless: sponsorGas,      // Paymaster 代付 Gas
  });

  const smartAccount = await smartWallet.connect({
    personalWallet: personalWallet,
  });

  return smartAccount;
}

// 4. Gasless 交易（Paymaster 代付）
async function gaslessMint(smartAccount: SmartWallet, contract: string) {
  const tx = await smartAccount.execute(
    contract,
    "mint(address,uint256)",
    [smartAccount.address, 1]
  );
  console.log(`Gasless mint tx: ${tx.receipt.transactionHash}`);
}
```

### Privy — 渐进式登录 + 嵌入式钱包

```typescript
// privy-setup.tsx (React/Next.js)
import { PrivyProvider } from '@privy-io/react-auth';
import { base } from 'viem/chains';

export function AppProviders({ children }: { children: React.ReactNode }) {
  return (
    <PrivyProvider
      appId={process.env.NEXT_PUBLIC_PRIVY_APP_ID!}
      config={{
        loginMethods: ['email', 'google', 'twitter', 'discord', 'wallet'],
        // 渐进式身份验证：先社交登录，再升级到链上钱包
        embeddedWallets: {
          createOnLogin: 'users-without-wallets', // 只为无钱包用户创建
          noPromptOnSignature: true,  // 签名时不弹窗
        },
        appearance: {
          theme: 'dark',
          accentColor: '#676FFF',
        },
        supportedChains: [base],
      }}
    >
      {children}
    </PrivyProvider>
  );
}

// 使用 Privy hooks
import { usePrivy, useWallets } from '@privy-io/react-auth';

function WalletButton() {
  const { login, ready, authenticated } = usePrivy();
  const { wallets } = useWallets();

  // 寻找嵌入钱包
  const embeddedWallet = wallets.find(
    wallet => wallet.walletClientType === 'privy'
  );

  if (!authenticated) {
    return <button onClick={login}>Connect</button>;
  }

  return (
    <div>
      <p>Wallet: {embeddedWallet?.address}</p>
      <p>Login method: {embeddedWallet?.linkedAccount?.type}</p>
    </div>
  );
}

// 服务端验证（验证用户身份 + 钱包所有权）
// privy-server.ts (Next.js API Route)
import { PrivyClient } from '@privy-io/server-auth';

const privy = new PrivyClient(
  process.env.PRIVY_APP_ID!,
  process.env.PRIVY_APP_SECRET!
);

export async function verifySession(accessToken: string) {
  try {
    const verifiedClaims = await privy.verifyAuthToken(accessToken);
    const user = await privy.getUser(verifiedClaims.userId);

    return {
      userId: user.id,
      email: user.email?.address,
      wallets: user.linkedAccounts
        .filter(a => a.type === 'wallet')
        .map(a => a.address),
    };
  } catch {
    return null;
  }
}
```

### Magic Link — 密码学密钥管理

```typescript
// magic-link-auth.ts
import { Magic } from 'magic-sdk';
import { ethers } from 'ethers';

const magic = new Magic(process.env.NEXT_PUBLIC_MAGIC_PUBLISHABLE_KEY!, {
  network: {
    rpcUrl: process.env.RPC_URL!,
    chainId: 1,
  },
});

// 1. 邮箱登录（Magic Link 发送到邮箱）
async function loginWithEmail(email: string) {
  await magic.auth.loginWithEmailOTP({ email });
  const provider = new ethers.BrowserProvider(magic.rpcProvider);
  const signer = await provider.getSigner();
  const address = await signer.getAddress();
  console.log(`Logged in as: ${address}`);
  return { signer, address };
}

// 2. 社交登录
async function loginWithGoogle() {
  await magic.oauth.loginWithRedirect({
    provider: 'google',
    redirectURI: `${window.location.origin}/callback`,
  });

  // 在 /callback 页面
  const result = await magic.oauth.getRedirectResult();
  return result.magic.userMetadata;
}

// 3. 获取 DID Token（证明用户身份）
async function getDIDToken(): Promise<string> {
  const didToken = await magic.user.getIdToken();
  return didToken; // JWT，服务端可用 Magic SDK 验证
}

// 4. 服务端验证 DID Token
// server.ts
import { Magic } from '@magic-sdk/admin';

const magicAdmin = new Magic(process.env.MAGIC_SECRET_KEY!);

async function verifyToken(didToken: string) {
  try {
    // 验证 DID Token 并提取用户信息
    magicAdmin.token.validate(didToken);
    const metadata = await magicAdmin.users.getMetadataByToken(didToken);

    return {
      issuer: metadata.issuer,     // 用户 DID: did:ethr:0x...
      publicAddress: metadata.publicAddress,
      email: metadata.email,
    };
  } catch {
    throw new Error('Invalid DID token');
  }
}
```

### 三平台对比

| 维度 | Thirdweb | Privy | Magic Link |
|------|----------|-------|------------|
| 钱包架构 | 嵌入式 + 智能账户（ERC-4337） | 嵌入式 + EOA | 委托密钥管理（HSA 加密） |
| 登录方式 | 邮箱/社交/钱包 | 邮箱/社交/钱包（渐进式） | 邮箱/社交/SMS/WebAuthn |
| Gas 处理 | Paymaster Gasless | 用户支付（或补贴） | 用户支付（可配置） |
| 非托管性 | MPC（可分片恢复） | 嵌入式 EOA（设备本地） | 委托（HSM，中心化风险） |
| 多链支持 | EVM + Solana | EVM | EVM |
| SDK 语言 | TS/React/Unity/Go | TS/React/Native | TS/React/Native/Python |
| 定价模式 | 免费额度 + 按量 | 免费额度 + 按量 | 免费 + 按 MAU |
| 适合场景 | 全栈 Web3 应用 + 智能合约 | 用户增长优先的 dApp | 轻量级 Web3 登录 |

### 安全架构对比

```text
Magic Link (委托式):
  User → Email Auth → Magic HSM → AWS KMS → 私钥签名
  风险：Magic 内部人员可能访问私钥（虽经 HSM 保护）

Privy (嵌入式):
  User → Social Login → Shamir Secret Sharing → 设备 + Privy 各持分片
  风险：Privy 持有恢复分片，理论上可重构私钥

Thirdweb (MPC + 智能账户):
  User → Email/Social → MPC (多方计算) → 智能账户 (ERC-4337)
  优势：智能账户可升级、社交恢复、权限分离
  风险：MPC 节点的串通攻击（需 >2/3 节点）
```

## 核心原理

### MPC 钱包的数学基础：秘密共享与门限签名

MPC (Multi-Party Computation) 钱包的核心思想是：**私钥从不存在于任何单一设备上，而是以分片形式分布在多个节点中**。

**第 1 层：Shamir 秘密共享 (SSS)**

秘密 S 通过 t 次多项式 `f(x) = S + a₁x + a₂x² + ... + aₜxᵗ` 分割为 N 份：

```
分片 1: (1, f(1))
分片 2: (2, f(2))
分片 3: (3, f(3))
...
分片 N: (N, f(N))
```

- **阈值 t**：至少需要 t+1 个分片才能重建秘密
- **少于 t+1 个分片**：信息论上无法得知任何 S 的信息

**第 2 层：门限签名 (TSS) —— 不重建私钥的签名**

与 SSS 不同，TSS 的每个节点用自己的分片**本地计算部分签名**，然后将部分签名聚合为完整签名——**私钥从未重建**：

```
节点1: Sign(分片1, message) → 部分签名1 ─┐
节点2: Sign(分片2, message) → 部分签名2 ──┤
节点3: Sign(分片3, message) → 部分签名3 ──┴→ Combine → 完整签名 (0x...)
```

**第 3 层：WaaS 架构模式**

```mermaid
sequenceDiagram
    participant User as 👤 用户
    participant App as 📱 dApp
    participant WaaS as WaaS 平台
    participant MPC1 as MPC 节点 1
    participant MPC2 as MPC 节点 2
    participant MPC3 as MPC 节点 3
    participant Chain as ⛓️ 区块链

    User->>App: 点击「发送交易」
    App->>WaaS: 请求签名 (tx_data)
    
    WaaS->>WaaS: 验证用户身份 (社交登录/生物识别)
    
    WaaS->>MPC1: 签名请求 + tx_data
    WaaS->>MPC2: 签名请求 + tx_data  
    WaaS->>MPC3: 签名请求 + tx_data
    
    Note over MPC1,MPC3: 各节点用私钥分片<br/>本地计算部分签名
    
    MPC1-->>WaaS: 部分签名 σ₁
    MPC2-->>WaaS: 部分签名 σ₂
    MPC3-->>WaaS: 部分签名 σ₃
    
    WaaS->>WaaS: 聚合 σ = Combine(σ₁, σ₂, σ₃)
    WaaS->>Chain: 广播已签名交易
    Chain-->>WaaS: txHash
    WaaS-->>App: { txHash, status: 'submitted' }
    App-->>User: ✅ 交易已提交
```

> MPC 的安全模型是 **(t, n)-阈值**：t = 故障容忍数，n = 总节点数。典型的 3-of-5 配置意味着攻击者需攻破 3 个独立节点（通常在 3 个不同的云供应商）才能签名。但需注意：运行 MPC 节点的云服务商的串通仍是潜在风险。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| MPC 钱包 vs 托管钱包？ | MPC：私钥分片存储，多方计算签名，单点被攻破不丢币；托管：服务商全权控制私钥，但用户体验最好。选 MPC 用于资产安全要求高的场景 |
| ERC-4337 智能账户的优势？ | 批量交易（一个 tx 做 approve+swap）、Gas 代付（Paymaster）、社交恢复（Guardians）、权限分离（session keys）、可升级（新功能无需迁移资产） |
| WaaS 平台锁定的风险？ | 钱包恢复强依赖于平台——如果平台倒闭/停服，用户可能永远丢失钱包访问权；应选择支持导出私钥或支持跨平台标准（ERC-4337 可迁移） |
| 社交登录 + Web3 钱包的 UX 方案？ | 渐进式：先社交登录（传统 UX）→ 自动创建嵌入式钱包（用户无感）→ 后续引导用户备份/升级到自托管 |
| 如何设计 Gas 补贴方案？ | 智能分层：新手前 10 笔免费 → 活跃用户低费率 → 高频用户自付 Gas；利用 ERC-4337 Paymaster 有条件代付（如仅对白名单合约） |
| WaaS 平台的合规挑战？ | 托管型需 KYC/AML（受 MiCA 等监管）；非托管型（MPC）通常豁免（类似助记词钱包）；推荐非托管 + 可选 KYC（仅认证用户可访问高级功能） |

## 参考资料

- [EIP-4337: Account Abstraction](https://eips.ethereum.org/EIPS/eip-4337) — 智能账户标准，UserOperation 与 Bundler
- [EIP-6900: Modular Smart Contract Accounts](https://eips.ethereum.org/EIPS/eip-6900) — 模块化智能账户接口标准
- [Magic Link 文档](https://magic.link/docs) — 社交登录嵌入式钱包 SDK
- [Privy 文档](https://docs.privy.io/) — 渐进式 Web3 认证与嵌入式钱包
- [Turnkey 文档](https://docs.turnkey.com/) — 企业级 MPC 钱包基础设施
- [ZeroDev 文档](https://docs.zerodev.app/) — ERC-4337 智能账户 SDK
