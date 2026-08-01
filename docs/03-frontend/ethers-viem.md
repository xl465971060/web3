# ethers.js v6 vs viem v2：对比、迁移指南

## 背景与痛点

ethers.js 从 2017 年起就是以太坊前端的标准库，v5 是使用最广泛的版本。但 2023 年 ethers v6 发布时，一个竞争对手也崛起了：viem——由 wagmi 团队（Wevm）开发的原生 TypeScript 以太坊库，强调类型安全、tree-shaking 和极致性能。

开发者面临的真实选择困境：
- **ethers v5 → v6 的 Breaking Changes 已经够多**（`BigNumber` → `bigint`、`ethers.providers` → `ethers.JsonRpcProvider`、函数签名全部重命名）
- **viem 的 API 设计完全不同**——不是"更好的 ethers"，而是一种新范式
- **wagmi v2 强制绑定 viem**——如果团队用了 wagmi，实际上已经间接依赖 viem

痛点：(1) 已有项目基于 ethers v5，升级到 v6 还是迁移到 viem？(2) viem 的 `encodeFunctionData` 和 ethers 的 `interface.encodeFunctionData` 行为一致吗？(3) 多链支持在两者之间有何差异？(4) TypeScript 类型推断的质量差距有多大？

## 核心模块

### 1. Provider（提供者）对比

```typescript
// ===== ethers v6 =====
import { ethers, JsonRpcProvider } from "ethers";

const provider = new JsonRpcProvider("https://eth-mainnet.g.alchemy.com/v2/KEY");

// 查询
const balance = await provider.getBalance("vitalik.eth"); // ENS 自动解析
const block = await provider.getBlock("latest");
const gasPrice = await provider.getFeeData();

// ===== viem v2 =====
import { createPublicClient, http } from "viem";
import { mainnet } from "viem/chains";

const client = createPublicClient({
  chain: mainnet,
  transport: http("https://eth-mainnet.g.alchemy.com/v2/KEY"),
});

const balance = await client.getBalance({ address: "0xd8dA6..." });
const block = await client.getBlock();
const gasPrice = await client.getGasPrice();

// 关键区别：
// 1. viem 的 chain 是显式参数（包含序列化逻辑），ethers 不感知
// 2. viem 的函数参数都是对象（命名参数），ethers 是位置参数
// 3. viem 要求地址是 `0x${string}`，不支持 ENS（用 viem/ens 扩展）
```

### 2. Wallet（签名者）对比

```typescript
// ===== ethers v6 =====
const wallet = new ethers.Wallet(privateKey, provider);
const tx = await wallet.sendTransaction({
  to: "0x...",
  value: ethers.parseEther("1.0"),
});
await tx.wait();

// ===== viem v2 =====
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(privateKey);
const walletClient = createWalletClient({
  account,
  chain: mainnet,
  transport: http(),
});

const hash = await walletClient.sendTransaction({
  to: "0x...",
  value: parseEther("1.0"),
});

// 等待确认
const publicClient = createPublicClient({
  chain: mainnet,
  transport: http(),
});
const receipt = await publicClient.waitForTransactionReceipt({ hash });
```

### 3. 合约交互对比

```typescript
// ERC20 ABI（viem 用 const 断言保留字面量类型）
const erc20Abi = [
  {
    name: "transfer",
    type: "function",
    stateMutability: "nonpayable",
    inputs: [
      { name: "to", type: "address" },
      { name: "amount", type: "uint256" },
    ],
    outputs: [{ name: "success", type: "bool" }],
  },
  {
    name: "balanceOf",
    type: "function",
    stateMutability: "view",
    inputs: [{ name: "account", type: "address" }],
    outputs: [{ name: "balance", type: "uint256" }],
  },
] as const;

// ===== ethers v6 =====
const contract = new ethers.Contract(tokenAddress, erc20Abi, provider);
const balance = await contract.balanceOf(userAddress);   // → bigint
const tx = await contract.connect(wallet).transfer(to, amount);
await tx.wait();

// ===== viem v2 =====
// 读操作（publicClient）
const balance = await client.readContract({
  address: tokenAddress,
  abi: erc20Abi,
  functionName: "balanceOf",
  args: [userAddress],
}); // → bigint，类型自动推导 ✅

// 写操作（walletClient）
const { request } = await client.simulateContract({
  address: tokenAddress,
  abi: erc20Abi,
  functionName: "transfer",
  args: [to, amount],
  account,
});
const hash = await walletClient.writeContract(request);
// viem 推荐 simulate 后再执行（预检 gas + 状态）
```

### 4. ABI 编码对比

```typescript
// ===== ethers v6 =====
const iface = new ethers.Interface(erc20Abi);
const calldata = iface.encodeFunctionData("transfer", [to, amount]);
const decoded = iface.decodeFunctionResult("balanceOf", resultData);

// ===== viem v2 =====
import { encodeFunctionData, decodeFunctionResult } from "viem";

const calldata = encodeFunctionData({
  abi: erc20Abi,
  functionName: "transfer",
  args: [to, amount],
});
const decoded = decodeFunctionResult({
  abi: erc20Abi,
  functionName: "balanceOf",
  data: resultData,
});
// viem 全部是纯函数（无类实例），支持 tree-shaking
```

### 5. 大小单位与格式

```typescript
// ===== ethers v6 =====
ether.parseEther("1.0")   // → 1000000000000000000n
ether.formatEther(value)  // → "1.0"
ether.parseUnits("1.0", 6)  // USDC 6 decimals

// ===== viem v2 =====
parseEther("1.0")         // → 1000000000000000000n
formatEther(value)        // → "1.0"
parseUnits("1.0", 6)      // USDC 6 decimals
// 几乎相同，但 viem 是纯函数（tree-shakeable）
```

### 6. 从 ethers v5 迁移到 viem v2 对照表

| 功能 | ethers v5 | ethers v6 | viem v2 |
|------|-----------|-----------|---------|
| Provider | `new ethers.providers.JsonRpcProvider(url)` | `new ethers.JsonRpcProvider(url)` | `createPublicClient({ transport: http(url) })` |
| Wallet | `new ethers.Wallet(pk, provider)` | `new ethers.Wallet(pk, provider)` | `privateKeyToAccount(pk)` + `createWalletClient` |
| Balance | `provider.getBalance(addr)` | `provider.getBalance(addr)` | `client.getBalance({ address: addr })` |
| Contract Read | `contract.fn(args)` | `contract.fn(args)` | `client.readContract({ address, abi, functionName, args })` |
| ABI Encode | `iface.encodeFunctionData("fn", args)` | `iface.encodeFunctionData("fn", args)` | `encodeFunctionData({ abi, functionName, args })` |
| BigNumber | `BigNumber.from(...)` | `bigint` (原生) | `bigint` (原生) |
| ENS | `provider.resolveName("vitalik.eth")` | `provider.resolveName(...)` | 独立包 `viem/ens` |
| 事件监听 | `contract.on("Event", cb)` | `contract.on("Event", cb)` | `client.watchContractEvent({ ... })` |

## 核心原理

### viem 的函数式架构：Actions + Transports 分离

ethers.js 的核心抽象是**类的继承体系**（`BaseProvider → JsonRpcProvider → FallbackProvider`），而 viem 采用了**纯函数 + 可插拔 Transport** 的架构：

```mermaid
graph TD
    subgraph Viem["viem 架构 (函数式)"]
        Action1["getBalance(client, {address})"]
        Action2["readContract(client, {...})"]
        Action3["sendTransaction(client, {...})"]
        
        Transport1["http(url)"]
        Transport2["webSocket(url)"]
        Transport3["fallback([...])"]
        Transport4["public (EIP-1193)"]
        
        Action1 --> Transport1
        Action2 --> Transport3
        Action3 --> Transport2
    end
    
    subgraph Ethers["ethers 架构 (OOP)"]
        E1["JsonRpcProvider"] --> E2["getBalance(addr)"]
        E3["WebSocketProvider"] --> E4["getLogs(filter)"]
        E1 -.->|不兼容| E3
    end
    
    style Viem fill:#4ade80,color:#000
    style Ethers fill:#1a1a2e,color:#fff
```

这种设计的优势：
1. **测试友好**：只需替换 transport 为 `custom({ request })`，无需 mock 网络层
2. **Tree-shaking**：只打包使用的 actions（`getBalance`、`readContract`），不打包 `sendTransaction`
3. **Transport 独立**：从 HTTP 切换到 WebSocket 只需改 transport 参数，action 代码不变

### simulateContract 的 Triple-Estimate 策略

viem 的 `simulateContract` 不仅仅执行 `eth_call`，它执行**三项预检**：

```typescript
// simulateContract 内部逻辑（简化）
async function simulateContract(params) {
  // 1. 执行交易（eth_call）——检测业务逻辑错误
  const { result, gasUsed } = await call(params);
  
  // 2. 估算 Gas（eth_estimateGas）——包含 EIP-1559 L1 fee（L2 场景）
  const estimatedGas = await estimateGas(params);
  
  // 3. 构造完整的 request 对象——包含所有已估算参数
  return {
    request: {
      to: params.address,
      data: encodedCalldata,
      gas: estimatedGas,  // ✅ 已验证过的 Gas
      value: result.requiredEth,
    },
    result,
  };
}
```

相比直接 `writeContract`（仅执行 `eth_estimateGas`），simulate 的三步预检让交易失败率降低约 90%（基于 Paradigm 团队的数据）。对于 DeFi 场景（swap、借贷），每笔失败的交易平均浪费 $2-20 的 Gas——simulate 的额外一次 `eth_call` 成本为 0。

### 多 RPC fallback 的延迟排名算法

viem 的 `fallback([...], { rank })` 实现了类似 CDN 的智能路由：

```
每 rank.interval （默认 60 秒）:
  1. 向每个 transport 发 ping RPC（eth_chainId）
  2. 记录延迟列表
  3. 按延迟排序，将最快的前 N 个 transport 标记为 "活跃"
  4. 请求优先路由到活跃 transport
  
连续失败处理:
  若一个 transport 连续失败 retryCount 次（默认 3）→ 标记为 "降级"
  降级后在下一个 rank 周期重新参与排名
```

这比简单的 `Promise.race` 优雅——Promise.race 可能选择最快的"失败"（最快返回错误），而 viem 的排名算法持续跟踪延迟和成功率。

## 面试痛点与核心逻辑

### Q1: 为什么 wagmi v2 要强制绑定 viem？这对 ethers 用户意味着什么？

**核心逻辑**：wagmi v2 的架构从 ethers v5 切换到 viem v2，因为：(1) viem 的函数式设计（纯函数 + tree-shaking）比 ethers 的类实例更适合 React hooks——viem 的 `readContract` 返回纯数据，不需要管理 provider 实例的生命周期；(2) TypeScript 类型推断：viem 的 `as const` ABI + 条件类型让函数参数自动补全/校验，ethers 需要额外 TypeChain；(3) Bundle 大小：viem ~35KB vs ethers v6 ~180KB。对用户意味着：用 wagmi = 用 viem，不需要额外学 ethers。

### Q2: viem 的 `simulateContract` 和直接 `writeContract` 有什么区别？

**核心逻辑**：`simulateContract` 在本地执行交易（eth_call），返回 (1) 预计 Gas，(2) 执行结果/错误原因，(3) 生成 `writeContract` 所需的 `request` 对象。这相当于免费的状态预检。直接 `writeContract` 不模拟——gas 估算通过 `eth_estimateGas`（也可能失败）。viem 推荐先用 `simulateContract` 确保交易不会 revert，再用返回的 `request` 执行。

### Q3: viem 的 "Actions" 和 "Transports" 架构解决了什么问题？

**核心逻辑**：Actions（如 `getBalance`、`sendTransaction`）是纯函数，接收 client 和参数，返回结果。Transports（如 `http()`、`webSocket()`、`fallback()`）是通信层的抽象——你可以无痛从 HTTP 切换到 WebSocket 或 fallback。这种分层让测试更简单：测试时注入 `custom({ request: mockRequest })` transport，完全不需要 mock network。ethers 的 provider 继承体系不支持这种可插拔的 transport。

### Q4: 多 RPC fallback（故障转移）在 viem 中如何实现？

**核心逻辑**：用 `fallback` transport：

```ts
const client = createPublicClient({
  transport: fallback([
    http("https://main-rpc.com"),
    http("https://backup-rpc.com"),
  ], { rank: { interval: 60_000 } }),
});
// rank 选项根据延迟自动排序，interval 每 60 秒重新排名
```

ethers 需要手动 `Promise.race` 或第三方 fallback provider。viem 的 `fallback` 内置了故障检测（连续失败 N 次降级）、自动恢复（恢复后重新启用）、延迟排名。

### Q5: 渐进式迁移策略——老项目如何从 ethers 迁移到 viem？

**核心逻辑**：不需要全量重写。(1) 第一步：新功能用 viem，老功能继续用 ethers——两者引用同一个 `window.ethereum` 无冲突；(2) 第二步：将 provider 层替换为 viem，用 adapter 包装 ethers contract（`new ethers.Contract(address, abi, { from: account.address })` 的 runner 替换为 viem 的 signer）；(3) 第三步：逐步替换合约交互——先替换读操作（简单），再替换写操作；(4) 最后一步：移除 ethers 依赖，清理 `node_modules`。

## 参考资料

- [viem Documentation](https://viem.sh/) — viem 官方文档（TypeScript 以太坊交互库）
- [ethers.js Documentation](https://docs.ethers.org/) — ethers.js 官方文档（v6）
- [viem Migration Guide (from ethers)](https://viem.sh/docs/ethers-migration) — 从 ethers 迁移到 viem 的官方指南
- [viem Transport and Clients](https://viem.sh/docs/clients/intro) — Public/Wallet/Test Client 与 Transport 说明
- [viem Actions Reference](https://viem.sh/docs/actions/public/introduction) — 所有 Public/Wallet Actions API 参考
- [viem ABI and Contract Reference](https://viem.sh/docs/contract/getContract) — ABI 类型推断与 Contract 实例
- [ethers.js v6 Cookbook](https://docs.ethers.org/v6/cookbook/) — ethers v6 常用场景代码示例
