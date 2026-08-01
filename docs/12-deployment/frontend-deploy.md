# 前端部署方案

## 技术背景

传统 Web2 应用部署到 Vercel/Netlify 只需 `git push`。但 Web3 dApp 前端有额外需求：
- **抗审查**：中心化平台可以下架你的 dApp（Tornado Cash 被 GitHub/Vercel/Infura 多平台封禁）
- **去中心化**：前端也应去中心化（IPFS + ENS）
- **链上验证**：用户如何确认前端的合约地址没有被篡改？
- **多环境**：本地 / 测试网 / 主网需要不同的合约地址和 RPC URL

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 平台可下架 dApp | IPFS/Arweave + ENS 去中心化部署 |
| 前端被篡改 | IPFS 内容寻址 + DNSLink |
| 合约地址不一致 | 构建时注入验证过的地址 |
| 多环境管理 | 独立 domain + 环境变量 |
| CDN 不可用 | 多 IPFS Gateway + 本地备份 |

## 模块与 Demo

### 1. Vercel 部署（中心化方案）

```yaml
# .github/workflows/deploy-frontend.yml
name: Deploy Frontend

on:
  push:
    branches: [main]
    paths:
      - 'apps/frontend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
        env:
          NEXT_PUBLIC_ALCHEMY_KEY: ${{ secrets.ALCHEMY_KEY }}
          NEXT_PUBLIC_WALLETCONNECT_ID: ${{ secrets.WALLETCONNECT_ID }}

      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

```typescript
// next.config.js — dApp 安全头配置
/** @type {import('next').NextConfig} */
const nextConfig = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          // CSP: 限制可以加载的资源来源
          {
            key: 'Content-Security-Policy',
            value: [
              "default-src 'self'",
              "connect-src 'self' https://*.alchemy.com https://*.infura.io wss://*.walletconnect.com",
              "script-src 'self' 'unsafe-inline'",  // wagmi 需要 inline
              "img-src 'self' data: https://*.arweave.net https://*.ipfs.io",
              "style-src 'self' 'unsafe-inline'",
            ].join('; '),
          },
          // HSTS: 强制 HTTPS
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload',
          },
          // 防止点击劫持
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
        ],
      },
    ]
  },
}

module.exports = nextConfig
```

### 2. IPFS + Fleek 部署（去中心化）

```bash
# 使用 Fleek CLI 部署到 IPFS
npm install -g @fleek-platform/cli

# 构建项目
npm run build

# 部署到 IPFS（自动 pin + IPNS 更新）
fleek sites deploy

# 首次需要配置：
fleek sites init
# → 选择框架: Next.js
# → 构建命令: npm run build
# → 输出目录: out
# → 域名: mydapp.on-fleek.app
```

```yaml
# 或通过 GitHub Actions 自动部署到 IPFS
name: Deploy to IPFS

on:
  push:
    branches: [main]

jobs:
  deploy-ipfs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - run: npm ci
      - run: npm run build

      # 上传到 IPFS via Pinata
      - name: Upload to IPFS
        uses: anantaramdas/ipfs-pinata-deploy-action@v2
        with:
          pin-name: 'My dApp'
          path: './out'
          pinata-api-key: ${{ secrets.PINATA_API_KEY }}
          pinata-secret-api-key: ${{ secrets.PINATA_SECRET_KEY }}

      # 更新 IPNS
      - name: Update IPNS
        run: |
          CID=$(cat ipfs-cid.txt)
          # 更新 IPNS 指向新 CID
          curl -X POST "https://api.pinata.cloud/pinning/pinByHash" \
            -H "pinata_api_key: $PINATA_API_KEY" \
            -H "pinata_secret_api_key: $PINATA_SECRET_KEY" \
            -d "{\"hashToPin\":\"$CID\"}"
```

### 3. ENS + IPFS（完全去中心化）

```typescript
// scripts/update-ens.ts
// 将 ENS 域名指向 IPFS 部署
import { createWalletClient, http, createPublicClient } from 'viem'
import { mainnet } from 'viem/chains'
import { normalize } from 'viem/ens'

const publicClient = createPublicClient({
  chain: mainnet,
  transport: http(process.env.MAINNET_RPC_URL),
})

async function updateENSContent(domain: string, ipfsCid: string) {
  const walletClient = createWalletClient({
    chain: mainnet,
    transport: http(process.env.MAINNET_RPC_URL),
  })

  // 设置 ENS 的 contenthash
  // contenthash 格式: ipfs://<CID>
  const contentHash = `0xe3010170${ipfsCid}` // ipfs-ns + dag-pb + CID

  const resolverAbi = ['function setContenthash(bytes32 node, bytes calldata hash)']
  const resolverAddress = await publicClient.getEnsResolver({
    name: normalize(domain),
  })

  const namehash = await publicClient.getEnsNamehash({
    name: normalize(domain),
  })

  const { request } = await publicClient.simulateContract({
    address: resolverAddress!,
    abi: resolverAbi,
    functionName: 'setContenthash',
    args: [namehash!, contentHash as `0x${string}`],
    account: walletClient.account,
  })

  const hash = await walletClient.writeContract(request)
  console.log(`ENS updated. TX: ${hash}`)
  console.log(`Now ${domain} points to ipfs://${ipfsCid}`)
}

// 部署后调用
// updateENSContent('mydapp.eth', 'bafybei...')
```

### 4. 多 Gateway 容错

```typescript
// 前端配置多 IPFS Gateway
const IPFS_GATEWAYS = [
  'https://ipfs.io/ipfs/',
  'https://gateway.pinata.cloud/ipfs/',
  'https://cloudflare-ipfs.com/ipfs/',
  'https://dweb.link/ipfs/',
]

export async function fetchFromIPFS(cid: string): Promise<Response> {
  for (const gateway of IPFS_GATEWAYS) {
    try {
      const response = await fetch(`${gateway}${cid}`, {
        signal: AbortSignal.timeout(5000), // 5s 超时
      })
      if (response.ok) return response
    } catch {
      continue // 尝试下一个 gateway
    }
  }
  throw new Error(`Failed to fetch ${cid} from all gateways`)
}

// 使用
const metadata = await fetchFromIPFS('bafybeig...').then(r => r.json())
```

### 5. 环境配置管理

```typescript
// src/config/chains.ts
import { sepolia, mainnet, polygon, arbitrum } from 'viem/chains'

// 多环境、多链配置
export const APP_CONFIG = {
  // 根据环境变量选择配置
  env: (process.env.NEXT_PUBLIC_APP_ENV || 'development') as
    'development' | 'staging' | 'production',

  chains: {
    supported: [mainnet, polygon, arbitrum],
    default: mainnet,
  },

  contracts: {
    vault: {
      mainnet: '0xMAINNET_VAULT' as const,
      sepolia: '0xSEPOLIA_VAULT' as const,
    },
    token: {
      mainnet: '0xMAINNET_TOKEN' as const,
      sepolia: '0xSEPOLIA_TOKEN' as const,
    },
  },

  rpc: {
    mainnet: process.env.NEXT_PUBLIC_MAINNET_RPC!,
    polygon: process.env.NEXT_PUBLIC_POLYGON_RPC!,
    arbitrum: process.env.NEXT_PUBLIC_ARBITRUM_RPC!,
  },

  features: {
    swaps: process.env.NEXT_PUBLIC_FEATURE_SWAPS !== 'false',
    staking: process.env.NEXT_PUBLIC_FEATURE_STAKING === 'true',
  },
} as const
```

## 核心原理

### 前端部署的不可篡改性

Web3 前端和传统前端的部署哲学截然相反：

| 维度 | Web2 | Web3 (dApp) |
|------|------|-------------|
| 信任模型 | 信任服务器运营商 | 不信任任何人 |
| 可篡改性 | 运维可随时修改 | 内容寻址，不可篡改 |
| 可用性 | 依赖单一服务器 | P2P 网络（IPFS/Arweave） |
| 域名解析 | DNS（中心化） | ENS（去中心化）+ DNSLink |

**IPFS 的内容寻址原理**：

```mermaid
graph TD
    BUILD["npm run build<br/>生成静态文件"] --> CID["计算 CID<br/>(Merkle-DAG 根哈希)"]
    CID --> PUB["ipfs add -r out/<br/>上传到 IPFS 网络"]
    PUB --> PIN["ipfs pin add <CID><br/>确保不被 GC 回收"]
    PIN --> ENS["更新 ENS contenthash<br/>指向新 CID"]
    ENS --> DNSLINK["DNSLink: _dnslink.domain<br/>TXT 记录 = dnslink=/ipfs/<CID>"]

    style CID fill:#fbbf24,color:#000
    style PIN fill:#60a5fa,color:#000
    style ENS fill:#4ade80,color:#000
```

### 为什么 dApp 需要 IPFS？

关键不是性能，而是**抗审查 + 可验证**：
- 用户可以通过 CID 验证部署内容没有被篡改
- 即使原始服务器消失，只要有人 pin 了 CID，内容就永远可访问
- 结合 ENS，用户访问 `mydapp.eth`，解析到 IPFS 哈希，实现完全去中心化的前端

## 面试核心

### Q1: 为什么 dApp 前端也需要 IPFS 部署？
**抗审查**是核心原因：
- Vercel/Netlify/Cloudflare 可能因为法律原因下架你的 dApp
- IPFS 部署的内容是内容寻址的，**无法被删除**（只要有人 pin）
- ENS 域名指向 IPFS 哈希，完全去中心化
- 结合 DNSLink，用户用传统域名也能访问 IPFS 内容

### Q2: IPFS 部署的缺点和应对方案？
| 缺点 | 应对 |
|------|------|
| 静态内容，无 SSR | Next.js static export (`output: 'export'`) |
| 无法 API Routes | 分离 API 到独立后端 |
| 更新慢（IPNS propagation） | DNSLink 更快；或接受 1-5 分钟延迟 |
| Gateway 可能慢 | 本地 IPFS 节点 + 多 Gateway 容错 |
| 合约地址更新 | ENS 文本记录 + 前端动态加载 |

### Q3: CSP 对 dApp 的必要性？
CSP（Content Security Policy）限制页面可加载资源来源，防御 XSS 和供应链攻击：
- `connect-src`: 限制 RPC/API 调用（只允许 Alchemy/Infura/自建节点）
- `script-src`: wagmi/viem 需要 `unsafe-inline`（已知限制）
- `img-src`: 限制图片来源（避免恶意 NFT 图片钓鱼）

### Q4: 前端如何确保合约地址未被篡改？
1. **硬编码 + 构建时断言**：合约地址在代码中，CI 自动验证
2. **ENS 文本记录**：前端从 `contract.mydapp.eth` 的 ENS 文本记录读取地址
3. **构建时自动同步**：`shared` package 自动从合约编译产物生成地址文件
4. **多重验证**：前端可以从多个来源（本地代码、ENS、Etherscan）交叉验证

## 参考资料

- [Vercel 部署文档](https://vercel.com/docs) — Vercel 全栈部署平台
- [Netlify 文档](https://docs.netlify.com/) — Netlify 前端部署和边缘计算
- [IPFS 部署指南](https://docs.ipfs.tech/how-to/websites-on-ipfs/) — IPFS 去中心化网站部署
- [Fleek: Web3 部署平台](https://docs.fleek.xyz/) — IPFS/Filecoin 上的去中心化部署
- [Cloudflare Pages](https://developers.cloudflare.com/pages/) — Cloudflare 边缘部署
- [Arweave Permaweb](https://docs.arweave.org/) — 永久存储和去中心化部署
