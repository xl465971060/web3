# GitHub Actions

## 技术背景

在 Web3 开发中，CI/CD 不仅关乎代码质量，还直接关系到**资产安全**。一个未经测试的合约部署上主网 = 真金白银在赌你的代码没 bug。

GitHub Actions 是 GitHub 内置的 CI/CD 平台，免费额度充足（公共仓库无限，私人仓库 2000 分钟/月），与仓库深度集成。Web3 项目的 CI 比传统项目有额外的需求：编译 Solidity、运行 forge 测试、Gas 差异报告、安全扫描、部署脚本验证。

## 解决的痛点

| 痛点 | GitHub Actions 方案 |
|------|-------------------|
| 合并前不知代码好不好 | PR 触发自动测试 |
| 手动测试耗时 | 每次 push 自动跑全量测试 |
| 部署流程不标准 | 工作流（Workflow）标准化 |
| 团队审查难 | PR 页面直接看测试结果 |
| 安全问题遗漏 | 集成 Slither/Aderyn 扫描 |

## 模块与 Demo

### 1. 基础 Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

# 取消同时运行的旧 workflow
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ============ Solidity 测试 ============
  foundry-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Install Foundry
        uses: foundry-rs/foundry-toolchain@v1
        with:
          version: nightly

      - name: Install dependencies
        run: forge install

      - name: Run tests
        run: forge test -vvv --gas-report > gas-report.txt

      - name: Upload gas report
        uses: actions/upload-artifact@v4
        with:
          name: gas-report
          path: gas-report.txt

  # ============ Solidity Lint ============
  solidity-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci
      - run: npx solhint 'contracts/**/*.sol'

  # ============ JS/TS 测试 ============
  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci
      - run: npm run lint
      - run: npm run test -- --coverage

      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/
```

### 2. 合约 CI（Foundry 专项）

```yaml
# .github/workflows/contract-ci.yml
name: Contract CI

on:
  pull_request:
    paths:
      - 'contracts/**'
      - 'test/**'
      - 'script/**'
      - 'lib/**'

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        profile: [default, deep]  # 分档运行测试

    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - uses: foundry-rs/foundry-toolchain@v1

      - run: forge install

      - name: Run tests (${{ matrix.profile }})
        run: |
          if [ "${{ matrix.profile }}" = "deep" ]; then
            forge test -vvv --fuzz-runs 5000 --invariant-depth 20
          else
            forge test -vvv
          fi

  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - uses: foundry-rs/foundry-toolchain@v1

      - run: forge install
      - run: forge coverage --report lcov

      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: lcov-coverage
          path: lcov.info

  gas-snapshot:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - uses: foundry-rs/foundry-toolchain@v1

      - run: forge install

      # 生成当前分支的 gas snapshot
      - run: forge snapshot --match-contract ".*" > gas-current.txt

      # 切到 main 分支再生成一份
      - run: git fetch origin main
      - run: git checkout origin/main
      - run: forge snapshot --match-contract ".*" > gas-main.txt 2>/dev/null || true

      # 对比 diff
      - name: Gas diff
        run: diff gas-main.txt gas-current.txt || true
```

### 3. 前端 CI

```yaml
# .github/workflows/frontend-ci.yml
name: Frontend CI

on:
  pull_request:
    paths:
      - 'src/**'
      - 'package.json'
      - 'tsconfig.json'

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci

      - name: Type check
        run: npx tsc --noEmit

      - name: Lint
        run: npm run lint

      - name: Unit tests
        run: npm run test

      - name: Build
        run: npm run build

      - name: Bundle size check
        uses: preactjs/compressed-size-action@v2
        with:
          pattern: 'dist/**/*.{js,css,html}'
```

### 4. 环境变量管理

```yaml
# 使用 GitHub Environments 和 Secrets
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploying to staging..."
        env:
          RPC_URL: ${{ secrets.STAGING_RPC_URL }}
          DEPLOYER_KEY: ${{ secrets.STAGING_DEPLOYER_KEY }}

  deploy-production:
    runs-on: ubuntu-latest
    environment: production  # 需要审批
    needs: deploy-staging
    steps:
      - run: echo "Deploying to production..."
        env:
          RPC_URL: ${{ secrets.PROD_RPC_URL }}
          DEPLOYER_KEY: ${{ secrets.PROD_DEPLOYER_KEY }}
```

### 5. 复合 Action（可复用）

```yaml
# .github/actions/setup-foundry/action.yml
name: 'Setup Foundry Environment'
description: 'Install Foundry and dependencies'

inputs:
  foundry-version:
    description: 'Foundry version'
    default: 'nightly'

runs:
  using: 'composite'
  steps:
    - name: Install Foundry
      uses: foundry-rs/foundry-toolchain@v1
      with:
        version: ${{ inputs.foundry-version }}

    - name: Install dependencies
      shell: bash
      run: |
        forge install
        npm ci

    - name: Cache RPC responses
      uses: actions/cache@v3
      with:
        path: ~/.foundry/cache
        key: foundry-rpc-cache-${{ runner.os }}-${{ hashFiles('foundry.toml') }}
```

```yaml
# 在 workflow 中使用复合 action
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/setup-foundry
        with:
          foundry-version: 'nightly'
      - run: forge test -vvv
```

## 核心原理

### GitHub Actions 的执行模型

GitHub Actions 的底层是一个**事件驱动的有向无环图（DAG）执行引擎**：

1. **Event → Workflow → Job → Step**：外部事件（push/PR/schedule）触发 workflow，workflow 包含多个可并行的 job，每个 job 在一台独立 runner（VM）中按顺序执行 steps。

2. **Runner 隔离**：每个 job 获得全新的 VM 实例（ubuntu-latest = Azure VM），状态不共享。跨 job 通信必须通过 `artifacts` 或 `cache`。

3. **`concurrency` 的实现**：GitHub 后端维护一个全局锁表——当新的 workflow run 与已有 run 属于同一个 concurrency group 时，旧 run 被取消（`cancel-in-progress`）。

```mermaid
graph TD
    EVT[事件: push / PR / schedule] --> WF[Workflow 触发]
    WF --> J1[Job 1: Lint]
    WF --> J2[Job 2: Test]
    WF --> J3[Job 3: Build]
    
    J1 --> J4[Job 4: Deploy]
    J2 --> J4
    J3 --> J4
    
    subgraph "Job: Test (ubuntu-latest)"
        S1[Step: checkout] --> S2[Step: setup-node]
        S2 --> S3[Step: npm ci]
        S3 --> S4[Step: npm test]
    end

    style EVT fill:#60a5fa,color:#000
    style WF fill:#fbbf24,color:#000
    style J4 fill:#4ade80,color:#000
```

### 缓存策略的数学

GitHub Actions 缓存的核心取舍：
- `actions/cache@v4` 基于 key 的哈希匹配，命中时直接恢复（~2s），未命中时重新构建
- Foundry 的 `~/.foundry/cache` 存储 RPC fork 数据，缓存后 CI 测试速度提升 10-100x
- `turbo` 的远程缓存通过 HTTP API 共享构建产物，避免重复编译

## 面试核心

### Q1: GitHub Actions 的 `concurrency` 有什么用？
防止同一分支/PR 同时运行多个 workflow。当开发者连续 push 时，只有最新的 workflow 运行，旧的被自动取消。这节省了 Action 运行时间和资源。

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### Q2: 如何在 CI 中管理敏感信息（私钥、RPC URL）？
1. **GitHub Secrets**：在仓库 Settings → Secrets and variables → Actions 中配置
2. **GitHub Environments**：按环境（staging/production）分组管理 secrets
3. **OIDC**：不存储长期凭据，通过 OIDC 临时获取云服务权限
4. **加密的 .env**：用 `gpg` 加密 `.env.ci.gpg`，CI 中解密（不推荐，key 也是个 secret）

### Q3: Matrix Strategy 在合约 CI 中的应用？
```yaml
strategy:
  matrix:
    solidity-version: ['0.8.19', '0.8.20', '0.8.24']
    network: [mainnet, polygon, arbitrum]
```
确保代码在所有 Solidity 版本和部署网络上通过编译。适用于多链 dApp 或 Library 维护者。

### Q4: 如何加速 Web3 项目的 CI？
1. **缓存 Foundry**：`~/.foundry/cache`（RPC 分叉缓存）
2. **缓存 node_modules**：`actions/cache` 加速 `npm ci`
3. **按路径过滤**：`paths: ['contracts/**']` 避免前端 PR 跑合约测试
4. **分层测试**：快速测试（5min）+ 深度测试（20min），分不同 workflow
5. **自托管 Runner**：大项目用 AWS EC2 自托管 runner

## 参考资料

- [GitHub Actions 官方文档](https://docs.github.com/en/actions) — GitHub Actions 完整使用指南
- [Foundry CI with GitHub Actions](https://book.getfoundry.sh/tutorials/foundry-with-github-actions) — Foundry 项目的 CI 配置指南
- [Hardhat CI Guide](https://hardhat.org/hardhat-runner/docs/guides/ci) — Hardhat 持续集成最佳实践
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions) — Actions 社区生态和工作流模板
- [Slither Action](https://github.com/marketplace/actions/slither-action) — Slither 静态分析的 GitHub Action
- [Coverage Reports in CI](https://github.com/marketplace/actions/codecov) — Codecov 测试覆盖率 Action
