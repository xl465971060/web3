# 多链切换：chain config、addChain、switchChain、wagmi chains

## 背景与痛点

2024 年是"多链并行"的时代——以太坊 L1 是结算层，Arbitrum/Base/Optimism 是执行层，加上 Polygon PoS 的庞大用户群，一个 dApp 不支持至少 5 条链就没有竞争力。

但多链支持远不是"加个 RPC URL"那么简单：
- **链配置碎片化**：每条链有不同的 chain ID、RPC URL、区块浏览器、原生货币符号。手动维护几十个 JSON 对象易出错
- **EIP-3085（addEthereumChain）的用户体验**：MetaMask 弹出确认对话框，用户点拒绝就断了整个流程
- **EIP-3326（wallet_switchEthereumChain）的静默失败**：如果链未添加到钱包，switch 静默失败，必须 fallback 到 addChain
- **链切换的副作用**：切换链后，所有 `useReadContract` 的缓存数据变成 stale，用户看到的是旧链的数据
- **L2 的特殊性**：Optimism/Arbitrum 的 L1→L2 桥接、Gas 预估偏差、`eth_call` 的 tracer 差异

wagmi v2 和 viem 在链定义上做到了标准化，但理解链切换的完整流程、错误处理和边界 case 是面试中的高频考点。

## 核心模块

### 1. Chain 配置基础

```typescript
import { defineChain } from "viem";
import { chainConfig } from "viem/op-stack";

// viem 内置了 50+ 主流链
import {
  mainnet, arbitrum, base, optimism, polygon,
  avalanche, bsc, gnosis, zksync, linea, scroll,
} from "viem/chains";

// 自定义链（L2 / 测试网 / 私有链）
const myL2Chain = defineChain({
  id: 42069,
  name: "My OP Stack L2",
  nativeCurrency: { name: "Ether", symbol: "ETH", decimals: 18 },
  rpcUrls: {
    default: { http: ["https://rpc.myl2.io"] },
    public: { http: ["https://rpc.myl2.io"] },
  },
  blockExplorers: {
    default: { name: "MyExplorer", url: "https://explorer.myl2.io" },
  },
  contracts: {
    // L1 上的合约（跨链桥、Multicall3 等）
    multicall3: {
      address: "0xca11bde05977b3631167028862be2a173976ca11",
    },
  },
  // 可选：op-stack 配置
  sourceId: 1,  // 源于哪条 L1
});

// 从 viem/op-stack 创建带 L1 关系的 OP Stack L2
import { defineChain } from "viem";
import { chainConfig } from "viem/op-stack";

const customOpChain = defineChain({
  ...chainConfig,
  id: 7777,
  name: "Custom OP Chain",
  rpcUrls: {
    default: { http: ["https://rpc.customop.io"] },
  },
  contracts: {
    ...chainConfig.contracts,
    portal: { address: "0x..." },
    l2OutputOracle: { address: "0x..." },
    l1StandardBridge: { address: "0x..." },
  },
});
```

### 2. 链切换核心逻辑

```typescript
import { useAccount, useSwitchChain } from "wagmi";

function ChainSwitcher() {
  const { chain: currentChain } = useAccount();
  const { switchChain, isPending, error } = useSwitchChain();

  const handleSwitch = (chainId: number) => {
    switchChain({ chainId });
  };

  return (
    <div>
      <p>Current: {currentChain?.name ?? "Not connected"}</p>
      <div className="grid grid-cols-2 gap-2">
        {[1, 42161, 8453, 10, 137].map(chainId => (
          <button
            key={chainId}
            disabled={currentChain?.id === chainId || isPending}
            onClick={() => handleSwitch(chainId)}
            className={currentChain?.id === chainId ? "active" : ""}
          >
            {getChainName(chainId)}
          </button>
        ))}
      </div>
      {error && <p className="text-red-500">{error.message}</p>}
    </div>
  );
}
```

### 3. viem 层面的链切换（底层实现）

```typescript
// EIP-3326：切换链
async function switchNetwork(chainId: number) {
  try {
    await window.ethereum!.request({
      method: "wallet_switchEthereumChain",
      params: [{ chainId: `0x${chainId.toString(16)}` }],
    });
  } catch (error: any) {
    // 链尚未添加到钱包 → 先添加再切换
    if (error.code === 4902) {
      await addNetwork(chainId);
    } else {
      throw error;
    }
  }
}

// EIP-3085：添加链到钱包
async function addNetwork(chainId: number) {
  const chain = getChainById(chainId); // 从 chain config 获取

  await window.ethereum!.request({
    method: "wallet_addEthereumChain",
    params: [{
      chainId: `0x${chainId.toString(16)}`,
      chainName: chain.name,
      rpcUrls: [chain.rpcUrls.default.http[0]],
      nativeCurrency: chain.nativeCurrency,
      blockExplorerUrls: chain.blockExplorers?.default?.url
        ? [chain.blockExplorers.default.url]
        : [],
    }],
  });
}
// wagmi 的 useSwitchChain 内部就是这个逻辑
```

### 4. 多链 RPC 管理——避免单点故障

```typescript
import { createPublicClient, http, fallback } from "viem";

// 单链多 RPC 故障转移
const client = createPublicClient({
  chain: mainnet,
  transport: fallback([
    http("https://eth-mainnet.g.alchemy.com/v2/KEY1"),
    http("https://mainnet.infura.io/v3/KEY2"),
    http("https://rpc.ankr.com/eth"),
  ], {
    rank: {
      interval: 60_000,  // 每 60s 重新排名（选最快的）
      sampleCount: 5,    // ping 5 次取平均延迟
    },
    retryCount: 3,        // 每个 RPC 失败重试 3 次
    retryDelay: 100,      // 重试间隔 100ms
  }),
});

// 多链多 RPC — 生产级方案
const transports = {
  [mainnet.id]: fallback([
    http("https://eth-mainnet.g.alchemy.com/v2/KEY"),
    http("https://rpc.mevblocker.io"),
  ]),
  [arbitrum.id]: fallback([
    http("https://arb-mainnet.g.alchemy.com/v2/KEY"),
    http("https://arb1.arbitrum.io/rpc"),
  ]),
  [base.id]: fallback([
    http("https://base-mainnet.g.alchemy.com/v2/KEY"),
    http("https://mainnet.base.org"),
  ]),
};

export const wagmiConfig = createConfig({
  chains: [mainnet, arbitrum, base],
  transports,
  // ...
});
```

### 5. 链切换后的副作用处理

```typescript
import { useEffect, useRef } from "react";
import { useAccount } from "wagmi";

// 监听链切换，刷新所有数据
function useChainChangeHandler() {
  const { chainId } = useAccount();
  const prevChainId = useRef<number | null>(null);

  useEffect(() => {
    if (chainId && prevChainId.current && chainId !== prevChainId.current) {
      console.log(`Chain switched: ${prevChainId.current} → ${chainId}`);

      // 1. 使所有 wagmi 的 useReadContract 缓存失效
      //    自动由 React Query 的 key 变更触发（chainId 是 key 的一部分）

      // 2. 断开旧链的 WebSocket 事件监听
      //    wagmi 的 useWatchContractEvent 自动处理

      // 3. 更新 1inch/Balancer 等聚合器的链状态
      //    手动触发
    }
    prevChainId.current = chainId;
  }, [chainId]);
}
```

## 核心原理

### EIP-3085 与 EIP-3326 的链切换双步协议

钱包链切换的实际流程不是"一个 API call"，而是**带 fallback 的两步协议**：

```mermaid
sequenceDiagram
    participant dApp as dApp
    participant Wallet as 钱包 (MetaMask)
    participant impl as 内部实现

    dApp->>Wallet: wallet_switchEthereumChain({ chainId: 42161 })
    
    alt 链已存在
        Wallet->>Wallet: 检查内部链列表
        Wallet->>impl: 切换当前链
        impl-->>dApp: ✅ null (成功)
    else 链不存在
        Wallet-->>dApp: ❌ error { code: 4902 }
        dApp->>Wallet: wallet_addEthereumChain({ chainId, rpcUrls, ... })
        Wallet->>Wallet: 用户确认弹窗
        alt 用户接受
            Wallet->>impl: 添加链 + 自动切换
            impl-->>dApp: ✅ null (成功)
        else 用户拒绝
            Wallet-->>dApp: ❌ error { code: 4001 }
        end
    end
```

EIP-3085 的 `wallet_addEthereumChain` 参数中，`chainId` 是 **hex 编码**的（`0xa4b1` 而非 `42161`），这是常见的错误来源。wagmi 内部自动完成此转换。

### L2 Gas 估算的偏差来源：L1 Data Fee

L2 交易的实际 gas 成本由两部分组成，但 `eth_estimateGas` 通常只返回第一部分：

```
Total Cost = L2 Execution Gas + L1 Data Fee

L2 Execution Gas：
  - EVM opcode 执行成本（与 L1 相同）
  - 由 L2 排序器计算
  - eth_estimateGas 可以准确预估 ✅

L1 Data Fee：
  - 将 calldata 发布到 L1 的成本（实现数据可用性）
  - = L1 gas price × calldata bytes × dynamic_overhead
  - eth_estimateGas 通常不包含 ❌
```

```mermaid
graph TD
    subgraph L2_Tx["L2 交易"]
        Exec["L2 Execution<br/>(排序器执行)"] --> Cost1["Gas₁ = eth_estimateGas"]
        Data["Calldata<br/>(交易数据)"] --> L1["发布到 L1<br/>(确保数据可用性)"]
        L1 --> Cost2["Gas₂ = L1 Gas Price × Bytes"]
    end
    
    Cost1 --> Total["Total Cost = Gas₁ + Gas₂"]
    Cost2 --> Total
    
    Total -.->|预估偏差| Diff["实际比预估多 5-30%<br/>(L1 fee 未计入)"]
    
    style Diff fill:#fbbf24,color:#000
```

解决方案：手动查询 L2 的 `GasPriceOracle` 预编译合约获取 L1 fee，或在预估 Gas 上乘以安全系数（1.3-1.5×）。

### 跨链合约地址映射的确定性

以太坊合约地址在 L1 和 L2 之间的关系不是自动的——`CREATE` 和 `CREATE2` 的确定性只在**同一链**上有效：

```
L1 上部署合约 C 的地址 = keccak256(rlp[sender, sender_nonce_on_L1])[12:]
L2 上部署合约 C 的地址 = keccak256(rlp[sender, sender_nonce_on_L2])[12:]

由于 sender 的 nonce 在 L1 和 L2 上独立，同一工厂在不同链上部署的合约地址通常不同。
```

Uniswap 能保证 L1 和 L2 有相同的 Router 地址，是因为他们用 **CREATE2** 从确定性部署工厂部署，保证了跨链地址一致——`salt` 和 `init_code` 跨链相同则地址相同。

## 面试痛点与核心逻辑

### Q1: `wallet_switchEthereumChain` 和 `wallet_addEthereumChain` 的执行顺序？

**核心逻辑**：标准流程是始终先尝试 `wallet_switchEthereumChain`——如果链已存在于钱包中（用户之前添加过），直接切换，返回 success。如果返回 error code 4902（链不存在），则 fallback 到 `wallet_addEthereumChain` 先添加再切换。注意：有些钱包（如 old MetaMask）不支持 switchChain，必须始终用 addChain。wagmi 内部已处理这些兼容性。

### Q2: 切换链后为什么合约数据还是旧链的？

**核心逻辑**：wagmi 的 `useReadContract` 使用 React Query 的 query key——query key 包含 `chainId` 和 `address`。切换链后 chainId 变化，React Query 自动标记旧 key 的数据为 stale 并重新获取。但 stale 数据仍会在短暂窗口内显示（`staleTime` 默认 0 即刻重新获取，`gcTime` 默认 5 分钟）。若看到旧数据持续显示：检查是否有自定义的 `staleTime`、网络是否连接新链的 RPC、或 ABI 在新链上的合约地址是否定错了。

### Q3: L2（如 Base）的 Gas 估算为什么经常不准？

**核心逻辑**：L2 交易的 gas 由两部分组成：L2 execution gas + L1 data fee（将 calldata 发布到 L1 的成本）。`eth_estimateGas` 在大多数 L2 RPC 只返回 L2 execution gas——缺失的 L1 data fee 在交易执行时额外扣除。结果是：预估 gas=50000，实际消耗约 55000。解决方案：(1) 估算后乘以 1.3-1.5 的安全系数；(2) Base/Optimism 提供了 `eth_gasPrice` 的 L1 fee 调整（OP Stack 的 `GasPriceOracle` 预编译合约）；(3) 用 viem 的 `estimateFeesPerGas` + chain-specific `estimateL1Fee`。

### Q4: 如何在用户切换链后保持"同一合约"的上下文？

**核心逻辑**：以太坊的合约地址在 L2 上不保证一致。Uniswap V3 在 Mainnet 的 Router 是 `0xE592...`，在 Arbitrum 是 `0xE592...`（Uniswap 特意在 L2 部署了相同地址），但很多合约不是（如 L1 的 DAI vs L2 的 bridged DAI）。解决方案：(1) 维护 `chainId → address` 的映射表；(2) 对于桥接代币，使用规范化的 token list（如 Uniswap TokenList）；(3) 在链切换后先调用 `getContract` 获取该链上的合约地址，若不存在则 fallback。

### Q5: wagmi chains 和 viem chains 有区别吗？能否混用？

**核心逻辑**：wagmi v2 的 chains 底层就是 viem 的 `Chain` 类型——完全兼容，可以混用。`wagmi/chains` 只是重新导出了 `viem/chains` 的常用链。但注意：(1) wagmi 的 `createConfig` 需要 chains 数组用于类型推导；(2) 如果使用了 OP Stack L2 的特性（如 `estimateL1Fee`），需要从 `viem/op-stack` 导入并扩展 Chain 类型；(3) 自定义的 `defineChain` 产出与内置链类型完全兼容。

## 参考资料

- [Wagmi Chain Configuration](https://wagmi.sh/react/chains) — wagmi 内置链及自定义链配置参考
- [Chainlist](https://chainlist.org/) — EVM 兼容链 RPC/Chain ID/浏览器元数据汇总
- [viem Chains Reference](https://viem.sh/chains) — viem 内置链定义参考
- [EIP-3085: wallet_addEthereumChain](https://eips.ethereum.org/EIPS/eip-3085) — 钱包添加链的 RPC 方法标准
- [EIP-3326: wallet_switchEthereumChain](https://eips.ethereum.org/EIPS/eip-3326) — 钱包切换链的 RPC 方法标准
- [RainbowKit Chain Configuration](https://www.rainbowkit.com/docs/chains) — RainbowKit 多链配置指南
- [Omnichain / LayerZero](https://docs.layerzero.network/) — 全链互操作协议文档
- [Across Protocol Documentation](https://docs.across.to/) — 跨链桥协议文档
