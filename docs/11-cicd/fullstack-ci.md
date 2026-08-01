# 前端/后端 CI

## 技术背景

Web3 项目的 CI 不只需要跑 Solidity 测试，还需要覆盖前端（React/Next.js）和后端（Node.js/Go/Rust）。这三部分的测试策略、工具链、部署方式各不相同，需要在统一的 CI 流程中协调。

一个典型的 Web3 全栈项目结构：
```
my-dapp/
├── contracts/          # Solidity (Foundry)
├── frontend/           # Next.js + wagmi + viem
├── backend/            # NestJS / Go / Rust
└── shared/             # 共享类型和常量
```

前端 CI 关注组件测试、类型安全、构建产物大小；后端 CI 关注 API 测试、数据库迁移、事件监听器集成。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 三套测试独立运行 | 统一定义 CI pipeline，按变更路径触发 |
| 类型不一致 | shared package + 跨包类型检查 |
| 部署顺序混乱 | CI 定义依赖：contracts → backend → frontend |
| ABIs 版本管理 | CI 自动从 contracts 生成并同步到 frontend |

## 模块与 Demo

### 1. 全栈 CI Pipeline

```yaml
# .github/workflows/fullstack-ci.yml
name: Fullstack CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  # ============ 检测变更 ============
  changes:
    runs-on: ubuntu-latest
    outputs:
      contracts: ${{ steps.filter.outputs.contracts }}
      frontend: ${{ steps.filter.outputs.frontend }}
      backend: ${{ steps.filter.outputs.backend }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            contracts:
              - 'contracts/**'
              - 'lib/**'
            frontend:
              - 'frontend/**'
              - 'shared/**'
            backend:
              - 'backend/**'
              - 'shared/**'

  # ============ 合约 CI ============
  contracts:
    needs: changes
    if: needs.changes.outputs.contracts == 'true'
    uses: ./.github/workflows/contract-ci.yml

  # ============ 前端 CI ============
  frontend:
    needs: changes
    if: needs.changes.outputs.frontend == 'true'
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - run: npm ci

      - name: Type check
        run: npx tsc --noEmit

      - name: ESLint
        run: npx eslint src/ --max-warnings 0

      - name: Unit tests
        run: npx vitest run --coverage

      - name: Build
        run: npm run build

      - name: Lighthouse CI (性能)
        uses: treosh/lighthouse-ci-action@v12
        with:
          urls: |
            http://localhost:3000
            http://localhost:3000/swap
          budgetPath: ./budget.json
          uploadArtifacts: true

  # ============ 后端 CI ============
  backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
          cache-dependency-path: backend/package-lock.json

      - run: npm ci

      - name: Type check
        run: npx tsc --noEmit

      - name: Database migration
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb

      - name: Integration tests
        run: npm run test:e2e
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379
```

### 2. 共享类型同步

```json
// shared/package.json
{
  "name": "@my-dapp/shared",
  "version": "0.1.0",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "scripts": {
    "generate": "tsx scripts/generate-abis.ts"
  }
}
```

```typescript
// shared/scripts/generate-abis.ts
// 从 Foundry 编译产物生成 TypeScript 类型
import { execSync } from 'child_process'
import fs from 'fs'
import path from 'path'

// 运行 forge build
execSync('cd ../contracts && forge build', { stdio: 'inherit' })

// 读取编译产出的 ABI
const outDir = '../contracts/out'
const abiDir = path.join(__dirname, '../src/abis')

fs.mkdirSync(abiDir, { recursive: true })

function generateAbis() {
  const files = fs.readdirSync(outDir, { recursive: true }) as string[]

  for (const file of files) {
    if (file.endsWith('.json') && !file.includes('.t.')) {
      const artifact = JSON.parse(
        fs.readFileSync(path.join(outDir, file), 'utf8')
      )

      if (artifact.abi) {
        const contractName = path.basename(file, '.sol.json')
        // 生成 TypeScript 类型文件
        const ts = `// Auto-generated from contract build
import { Abi } from 'viem'

export const ${contractName}Abi = ${JSON.stringify(artifact.abi, null, 2)} as const

export const ${contractName}Address = {
  mainnet: '0x...' as const,
  sepolia: '0x...' as const,
} as const
`
        fs.writeFileSync(
          path.join(abiDir, `${contractName}.ts`),
          ts
        )
      }
    }
  }

  console.log('ABI types generated!')
}

generateAbis()
```

```yaml
# CI 中自动检查 ABI 是否同步
- name: Check ABI sync
  run: |
    cd shared && npm run generate
    if [ -n "$(git status --porcelain)" ]; then
      echo "ABI types are out of sync! Run 'cd shared && npm run generate'"
      exit 1
    fi
```

### 3. 后端 E2E 测试 (Go)

```go
// backend/internal/handler/handler_test.go
package handler_test

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "github.com/stretchr/testify/assert"
)

func TestGetBalance(t *testing.T) {
    // 使用 httptest 模拟 HTTP 服务器 + mock RPC
    mockRPC := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte(`{"jsonrpc":"2.0","result":"0x1234","id":1}`))
    }))
    defer mockRPC.Close()

    // 测试 handler 是否正确调用 RPC 并解析结果
    handler := NewBalanceHandler(mockRPC.URL)
    req := httptest.NewRequest("GET", "/balance/0x123", nil)
    w := httptest.NewRecorder()

    handler.ServeHTTP(w, req)

    assert.Equal(t, http.StatusOK, w.Code)
    assert.Contains(t, w.Body.String(), "balance")
}
```

```yaml
# Go 后端的 CI
backend-go:
  runs-on: ubuntu-latest
  services:
    postgres:
      image: postgres:16-alpine
      env:
        POSTGRES_DB: testdb
        POSTGRES_USER: test
        POSTGRES_PASSWORD: test
      ports:
        - 5432:5432

  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-go@v5
      with:
        go-version: '1.22'
        cache-dependency-path: backend/go.sum

    - name: Lint
      uses: golangci/golangci-lint-action@v4

    - name: Test
      run: go test ./... -race -coverprofile=coverage.out

    - name: Build
      run: go build -o server ./cmd/server
```

### 4. 数据库迁移测试

```yaml
# 数据库迁移的 CI 检查
db-migration-check:
  runs-on: ubuntu-latest
  services:
    postgres:
      image: postgres:16-alpine
      env:
        POSTGRES_DB: testdb
        POSTGRES_USER: test
        POSTGRES_PASSWORD: test
      ports:
        - 5432:5432

  steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-node@v4
      with:
        node-version: 20

    # 测试向上迁移
    - run: npx prisma migrate deploy
      env:
        DATABASE_URL: postgresql://test:test@localhost:5432/testdb

    # 测试向下迁移（回滚）
    - run: npx prisma migrate reset --force
      env:
        DATABASE_URL: postgresql://test:test@localhost:5432/testdb

    # 检查迁移文件没有漂移（drift）
    - run: npx prisma migrate diff \
        --from-migrations ./prisma/migrations \
        --to-schema-datamodel ./prisma/schema.prisma \
        --shadow-database-url postgresql://test:test@localhost:5432/shadowdb
```

## 核心原理

### Fullstack CI 的依赖拓扑

Monorepo 中的全栈 CI 核心问题是**变更影响分析**——一次 PR 只改了合约，为什么要重跑前端测试？

**Turborepo/Nx 的依赖图机制**：

```mermaid
graph TD
    ROOT["Monorepo Root"]
    SHARED["packages/shared<br/>(ABI, types, constants)"]
    CONTRACTS["packages/contracts<br/>(Solidity)"]
    FRONTEND["apps/web<br/>(Next.js)"]
    INDEXER["apps/indexer<br/>(Node.js)"]

    CONTRACTS -->|"forge build → exports ABI"| SHARED
    SHARED -->|"import ABI + types"| FRONTEND
    SHARED -->|"import ABI + types"| INDEXER
    FRONTEND -->|"depends on"| ROOT
    INDEXER -->|"depends on"| ROOT
    CONTRACTS -->|"depends on"| ROOT

    style SHARED fill:#fbbf24,color:#000
    style CONTRACTS fill:#f87171,color:#000
    style FRONTEND fill:#60a5fa,color:#000
```

**变更传播规则**：
- 修改 `contracts/` → 触发 `shared` 重建（ABI 可能变了）→ 触发 `web` 和 `indexer` 的测试
- 修改 `apps/web/` → 只触发 `web` 测试
- Turborepo 通过 `turbo.json` 中的 `dependsOn` 声明传递闭包

### ABI 同步的原子性保证

合约 ABI 变更后，前后端不一致会导致灾难（前端调用 revert、索引器解析失败）。CI 通过以下机制保证：
1. **`shared` package 作为唯一真相源**：ABI 从合约编译产物自动生成，禁止手动编辑
2. **CI 检查 ABI 是否已更新**：`forge build` 后 `git diff` 检查 ABI 文件是否有变更
3. **类型安全**：TypeScript 从 ABI 生成严格类型，编译时而非运行时发现不匹配

## 面试核心

### Q1: 前后端 CI 如何管理合约 ABI 的同步？
1. **构建时生成**：`forge build` 后在 `shared` package 中自动生成 TypeScript ABI 文件
2. **CI 检查**：验证 ABI 文件是否与合约一致，不一致则 CI 失败
3. **Monorepo 策略**：`frontend` 和 `backend` 都依赖 `shared` package 的类型
4. **版本化**：合约升级后更新 shared package 的版本，各端独立升级

### Q2: 全栈 CI 中如何处理「合约地址变更」？
1. **合约部署 → 生成地址文件 → commit → CI 重新触发**
2. 每个环境的地址管理：
   ```
   shared/src/addresses/
   ├── sepolia.ts
   ├── mainnet.ts
   └── localhost.ts
   ```
3. CI 环境中通过 `DEPLOY_ENV` 变量选择对应地址
4. 主网地址变更应触发额外的安全审查步骤

### Q3: 后端 CI 如何处理区块链交互测试？
1. **Mock RPC**：用 `nock`/`httptest` Mock JSON-RPC 响应
2. **Anvil 服务**：CI 中运行 Anvil 作为 service container
3. **快照数据**：预先部署测试合约，snapshot anvil 状态

```yaml
services:
  anvil:
    image: ghcr.io/foundry-rs/foundry:latest
    options: anvil --load-state ./ci/anvil-state.json
    ports:
      - 8545:8545
```

### Q4: 如何确保 CI 中的数据库迁移安全？
- **`prisma migrate deploy`** 而非 `prisma migrate dev`（dev 可能生成新迁移文件）
- **Shadow Database**：`prisma migrate diff` 检查迁移和 schema 是否一致
- **向下迁移测试**：验证 rollback 脚本可用
- **生产数据库**：永远不直接在 CI 中操作生产数据库

## 参考资料

- [Vercel CI/CD 文档](https://vercel.com/docs/deployments/overview) — Vercel 部署和持续集成
- [Netlify Continuous Deployment](https://docs.netlify.com/site-deploys/overview/) — Netlify 自动化部署指南
- [GitHub Actions for Full-Stack](https://docs.github.com/en/actions/deployment/about-deployments) — GitHub Actions 全栈部署方案
- [Docker Compose CI](https://docs.docker.com/compose/) — Docker Compose 在 CI 环境中的应用
- [TurboRepo CI 最佳实践](https://turbo.build/repo/docs/ci) — Turborepo 单仓 CI 优化指南
- [PlanetScale CI 集成](https://planetscale.com/docs/concepts/branching) — 数据库分支化 CI 工作流
