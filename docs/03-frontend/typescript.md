# TypeScript 进阶在 Web3 中的应用：泛型、类型体操、类型推导、zod 验证

## 背景与痛点

Web3 前端开发是 TypeScript 的"硬核战场"——面对的不只是 UI 类型，还有：

- **ABI 类型黑洞**：合约函数的参数、返回值在未处理 ABI 时全是 `any`，类型安全性为零
- **大数的精度陷阱**：Solidity 的 `uint256` 比 JS 的 `number` 大得多（2^256 vs 2^53），直接 `parseInt` 会精度丢失
- **链 ID、地址格式的校验**：`0x1234` 可能是有效的 40-char hex 地址，也可能是错误的 38-char 字符串——需要类型层面区分
- **多链配置的复用**：从 Ethereum 到 Arbitrum 到 Base，链配置结构相似但字段不同——泛型和模板字面量类型可以大量复用

TypeScript 进阶技巧在 Web3 中不是"花活"——wagmi v2、viem v2、ethers v6 的复杂泛型签名就是最好的证明。理解 `const` 类型参数、模板字面量类型、条件类型和 `satisfies` 是对这些库进行二次封装的前提。

## 核心模块

### 1. 品牌类型（Branded Types）——地址和链 ID 的类型安全

```typescript
// 品牌类型：在基础类型上附加编译时标签
declare const AddressBrand: unique symbol;
type Address = `0x${string}` & { [AddressBrand]: true };

declare const ChainIdBrand: unique symbol;
type ChainId = number & { [ChainIdBrand]: true };

// 类型保护：运行时校验
function asAddress(value: string): Address {
  if (!/^0x[a-fA-F0-9]{40}$/.test(value)) {
    throw new Error(`Invalid address: ${value}`);
  }
  return value as Address;
}

// 使用：编译时装类型错误
function getBalance(address: Address, chainId: ChainId) {
  // ...
}

const addr = asAddress("0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045");
getBalance(addr, 1 as ChainId);
// getBalance("not-an-address", 1); // ❌ 编译错误
```

### 2. 从 ABI 推导类型（Type Inference from ABI）

```typescript
import { Abi, AbiFunction, ExtractAbiFunction } from "abitype";

// 定义 ABI（const 断言保留字面量类型）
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
] as const satisfies Abi;  // ✅ satisfies 验证 ABI 结构正确

// 自动推导函数参数类型
type TransferArgs = ExtractAbiFunction<typeof erc20Abi, "transfer">["inputs"];
// → [{ name: "to"; type: "address" }, { name: "amount"; type: "uint256" }]

// 配合 viem 实现完整类型安全
import { createPublicClient, http } from "viem";

const client = createPublicClient({
  transport: http(),
});

const balance = await client.readContract({
  address: "0x...",
  abi: erc20Abi,
  functionName: "balanceOf",
  args: ["0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045"],
});
// balance 自动推导为 bigint ✅
```

### 3. 泛型工具——多链配置复用

```typescript
// 泛型链配置
interface ChainConfig<T extends number = number> {
  id: T;
  name: string;
  rpcUrls: {
    default: { http: string[] };
    public: { http: string[] };
  };
  nativeCurrency: {
    name: string;
    symbol: string;
    decimals: number;
  };
  blockExplorers?: {
    default: { name: string; url: string };
  };
}

// 具体链类型
type Ethereum = ChainConfig<1>;
type Optimism = ChainConfig<10>;
type Arbitrum = ChainConfig<42161>;

// 条件类型：根据链类型选择不同的 RPC URL 格式
type RpcUrl<C extends ChainConfig> =
  C extends ChainConfig<1>   ? `https://eth-mainnet.${string}.io/v2/${string}` :
  C extends ChainConfig<10>  ? `https://opt-mainnet.${string}.io/v2/${string}` :
  string;

// 使用
type EthRpc = RpcUrl<Ethereum>;  // "https://eth-mainnet.*.io/v2/*"
```

### 4. Zod 运行时验证——跨信任边界的类型安全

```typescript
import { z } from "zod";

// 合约事件 schema
const TransferEventSchema = z.object({
  address: z.string().regex(/^0x[a-fA-F0-9]{40}$/),
  blockNumber: z.bigint(),
  transactionHash: z.string().regex(/^0x[a-fA-F0-9]{64}$/),
  args: z.object({
    from: z.string().regex(/^0x[a-fA-F0-9]{40}$/),
    to: z.string().regex(/^0x[a-fA-F0-9]{40}$/),
    value: z.bigint(),
  }),
});

// 类型可从 schema 推导：类型即真理源（Single Source of Truth）
type TransferEvent = z.infer<typeof TransferEventSchema>;

async function fetchRecentTransfers(): Promise<TransferEvent[]> {
  const response = await fetch("https://api.covalent.com/...");
  const raw = await response.json();

  // 运行时验证外部数据
  const result = z.array(TransferEventSchema).safeParse(raw.data.items);
  if (!result.success) {
    console.error("Validation error:", result.error.issues);
    return [];
  }
  return result.data; // ✅ 完全类型安全
}
```

### 5. 模板字面量类型——链 ID 和函数签名

```typescript
// wagmi 中使用模板字面量类型处理函数签名
type FunctionSignature<T extends string> =
  T extends `${infer Name}(${infer Args})` ? { name: Name; args: Args } : never;

type Test1 = FunctionSignature<"transfer(address,uint256)">;
// → { name: "transfer"; args: "address,uint256" }

// 实用工具：提取 ABI 函数返回值类型
type FunctionReturnType<
  TAbi extends readonly unknown[],
  TFuncName extends string
> = ExtractAbiFunction<TAbi, TFuncName> extends { outputs: infer O }
  ? O extends readonly [{ type: infer R }]
    ? R extends "uint256" ? bigint
    : R extends "address" ? `0x${string}`
    : R extends "bool" ? boolean
    : never
  : never
: never;

// 链 ID 的 exhaustiveness check
type SupportedChains = 1 | 10 | 137 | 42161;

function getExplorerUrl(chainId: SupportedChains): string {
  switch (chainId) {
    case 1:    return "https://etherscan.io";
    case 10:   return "https://optimistic.etherscan.io";
    case 137:  return "https://polygonscan.com";
    case 42161: return "https://arbiscan.io";
  }
}
// 如果添加新的 SupportedChains 值但没有 case，TS 会报错 ✅
```

## 核心原理

### TypeScript 类型体操在 Web3 中的数学基础：条件类型与递归推导

wagmi/viem 的类型系统核心是**从 ABI 推导完整类型**，这依赖 TypeScript 的条件类型（conditional type）和递归类型（recursive type）：

```typescript
// 核心类型工具（简化自 viem 的 abitype）
type ExtractAbiFunction<
  TAbi extends Abi,
  TName extends string
> = TAbi extends (infer Item)[]
  ? Item extends { name: TName; type: "function" }
    ? Item
    : never
  : never;

// 递归展开：tuple → 原始类型
type AbiParametersToPrimitiveTypes<T extends readonly unknown[]> =
  T extends readonly [infer Head, ...infer Tail]
    ? Head extends { type: infer Type }
      ? Type extends "uint256" ? [bigint, ...AbiParametersToPrimitiveTypes<Tail>]
      : Type extends "address" ? [`0x${string}`, ...AbiParametersToPrimitiveTypes<Tail>]
      : Type extends "bool"   ? [boolean, ...AbiParametersToPrimitiveTypes<Tail>]
      : [unknown, ...AbiParametersToPrimitiveTypes<Tail>]
      : []
    : [];
```

这些类型工具在编译时展开，不产生 JS 运行时开销——`bigint` 的检查是纯粹的编译时安全网。这就是为什么 viem 的 `readContract` 可以根据 ABI 自动推导出 `balance` 是 `bigint` 而非 `number` 或 `string`。

### `as const satisfies` 的语义区别与 ABI 精度

```mermaid
graph TD
    subgraph Wrong["❌ as Abi (类型断言)"]
        W1["const abi = [...] as Abi"]
        W2["'transfer' 字面量<br/>被加宽为 string"]
        W3["functionName 参数<br/>失去自动补全"]
        W1 --> W2 --> W3
    end
    
    subgraph Better["⚠️ as const + as Abi"]
        B1["const abi = [...] as const"]
        B2["保留 'transfer' 字面量"]
        B3["但 TypeScript 不做<br/>结构验证!"]
        B1 --> B2 --> B3
    end
    
    subgraph Best["✅ as const satisfies Abi"]
        C1["const abi = [...] as const satisfies Abi"]
        C2["保留 'transfer' 字面量类型"]
        C3["编译时验证结构<br/>符合 Abi 接口"]
        C1 --> C2 --> C3
    end
    
    style Wrong fill:#f87171,color:#000
    style Better fill:#fbbf24,color:#000
    style Best fill:#4ade80,color:#000
```

`satisfies` 的独特之处：它**验证兼容性但不改变类型**——表达式 `x satisfies T` 的类型仍然是 `x` 的推断类型（保留字面量），而非 `T`（宽泛类型）。这是 TypeScript 4.9 引入的运算符，在 wagmi/viem 的类型安全中扮演关键角色。

### bigint 与 JSON 序列化的鸿沟

`bigint` 是 Web3 前端最大的类型痛点之一——它不能通过 `JSON.stringify` 序列化：

```typescript
JSON.stringify({ value: 1000000000000000000n });
// → TypeError: Do not know how to serialize a BigInt
```

viem 的解决方案是自定义序列化器：

```typescript
// 自定义 JSON.stringify replacer
function replacer(key: string, value: unknown) {
  if (typeof value === "bigint") return value.toString();
  return value;
}

// Next.js Server Component 的 RSC Payload 中
// React 已将 BigInt 支持纳入实验性序列化
```

与 ethers v5 的 `BigNumber.toString()` 不同，`bigint` 的不可序列化是语言层面的——这迫使所有 `bigint` 值在跨边界传输（API 响应、localStorage、Server Component Props）时都要手动转换为字符串。

## 面试痛点与核心逻辑

### 🔥🔥🔥🔥🔥 Q1: `as const satisfies Abi` 和 `as Abi` 的区别？

**核心逻辑**：`as Abi` 是类型断言（casting），TS 信任程序员——ABI 中的 `'function'` 字面量会被加宽为 `string`，丢失了精确的字面量类型。`as const satisfies Abi` 结合了 `as const`（保留字面量类型）和 `satisfies`（编译时验证结构符合 Abi 类型但不改变类型推导）。结果：ABI 精确到函数名字面量，viem 的 `functionName` 参数可以自动补全。

### 🔥🔥🔥🔥 Q2: `bigint` 在 TypeScript 4.7+ 和 Web3 中的最佳实践？

**核心逻辑**：viem v2 和 ethers v6 统一使用 `bigint`（而非 `BigNumber` 或 `ethers.BigNumber`）。TS 4.7+ 原生支持 `bigint`。关键约束：(1) `bigint` 不能通过 JSON 序列化——需要用 `toString()` 传输；(2) 尾递归运算使用 `n` 字面量：`1000000000000000000n`；(3) `Math` 方法不适用于 bigint——需要手动实现 `max`、`min`；(4) React 的 `useState<bigint>` 没有问题但不是 prop 安全——React DevTools 以字符串显示。

### 🔥🔥🔥🔥 Q3: 什么是"类型体操"在 wagmi/viem 源码中的体现？

**核心逻辑**：wagmi v2 的 `useWriteContract` 返回的 `writeContract` 函数接受泛型参数——`functionName` 必须是 ABI 中存在的函数名，`args` 的类型由 `functionName` 和 ABI 联合推导。这是通过 TypeScript 的条件类型 + infer + 重载实现的类型体操。理解 `ExtractAbiFunction`、`AbiParametersToPrimitiveTypes` 等工具类型是看懂 wagmi/viem 类型签名的基础。

### 🔥🔥🔥 Q4: Zod vs Yup vs io-ts 在 Web3 中的选择？

**核心逻辑**：Zod 是当前主流选择——viem 内部也使用 zod 验证 RPC 返回值。Zod 的 `.safeParse()` 返回 discriminated union（`{success: true, data}` | `{success: false, error}`），适合处理外部 RPC/API 的不确定数据。`z.infer<typeof schema>` 从 schema 推导 TypeScript 类型保证"真理源"只有一个。Yup 的异步验证更适合表单场景，io-ts 的函数式风格与 React 生态兼容性较差。

### 🔥🔥🔥 Q5: `declare` 和 `.d.ts` 文件在 Web3 项目中的作用？

**核心逻辑**：(1) 声明全局 `window.ethereum` 类型（避免到处 `(window as any).ethereum`）；(2) 声明 EIP-6963 的 `EIP6963ProviderDetail` 接口；(3) 为缺少类型的 web3 库（如 `@openzeppelin/merkle-tree`）写 ambient declaration；(4) SVG/PNG 等静态资源的模块声明（`declare module "*.svg"`）。`.d.ts` 文件不产生 JS 输出，仅为编译时类型信息。

## 参考资料

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/) — TypeScript 官方手册
- [TypeScript `satisfies` Operator (v4.9)](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html) — `satisfies` 操作符详细说明
- [viem TypeScript Guide](https://viem.sh/docs/typescript) — viem 库的 TypeScript 类型系统使用指南
- [ethers.js v6 Migration Guide](https://docs.ethers.org/v6/migrating/) — ethers v5 到 v6 迁移（bigint 替换 BigNumber）
- [TypeScript `const` Assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html) — `as const` 断言详解
- [MDN: BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) — JavaScript BigInt 原生类型文档
- [TypeScript Blog](https://devblogs.microsoft.com/typescript/) — TypeScript 最新版本功能介绍
