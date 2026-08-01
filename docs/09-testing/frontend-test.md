# 前端测试 (Vitest/Jest)

## 技术背景

dApp 前端与普通 Web 应用最大的不同在于**区块链交互层**：钱包连接、交易签名、合约调用、链切换、Gas 估算。这些部分如果出错，用户可能丢失资产或签名恶意交易。

传统前端测试框架（Jest、Vitest）完全可以测试 dApp 前端，但需要专门处理：Mock 钱包（Coinbase Wallet、MetaMask）、Mock 合约调用、Mock RPC 响应。

Vitest 因为与 Vite 无缝集成、原生 ESM 支持、极快的速度，逐渐成为 Web3 前端测试的首选（替代 Jest）。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 钱包连接无法在测试环境运行 | Mock `window.ethereum` |
| 合约调用依赖链上状态 | Mock viem/publicClient |
| 测试需要真实钱包签名 | 用 anvil 本地链 + 测试账户 |
| 组件测试依赖 Wagmi Provider | 封装 test wrapper |

## 模块与 Demo

### 1. Vitest 配置

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',       // 或 'happy-dom'
    setupFiles: ['./test/setup.ts'],
    globals: true,              // 全局 describe/it/expect
    include: ['**/*.{test,spec}.{ts,tsx}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      include: ['src/**/*.{ts,tsx}'],
    },
  },
})
```

```typescript
// test/setup.ts
import { beforeAll, afterAll, afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'
import '@testing-library/jest-dom/vitest'

// 每个测试后清理 DOM
afterEach(() => {
  cleanup()
})
```

### 2. Mock 钱包（window.ethereum）

```typescript
// test/mocks/wallet.ts
import { vi } from 'vitest'

export function mockWallet() {
  const ethereumMock = {
    isMetaMask: true,
    request: vi.fn(),
    on: vi.fn(),
    removeListener: vi.fn(),
    chainId: '0x1',
    selectedAddress: '0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045',
    networkVersion: '1',
  }

  Object.defineProperty(window, 'ethereum', {
    value: ethereumMock,
    writable: true,
  })

  return ethereumMock
}

export function mockWalletAccounts(accounts: string[]) {
  mockWallet()
  window.ethereum!.request.mockResolvedValue(accounts)
  return window.ethereum!
}

export function mockWalletRejection() {
  mockWallet()
  window.ethereum!.request.mockRejectedValue(
    new Error('User rejected request')
  )
  return window.ethereum!
}

export function mockChainSwitch(chainId: string) {
  window.ethereum!.request.mockImplementation(({ method }) => {
    if (method === 'wallet_switchEthereumChain') return Promise.resolve(null)
    if (method === 'eth_chainId') return Promise.resolve(chainId)
    return Promise.resolve()
  })
}
```

### 3. wagmi 组件测试

```tsx
// test/wagmi-provider.tsx — 测试用的 Wrapper
import { WagmiProvider, createConfig, http } from 'wagmi'
import { mainnet, sepolia } from 'wagmi/chains'
import { mock } from 'wagmi/connectors'

export const testConfig = createConfig({
  chains: [mainnet, sepolia],
  connectors: [
    mock({
      accounts: [
        '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
        '0x70997970C51812dc3A010C7d01b50e0d17dc79C8',
      ],
      features: {
        reconnect: true,
      },
    }),
  ],
  transports: {
    [mainnet.id]: http(),
    [sepolia.id]: http(),
  },
})

export function TestWagmiProvider({ children }: { children: React.ReactNode }) {
  return (
    <WagmiProvider config={testConfig}>
      {children}
    </WagmiProvider>
  )
}
```

```tsx
// components/WalletButton.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { describe, it, expect, beforeEach } from 'vitest'
import { TestWagmiProvider } from '@/test/wagmi-provider'
import { WalletButton } from './WalletButton'

describe('WalletButton', () => {
  beforeEach(() => {
    // 重置 mock connector 状态
  })

  function renderComponent() {
    return render(
      <TestWagmiProvider>
        <WalletButton />
      </TestWagmiProvider>
    )
  }

  it('shows connect button when not connected', () => {
    renderComponent()
    expect(screen.getByText('Connect Wallet')).toBeInTheDocument()
  })

  it('shows address when connected', async () => {
    renderComponent()
    fireEvent.click(screen.getByText('Connect Wallet'))
    // wagmi mock 会自动连接
    expect(await screen.findByText(/0xf39F/)).toBeInTheDocument()
  })
})
```

### 4. 合约调用 Mock

```typescript
// test/mocks/contract.ts
import { vi } from 'vitest'
import * as wagmi from 'wagmi'

// Mock useReadContract
export function mockReadContract<T>(returnValue: T) {
  vi.spyOn(wagmi, 'useReadContract').mockReturnValue({
    data: returnValue,
    isError: false,
    isLoading: false,
    error: null,
    refetch: vi.fn(),
  } as any)
}

// Mock useWriteContract
export function mockWriteContract() {
  const writeContract = vi.fn()
  vi.spyOn(wagmi, 'useWriteContract').mockReturnValue({
    data: undefined,
    writeContract,
    isPending: false,
    error: null,
  } as any)
  return writeContract
}

// Mock useSimulateContract
export function mockSimulateContract(request: any) {
  vi.spyOn(wagmi, 'useSimulateContract').mockReturnValue({
    data: request,
    isError: false,
    error: null,
  } as any)
}
```

```tsx
// components/TokenBalance.test.tsx
import { render, screen } from '@testing-library/react'
import { vi } from 'vitest'
import * as wagmi from 'wagmi'
import { TokenBalance } from './TokenBalance'

describe('TokenBalance', () => {
  it('displays formatted balance', () => {
    // Mock useReadContract 返回余额
    vi.spyOn(wagmi, 'useReadContract').mockReturnValue({
      data: 1500000000000000000n, // 1.5 ETH
      isError: false,
      isLoading: false,
      error: null,
      refetch: vi.fn(),
    } as any)

    vi.spyOn(wagmi, 'useAccount').mockReturnValue({
      address: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
      isConnected: true,
    } as any)

    render(<TokenBalance />)
    expect(screen.getByText(/1.50/)).toBeInTheDocument()
  })

  it('shows loading skeleton', () => {
    vi.spyOn(wagmi, 'useReadContract').mockReturnValue({
      data: undefined,
      isError: false,
      isLoading: true,
      error: null,
      refetch: vi.fn(),
    } as any)

    render(<TokenBalance />)
    expect(screen.getByTestId('skeleton')).toBeInTheDocument()
  })

  it('shows error state', () => {
    vi.spyOn(wagmi, 'useReadContract').mockReturnValue({
      data: undefined,
      isError: true,
      isLoading: false,
      error: new Error('Failed to fetch'),
      refetch: vi.fn(),
    } as any)

    render(<TokenBalance />)
    expect(screen.getByText(/error/i)).toBeInTheDocument()
  })
})
```

### 5. 使用 Anvil 做集成测试

```typescript
// test/integration/swap.test.ts
import { createPublicClient, createWalletClient, http } from 'viem'
import { foundry } from 'viem/chains'

// 假设 anvil 在 localhost:8545 运行
const publicClient = createPublicClient({
  chain: foundry,
  transport: http('http://localhost:8545'),
})

const walletClient = createWalletClient({
  chain: foundry,
  transport: http('http://localhost:8545'),
})

describe('Swap Integration', () => {
  beforeAll(async () => {
    // 部署测试合约到 anvil
    // 或使用 anvil 的 fork 模式
  })

  it('should swap tokens', async () => {
    const hash = await walletClient.sendTransaction({
      account: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
      to: '0x...', // swap router
      data: '0x...', // encoded swap
    })

    const receipt = await publicClient.waitForTransactionReceipt({ hash })
    expect(receipt.status).toBe('success')
  })
})
```

## 核心原理

### Web3 前端测试的三层金字塔

Web3 前端测试面临独特的挑战：**钱包连接**、**合约交互**、**链状态依赖**——这些在传统前端测试中不存在。测试金字塔需要适配：

```mermaid
graph TD
    subgraph "测试金字塔 (Web3 适配)"
        E2E["🔺 E2E: Playwright + Synpress<br/>真实浏览器 + 真实钱包扩展<br/>数量: ~10, 速度: 慢(分钟级)"]
        
        INT["🟨 集成测试: Vitest + Mock Provider<br/>组件 + 合约交互(Mocked)<br/>数量: ~50, 速度: 中(秒级)"]
        
        UNIT["🟩 单元测试: Vitest<br/>纯函数/组件渲染/Hooks<br/>数量: ~200+, 速度: 快(毫秒级)"]
    end

    E2E --> INT
    INT --> UNIT

    style E2E fill:#fbbf24,color:#000
    style INT fill:#60a5fa,color:#000
    style UNIT fill:#4ade80,color:#000
```

### Mock Provider 的工作原理

Web3 前端的核心测试挑战在于：**如何在没有真实钱包的情况下测试合约交互？**

**Mock Provider 策略**：

1. **`viem` 的 `createTestClient`**：创建内存中的测试链，`walletClient` 可以模拟任意账户签名交易。

2. **Wagmi 的 `mockConnector`**：注入虚拟连接器，模拟"已连接"状态，`useAccount()` 返回预设地址。

3. **合约 Mock**：对 `useReadContract` 返回预设数据，对 `useWriteContract` 跟踪调用参数而非真实发送交易。

```typescript
// 核心原理：注入可控的 Provider
const mockClient = createTestClient({
  chain: mainnet,
  mode: 'anvil',  // 内存链
  account: '0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266',
});

// 所有合约读取走 mock，不触网
mockClient.mockContractRead({
  address: usdcAddress,
  abi: usdcAbi,
  functionName: 'balanceOf',
  args: [alice],
  returnValue: parseUnits('1000', 6),
});
```

### 关键原则：信任边界

测试前端时，**不要测试合约逻辑**——那是 Foundry 的职责。前端测试的信任边界是：
- ✅ 测试：UI 是否正确渲染合约返回的数据、用户交互是否触发正确的合约调用
- ❌ 不测试：合约内部计算逻辑（如 `x*y=k` 是否成立）

## 面试核心

### Q1: Vitest 和 Jest 在 Web3 项目中的选择？
- **Vitest**：如果项目用 Vite 构建（Vite + React 是主流），选 Vitest。原生 ESM，不需要配置复杂的 transform。
- **Jest**：老旧项目或需要特定 Jest 插件。Web3 新项目基本都选 Vitest。
- 核心区别：Vitest 速度更快（esbuild 转换），与 Vite 共享配置。

### Q2: 如何 Mock wagmi hooks？
使用 `vi.spyOn` Mock wagmi 导出的 hooks：
```typescript
import * as wagmi from 'wagmi'
vi.spyOn(wagmi, 'useAccount').mockReturnValue({...})
vi.spyOn(wagmi, 'useReadContract').mockReturnValue({...})
vi.spyOn(wagmi, 'useWriteContract').mockReturnValue({...})
```

### Q3: dApp 前端测试应该覆盖哪些关键场景？
1. **钱包状态**：未连接、连接中、已连接、切换链、断开
2. **交易流程**：确认、pending、成功、失败、用户拒绝
3. **合约读取**：加载中、数据正确、错误状态、空数据
4. **链切换**：正确链、错误链、添加新链
5. **边界情况**：余额不足、Gas 不够、网络断开

### Q4: 组件测试 vs E2E 测试的分工？
- **组件测试（Vitest）**：测试单个组件的逻辑和渲染。Mock 所有外部依赖（钱包、合约、RPC）。快速、可靠、CI 友好。
- **E2E 测试（Playwright/Synpress）**：测试完整用户流程。真实浏览器 + 真实钱包扩展。慢、flaky、但最接近真实。
- 遵循测试金字塔：大量组件测试 + 少量 E2E 测试。

## 参考资料

- [Jest 官方文档](https://jestjs.io/docs/getting-started) — JavaScript/TypeScript 测试框架
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) — React 组件测试最佳实践
- [Vitest 官方文档](https://vitest.dev/) — 基于 Vite 的现代测试框架，适配前端项目
- [wagmi/cli Testing](https://wagmi.sh/cli/plugins/testing) — wagmi 提供的测试插件
- [Cypress Component Testing](https://docs.cypress.io/guides/component-testing/overview) — Cypress 组件测试指南
- [Mock Service Worker (MSW)](https://mswjs.io/docs/) — API Mocking 库，适用于 RPC 请求模拟
- [viem Testing Guide](https://viem.sh/docs/clients/test) — viem 的 Test Client 使用文档
