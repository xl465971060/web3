# E2E 测试（Synpress / Playwright + MetaMask Mock）

## 背景与痛点

E2E 测试（端到端测试）验证整个 DApp 从用户视角的完整工作流程——点击 Connect Wallet、签名交易、等待确认、查看结果。Web3 E2E 测试的独有挑战在于：

**(1) 钱包交互**：传统 E2E 框架（Playwright、Cypress）无法直接操作 MetaMask 的弹出窗口——钱包是独立于浏览器的扩展/窗口，跨进程自动化极其脆弱。**(2) 密钥管理**：E2E 需要真实的私钥来签名交易，如何在 CI 中安全注入而不泄露？**(3) 链环境一致性**：E2E 跑在主网太贵且不可控，跑在本地测试网需要提前部署所有合约并设置正确的链状态（代币余额、allowance、NFT 持有等）。**(4) 不稳定性**：交易确认需要等区块，不同网络出块速度不一，测试容易超时或顺序错乱。

如果跳过 E2E，你永远不知道"用户点 Connect → 签名 → 交易成功"这条最关键的路径有没有被前端代码的某次重构破坏。

## 核心模块

### 1. Synpress —— Web3 原生 E2E

Synpress 是基于 Playwright 封装的 Web3 E2E 框架，内置 MetaMask mock 或真实扩展控制：

```bash
npx synpress run --config synpress.config.ts
```

```typescript
// synpress.config.ts
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  timeout: 120_000,
  use: {
    baseURL: 'http://localhost:3000',
    headless: false,
  },
})
```

### 2. MetaMask Mock（推荐 CI 方案）

```typescript
// e2e/swap.test.ts
import { test, expect } from '@playwright/test'
import { mockMetaMask } from 'synpress/playwright'

test.describe('Token Swap', () => {
  test.beforeEach(async ({ page }) => {
    // Synpress 内置的能力：直接注入 mock 钱包状态
    await mockMetaMask(page, {
      accounts: ['0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266'],
      chainId: '0x1',
      balance: '100000000000000000000', // 100 ETH
    })
  })

  test('connect wallet and swap tokens', async ({ page }) => {
    await page.goto('/')
    
    // 点击 "Connect Wallet"
    await page.click('button:has-text("Connect Wallet")')
    
    // 验证连接成功
    await expect(page.locator('.wallet-address'))
      .toContainText('0xf39F')
    
    // 输入 swap 数量
    await page.fill('input[name="amountIn"]', '10')
    
    // 点击 Swap
    await page.click('button:has-text("Swap")')
    
    // 验证交易确认提示
    await expect(page.locator('.tx-pending')).toBeVisible()
  })
})
```

### 3. 裸 Playwright + anvil（Fork 测试方案）

```typescript
// e2e/anvil-setup.ts
import { execSync } from 'child_process'
import { createPublicClient, http } from 'viem'
import { mainnet } from 'viem/chains'

// 启动 anvil fork
execSync(
  'anvil --fork-url $MAINNET_RPC --fork-block-number 19000000 &',
  { env: { ...process.env } }
)

const client = createPublicClient({
  chain: mainnet,
  transport: http('http://localhost:8545'),
})

// 验证 fork 状态
const blockNumber = await client.getBlockNumber()
console.log('Fork at block:', blockNumber)
```

```typescript
// e2e/full-flow.test.ts
import { test, expect } from './fixtures/anvil.fixture'

test('complete swap flow on fork', async ({ page, anvilClient }) => {
  // 1. 向测试账号转 ETH（模拟 whale）
  await anvilClient.sendTransaction({
    to: '0xTestAccount',
    value: parseEther('100'),
  })
  
  // 2. 执行完整 swap 流程
  await page.goto('/swap')
  await page.connectWallet() // helper
  await page.fill('[data-testid="input-amount"]', '5')
  await page.click('[data-testid="swap-button"]')
  
  // 3. 验证 MetaMask 确认弹窗并确认
  await page.approveTransaction()
  
  // 4. 验证成功状态
  await expect(page.locator('[data-testid="success-banner"]'))
    .toBeVisible({ timeout: 30000 })
})
```

### 4. CI 集成（GitHub Actions）

```yaml
# .github/workflows/e2e.yml
e2e:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: foundry-rs/foundry-toolchain@v1
    - run: npm ci
    - run: npx playwright install --with-deps
    - name: Start app & run E2E
      env:
        MAINNET_RPC: ${{ secrets.MAINNET_RPC }}
      run: |
        npm run dev &
        sleep 5
        npx synpress run
```

## 核心原理

### Web3 E2E 测试的独特挑战

Web3 应用的端到端测试比传统 Web2 复杂一个数量级——因为增加了**钱包签名**、**交易确认**、**链状态等待**这三个异步且不可靠的环节。

**核心挑战矩阵**：

| 挑战 | Web2 | Web3 |
|------|------|------|
| 身份验证 | Cookie/Token（可编程注入） | 钱包私钥签名（需要用户物理确认） |
| 状态变更 | API 响应即确认（毫秒级） | 交易需等待区块确认（秒-分钟级） |
| 测试数据 | 数据库 seed（确定性） | 链上状态 + 预言机（非确定性） |
| 回滚 | 数据库事务回滚 | 区块链不可回滚（fork 重置） |

**Synpress 的解决方案**：

Synpress 在 Playwright 之上添加了 MetaMask 控制层，核心机制是：
1. **`mockMetaMask`**：注入预签名的钱包状态，跳过真实 MetaMask 弹窗
2. **Anvil Fork 后端**：E2E 测试在 Anvil fork 上执行，所有交易瞬间确认（无等待）
3. **账户预充值**：测试账户自动拥有 ETH 和测试代币

```mermaid
sequenceDiagram
    participant Test as Playwright Test
    participant Browser as 浏览器 (Chromium)
    participant Synpress as Synpress 插件
    participant MM as Mock MetaMask
    participant Anvil as Anvil Fork 节点

    Test->>Browser: 打开 dApp 页面
    Browser->>Synpress: 检测钱包连接
    Synpress->>MM: 注入预签名钱包状态
    MM-->>Synpress: 返回 mock 账户

    Test->>Browser: 点击 "Swap" 按钮
    Browser->>MM: eth_sendTransaction
    MM->>Anvil: 签名并发送交易
    Note over Anvil: 即时出块 (0s block time)
    Anvil-->>MM: txHash + receipt
    MM-->>Browser: 交易已确认

    Test->>Browser: 等待 UI 更新
    Note over Test: 验证余额变化/事件触发

    Test->>Anvil: 重置 fork 状态
    Note over Anvil: 为下一个测试准备干净状态
```

### 决定 fork vs mock 的核心判据

- **Mock 钱包 + 空 Anvil**：快速冒烟测试，适合 PR 级别（~30s）
- **Fork 主网 + Mock 钱包**：真实合约交互，适合发布前验证（~2-5min）
- **Fork 主网 + 真实钱包扩展**：最接近生产，适合关键流程（~5-10min）

E2E 测试的黄金法则：**只在必须验证"真实集成"时才上 Fork**——其余走 mock，保持 CI 速度。

## 面试痛点与核心逻辑

**Q: Synpress vs 裸 Playwright 怎么选？**
- Synpress 内置 wallet mock，适合快速搭建
- 裸 Playwright + anvil 适合需要真实链上状态验证的场景
- 推荐 CI 用 Synpress mock，定期用 anvil fork 做回归

**Q: 如何解决 E2E 时间过长？**
- 使用 anvil fork（比测试网快 10x+）
- 并行 shard 测试文件（Playwright workers）
- 按重要性分层：critical path 每 PR 跑，full suite 每日跑

**Q: MetaMask 弹窗怎么自动化？**
- Synpress 用 `mockMetaMask` 注入状态，跳过真实弹窗
- 或用 `page.evaluate` 直接调用 `window.ethereum.request`
- 真弹窗方案不稳定，CI 不推荐

**核心逻辑**：Web3 E2E 的本质是"要么 mock 钱包完全脱离真实签名流程（快+稳），要么 fork 主网跑真实合约交互（准确但慢+贵）"——工程上倾向于前者覆盖大部分用例，后者做关键路径验证。

## 参考资料

- [Playwright 官方文档](https://playwright.dev/docs/intro) — 跨浏览器 E2E 测试框架
- [Synpress: Web3 E2E 测试](https://github.com/Synthetixio/synpress) — 基于 Playwright 的 Web3 dApp 测试工具
- [Cypress 官方文档](https://docs.cypress.io/) — JavaScript E2E 测试框架
- [Anvil 文档](https://book.getfoundry.sh/anvil/) — 本地以太坊测试节点，用于 E2E 链上交互
- [Page Object Model Pattern](https://playwright.dev/docs/pom) — Playwright 推荐的页面对象模型设计模式
- [CI/CD 中的 E2E 测试](https://playwright.dev/docs/ci) — Playwright CI 集成指南
