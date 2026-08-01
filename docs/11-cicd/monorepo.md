# Monorepo 管理 (Turborepo/Nx)

## 技术背景

Web3 全栈项目天然是多包结构：`contracts/`（Solidity）、`frontend/`（React）、`backend/`（NestJS/Go）、`shared/`（类型和常量）、`indexer/`（链上索引器）。将它们放在同一个仓库就是 **Monorepo**（单一仓库）。

但 Monorepo 带来新问题：安装依赖慢、构建慢、测试互相干扰、发布协调复杂。**Turborepo**（Vercel）和 **Nx**（Nrwl）是解决这些问题的工具。Turborepo 主打极致的缓存和并行构建，Nx 提供更强大的代码生成和依赖图可视化。

Web3 项目特别适合 Monorepo：合约变更需要前端更新 ABI，后端需要更新事件监听，共享类型需要同步——Monorepo 让这些变更「原子化」。

## 解决的痛点

| 痛点 | Polyrepo（多仓库） | Monorepo |
|------|-------------------|----------|
| 合约 ABI 更新 | 手动复制到前端仓库 | 自动类型共享 |
| 跨包重构 | 多个 PR，容易遗漏 | 一次 PR 改全部 |
| 版本管理 | 各仓库独立版本，难追踪 | 统一版本/独立发布 |
| CI 配置 | 每个仓库一套 CI | 统一 CI 配置 |
| 新人上手 | clone N 个仓库 | clone 1 个仓库 |

## 模块与 Demo

### 1. Turborepo 初始化

```bash
# 创建 Turborepo 项目
npx create-turbo@latest my-web3-dapp

# 目录结构
my-web3-dapp/
├── apps/
│   ├── frontend/          # Next.js dApp
│   └── backend/           # NestJS API
├── packages/
│   ├── shared/            # 共享类型/常量
│   ├── contracts/         # Solidity (Foundry)
│   ├── ui/                # 共享 UI 组件库
│   └── eslint-config/     # 共享 ESLint 配置
├── turbo.json             # Turborepo 配置
└── package.json           # Root workspace
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "out/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["src/**/*.tsx", "src/**/*.ts", "test/**/*.ts"]
    },
    "lint": {},
    "dev": {
      "cache": false,
      "persistent": true
    },
    "typecheck": {
      "dependsOn": ["^build"]
    },
    "codegen": {
      "dependsOn": ["contracts#build"],
      "outputs": ["packages/shared/src/abis/**"]
    }
  }
}
```

```json
// package.json (root)
{
  "name": "my-web3-dapp",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "turbo lint",
    "typecheck": "turbo typecheck",
    "codegen": "turbo codegen",
    "clean": "turbo clean && rm -rf node_modules"
  },
  "devDependencies": {
    "turbo": "^2.0.0"
  }
}
```

### 2. 合约 + 前端联动

```json
// packages/contracts/package.json
{
  "name": "@my-dapp/contracts",
  "scripts": {
    "build": "forge build",
    "test": "forge test",
    "codegen": "tsx scripts/generate-abis.ts",
    "deploy:sepolia": "forge script script/Deploy.s.sol --rpc-url $SEPOLIA_RPC_URL --broadcast"
  }
}
```

```json
// packages/shared/package.json
{
  "name": "@my-dapp/shared",
  "main": "./src/index.ts",
  "scripts": {
    "build": "tsc",
    "codegen": "tsx scripts/generate-abis.ts"
  }
}
```

```typescript
// packages/shared/src/index.ts — 统一导出
export * from './abis'
export * from './types'
export * from './constants'
export * from './utils'

// 版本化合约地址
export const CONTRACTS = {
  Vault: {
    mainnet: '0x...' as const,
    sepolia: '0x...' as const,
    localhost: '0x...' as const,
  },
} as const

// 从环境变量或链 ID 获取地址
export function getContractAddress(
  name: keyof typeof CONTRACTS,
  chainId: number
): `0x${string}` {
  const addresses = CONTRACTS[name]
  // 查找对应环境的地址
  // ...
}
```

```json
// apps/frontend/package.json
{
  "name": "@my-dapp/frontend",
  "dependencies": {
    "@my-dapp/shared": "*",
    "@my-dapp/ui": "*",
    "wagmi": "^2.0.0",
    "viem": "^2.0.0",
    "next": "^14.0.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "test": "vitest run"
  }
}
```

```tsx
// apps/frontend/src/app/swap/page.tsx
// 前端直接使用共享的 ABI 和地址类型
import { VaultAbi, getContractAddress } from '@my-dapp/shared'
import { useReadContract } from 'wagmi'
import { useChainId } from 'wagmi'

function SwapPage() {
  const chainId = useChainId()
  const vaultAddress = getContractAddress('Vault', chainId)

  const { data: balance } = useReadContract({
    address: vaultAddress,
    abi: VaultAbi, // 类型安全的 ABI
    functionName: 'getBalance',
  })

  return (
    <div>
      <p>Vault: {vaultAddress}</p>
      <p>Balance: {balance?.toString()}</p>
    </div>
  )
}
```

### 3. 缓存策略

```json
// turbo.json — 精细控制缓存
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"],
      "env": ["NEXT_PUBLIC_*"]  // 环境变量影响缓存键
    },
    "contracts#build": {
      "cache": true,
      "outputs": ["out/**", "cache/**"],
      "inputs": [
        "src/**/*.sol",
        "lib/**",
        "foundry.toml",
        "remappings.txt"
      ]
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": [
        "src/**",
        "test/**",
        "vitest.config.ts",
        "foundry.toml"  // 合约测试依赖此文件
      ]
    }
  }
}
```

### 4. Nx 替代方案

```bash
# Nx 初始化
npx create-nx-workspace@latest my-web3-dapp --preset=ts

# 添加包
nx g @nx/js:lib shared --directory=packages/shared
nx g @nx/next:app frontend --directory=apps/frontend
```

```json
// nx.json
{
  "tasksRunnerOptions": {
    "default": {
      "runner": "nx/tasks-runners/default",
      "options": {
        "cacheableOperations": ["build", "test", "lint", "typecheck"]
      }
    }
  },
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"]
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["default", "^production"]
    }
  }
}
```

```typescript
// 项目依赖图
// Nx 自动分析项目间的 import 关系
// 查看依赖图：
// npx nx graph
//
// 只构建受影响的包：
// npx nx affected:build --base=main
// npx nx affected:test --base=main
```

### 5. 发布管理

```json
// 使用 Changesets 管理版本
// .changeset/config.json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": "@changesets/cli/changelog",
  "commit": false,
  "fixed": [["@my-dapp/shared", "@my-dapp/ui"]],
  "linked": [],
  "access": "restricted",
  "baseBranch": "main",
  "updateInternalDependencies": "patch"
}
```

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci

      - name: Create Release PR or Publish
        uses: changesets/action@v1
        with:
          publish: npm run release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

## 核心原理

### Monorepo 的依赖拓扑与缓存

Monorepo 工具（Turborepo、Nx）的核心能力是**基于依赖图的增量构建**：

**Turborepo 的缓存策略**：
1. **哈希输入**：对每个 task 计算输入哈希（源文件 + 依赖 + 环境变量）
2. **远程缓存**：哈希命中时从远程缓存（Vercel / 自建 S3）直接恢复构建产物，跳过执行
3. **拓扑排序**：根据 `turbo.json` 中的 `dependsOn` 自动确定 task 的执行顺序

```mermaid
graph TD
    subgraph "Turborepo Pipeline"
        A["🔧 @repo/shared#build"] 
        B["📦 @repo/contracts#build"] 
        C["🌐 @repo/web#build"]
        D["📊 @repo/indexer#build"]
    end

    B -->|"dependsOn: ['^build']"| A
    C -->|"dependsOn: ['^build']"| A
    C -->|"dependsOn: ['^build']"| B
    D -->|"dependsOn: ['^build']"| A

    subgraph "缓存判定"
        HASH["计算输入哈希"] --> CHECK{"缓存命中?"}
        CHECK -->|"✅ 命中"| RESTORE["从远程缓存恢复<br/>⏱️ ~2s"]
        CHECK -->|"❌ 未命中"| EXEC["执行构建<br/>⏱️ ~30s"]
    end

    style A fill:#60a5fa,color:#000
    style B fill:#f87171,color:#000
    style C fill:#4ade80,color:#000
    style D fill:#fbbf24,color:#000
```

### `^build` 语义

`^` 前缀表示"上游依赖"：
- `@repo/web#build` 声明 `dependsOn: ['^build']`
- 意味着：先构建 `@repo/web` 的所有直接依赖（`shared` + `contracts`），再构建 `@repo/web` 自身
- 没有 `^` 表示同包内的前置任务（如 `dependsOn: ['^build', 'generate']`）

## 面试核心

### Q1: Turborepo 的 `^build` 是什么意思？
`dependsOn: ["^build"]` 表示：先构建所有**被依赖的包**（upstream dependencies），再构建当前包。`^` 是拓扑依赖的语法。

例如 `frontend` 依赖 `shared` 和 `ui`，运行 `turbo build` 时：
1. shared build
2. ui build（parallel with shared）
3. frontend build（等待 1 和 2 完成）

### Q2: Monorepo 如何处理 Foundry（非 npm）项目？
Foundry 不在 npm workspaces 中，但 Turborepo 可以管理它：
1. `packages/contracts/package.json` 中定义 npm scripts 桥接 forge 命令
2. `turbo.json` 中定义 `contracts#build` 的 inputs/outputs
3. 缓存基于 `src/**/*.sol` + `foundry.toml` 的哈希

### Q3: `turbo prune` 的作用？
`turbo prune --scope=frontend` 会创建一个**仅包含 frontend 及其依赖**的最小工作区副本。用于 Docker 构建时减少 context 大小：

```docker
# Dockerfile
FROM node:20 AS builder
RUN npm i -g turbo
COPY . .
RUN turbo prune --scope=@my-dapp/frontend --docker

FROM node:20 AS installer
COPY --from=builder /app/out/json/ .
COPY --from=builder /app/out/full/ .
RUN npm ci && turbo build --filter=@my-dapp/frontend
```

### Q4: Monorepo 的常见问题？
1. **Git 仓库过大**：用 `git-lfs` 管理大文件，浅克隆
2. **安装慢**：用 `npm ci` 而非 `npm install`，pnpm 工作区
3. **CI 运行过慢**：用 `turbo` 缓存，`nx affected` 只跑变更的部分
4. **团队权限**：用 CODEOWNERS 文件分配各包的所有者

## 参考资料

- [Turborepo 官方文档](https://turbo.build/repo/docs) — 高性能 Monorepo 构建系统
- [Nx: 智能 Monorepo 工具](https://nx.dev/docs) — Nx 构建系统和 Monorepo 管理
- [pnpm Workspaces](https://pnpm.io/workspaces) — pnpm 工作空间管理
- [Yarn Workspaces](https://yarnpkg.com/features/workspaces) — Yarn 的工作空间功能
- [Changesets: 版本管理](https://github.com/changesets/changesets) — Monorepo 版本发布和 Changelog 管理
- [Lerna 官方文档](https://lerna.js.org/docs) — JavaScript Monorepo 管理工具
