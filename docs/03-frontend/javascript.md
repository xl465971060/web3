# JavaScript 语言基础：面向 Web3 前端开发

## 背景与痛点

JavaScript 诞生于 1995 年，Brendan Eich 仅用 10 天创造的语言，如今已成为地球上使用最广泛的编程语言。在 Web3 前端开发中，JavaScript（以及 TypeScript）是连接用户与区块链的**唯一桥梁**——浏览器里没有 Solidity 运行时，没有 Rust 虚拟机，只有 JS 引擎。这意味着：

- **链上数据的精度挑战**：以太坊的 `uint256`（2^256 - 1）远超 JavaScript `number` 的安全整数范围（2^53 - 1），`BigInt` 的引入对 Web3 前端不是"新特性"而是"生存必需"
- **异步模型的复杂度**：钱包连接需要用户确认（异步）、交易发送需要等待打包（异步）、事件监听跨越区块（异步）——理解 Event Loop 和 Promise 不是加分项而是基本功
- **模块化困境**：`require` vs `import`，CommonJS 包在浏览器中的兼容性，ESM 在 Node.js 中的推进——wagmi、viem、ethers 的包管理正是这些矛盾的缩影
- **this 绑定的陷阱**：React 类组件中的事件处理、钱包事件的回调、合约事件的 listener——JavaScript 的动态 `this` 是最常见的"莫名其妙的 bug"来源

本文按照**背景 → 模块 → 原理 → 面试**的结构，覆盖 JavaScript 核心语法、异步编程、模块系统、ES6+ 特性，以及它们在 Web3 前端中的实际应用。

## 学习路线图

```mermaid
graph TD
    A["变量与作用域<br/>var/let/const"] --> B["函数与高阶函数<br/>闭包、this"]
    B --> C["异步编程<br/>Callback → Promise → async/await"]
    C --> D["模块系统<br/>CJS vs ESM"]
    D --> E["ES6+ 特性<br/>解构、展开、可选链、BigInt"]
    E --> F["原型与类<br/>原型链、继承"]
    F --> G["核心原理<br/>Event Loop、引擎执行模型"]
    
    A --> A1["TDZ 暂存死区"]
    A --> A2["作用域链"]
    B --> B1["箭头函数 this"]
    B --> B2["闭包原理"]
    C --> C1["宏任务 / 微任务"]
    C --> C2["Event Loop 时序"]
    D --> D1["CJS 运行时"]
    D --> D2["ESM 静态分析"]
    E --> E1["可选链 ?."]
    E --> E2["BigInt 精度"]
    
    style A fill:#7c3aed,color:#fff
    style C fill:#f59e0b,color:#000
    style G fill:#4ade80,color:#000
```

> 学习路线：变量作用域 → 函数/闭包 → 异步编程（Callback → Promise → async/await）→ 模块系统 → ES6+ 特性 → 原型与类 → 核心原理（Event Loop + 引擎执行模型）。Web3 前端中的钱包交互、交易追踪、事件监听全部依赖异步模型。

## 核心模块

### 1. 变量与作用域 — var、let、const 的三国演义

```javascript
// ── var：函数作用域，变量提升，可重复声明 ──
function varExample() {
  console.log(a); // undefined（变量提升——声明提升但赋值不提升）
  var a = 10;
  if (true) {
    var a = 20; // 同一个变量！var 无视块级作用域
  }
  console.log(a); // 20
}

// ── let：块级作用域，有 TDZ，不可重复声明 ──
function letExample() {
  // console.log(b); // ❌ ReferenceError: Cannot access 'b' before initialization
  let b = 10;
  if (true) {
    let b = 20; // 块内独立变量
    console.log(b); // 20
  }
  console.log(b); // 10（块外的 b 未被影响）
}

// ── const：块级作用域，有 TDZ，不可重新赋值 ──
const CHAIN_ID = 1;
// CHAIN_ID = 137; // ❌ TypeError: Assignment to constant variable

// ⚠️ const 的"常量"陷阱：引用类型的内容可以修改
const WALLETS = ["MetaMask", "Rainbow"];
WALLETS.push("Trust Wallet"); // ✅ 可以！const 保护的是引用，不是内容
console.log(WALLETS); // ["MetaMask", "Rainbow", "Trust Wallet"]
```

#### TDZ（Temporal Dead Zone，暂存死区）

```javascript
// TDZ：从块开始到变量声明之间的区域
{
  // ─────── TDZ 开始 ───────
  // console.log(x); // ❌ ReferenceError
  // console.log(y); // ❌ ReferenceError
  // ─────── TDZ 结束 ───────
  let x = 1;
  const y = 2;
}

// 对比：var 没有 TDZ（变量提升为 undefined）
{
  console.log(z); // undefined —— var 提升但未初始化
  var z = 3;
}

// Web3 典型 Bug：在 async 回调中访问尚未声明的变量
async function fetchBalance() {
  // console.log(balance); // ❌ TDZ —— balance 声明在下面
  const balance = await provider.getBalance(address);
  return balance;
}
```

#### 作用域链与闭包

```javascript
// 作用域链：从内向外查找变量
const globalRPC = "https://eth.llamarpc.com"; // 全局作用域

function createProvider(chainId) { // chainId：函数作用域
  const apiKey = "xxx"; // 函数作用域

  return function getBalance(address) { // address：内部函数作用域
    // 可以从内向外访问：address → apiKey/chainId → globalRPC
    console.log(`Calling ${globalRPC} for chain ${chainId}`);
    // 即使 createProvider 执行完毕，getBalance 仍然持有 apiKey/chainId 的引用 —— 这就是闭包
  };
}

// 闭包：函数 + 其外部变量的引用 = 闭包
function createCounter() {
  let count = 0; // 私有状态——外部无法直接访问
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count,
  };
}
const counter = createCounter();
console.log(counter.getCount()); // 0
counter.increment();
console.log(counter.getCount()); // 1
// 闭包实现了"私有变量"——JavaScript 模块模式的基础

// ⚠️ 闭包经典陷阱：循环中的 var
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 3, 3, 3 —— 都引用同一个 i
}
// 修复 1：用 let（块级作用域）
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 0, 1, 2
}
// 修复 2：立即执行函数（IIFE）创建新作用域
for (var i = 0; i < 3; i++) {
  (function (j) {
    setTimeout(() => console.log(j), 100); // 0, 1, 2
  })(i);
}
```

### 2. 异步编程 — 从 Callback 到 async/await 的演进

JavaScript 是**单线程**语言——同一时间只能执行一段代码。但 Web3 应用充满异步操作：钱包连接等待用户确认、交易广播等待矿工打包、事件监听跨越多个区块。理解异步编程的演进是 Web3 前端的核心能力。

```javascript
// ── 阶段 1：Callback Hell（回调地狱）──
connectWallet(function (error, accounts) {
  if (error) return console.error(error);
  sendTransaction(accounts[0], tx, function (error, txHash) {
    if (error) return console.error(error);
    waitForReceipt(txHash, function (error, receipt) {
      if (error) return console.error(error);
      console.log("Confirmed!", receipt.blockNumber);
    });
  });
});
// 问题：深层嵌套 → 难以维护 → 错误处理分散 → 无法用 try/catch

// ── 阶段 2：Promise 链式调用 ──
connectWallet()
  .then(accounts => sendTransaction(accounts[0], tx))
  .then(txHash => waitForReceipt(txHash))
  .then(receipt => console.log("Confirmed!", receipt.blockNumber))
  .catch(error => console.error("Failed:", error));
// 优势：扁平化 → 统一的错误处理 → 可以组合（Promise.all / Promise.race）

// ── 阶段 3：async/await 同步风格 ──
async function executeTrade() {
  try {
    const accounts = await connectWallet();
    const txHash = await sendTransaction(accounts[0], tx);
    const receipt = await waitForReceipt(txHash);
    console.log("Confirmed at block", receipt.blockNumber);
    return receipt;
  } catch (error) {
    console.error("Trade failed:", error);
    // 可以根据错误类型执行不同策略
    if (error.code === "INSUFFICIENT_FUNDS") {
      // 提示用户充值
    }
  }
}
// 优势：像同步代码一样写异步 → try/catch 错误处理 → 线性流程易读
```

#### Promise 详解

```javascript
// 构建一个 Promise
const waitForBlock = (targetBlock) =>
  new Promise((resolve, reject) => {
    const check = async () => {
      const currentBlock = await provider.getBlockNumber();
      if (currentBlock >= targetBlock) {
        resolve(currentBlock); // 成功
      } else {
        setTimeout(check, 1000); // 继续等待
      }
    };
    check();
  });

// Promise 的三个状态：pending → fulfilled / rejected（不可逆）
// Promise.all：全部成功才成功，一个失败全失败
const [balETH, balUSDC, balDAI] = await Promise.all([
  getBalance(tokenETH),
  getBalance(tokenUSDC),
  getBalance(tokenDAI),
]);

// Promise.allSettled：不管成败，全部执行完
const results = await Promise.allSettled([
  getBalance("0xInvalid..."), // 会失败
  getBalance(tokenETH),       // 会成功
]);
// results[0].status === "rejected", results[1].status === "fulfilled"
// 适合：批量查询多链余额，个别链挂了不影响整体

// Promise.race：第一个完成（不管成败）
const balance = await Promise.race([
  getBalanceFromRPC1(address),
  getBalanceFromRPC2(address),
  // 返回最快的那个 RPC 结果
]);

// Promise.any：第一个成功，全失败才 reject
const balance = await Promise.any([
  getBalanceFromRPC1(address),
  getBalanceFromRPC2(address),
]);
```

#### Event Loop 原理

```mermaid
sequenceDiagram
    participant CS as 调用栈<br/>(Call Stack)
    participant WAs as Web APIs<br/>(定时器/网络/IO)
    participant TQ as 任务队列<br/>(Task Queue)
    participant MQ as 微任务队列<br/>(Microtask Queue)
    participant EL as Event Loop

    CS->>WAs: setTimeout(fn, 0)
    Note over CS: 继续执行同步代码
    CS->>MQ: Promise.resolve().then(fn)
    Note over CS: 调用栈清空
    EL->>MQ: 检查微任务队列
    MQ->>CS: 执行所有微任务(fn)
    Note over WAs: 定时器到期
    WAs->>TQ: 回调入宏任务队列
    EL->>MQ: 再次检查微任务（空）
    EL->>TQ: 取出一个宏任务
    TQ->>CS: 执行 setTimeout(fn)
```

> Event Loop 执行顺序：调用栈清空 → 清空微任务队列（Promise.then、queueMicrotask、MutationObserver）→ 取一个宏任务（setTimeout、setInterval、I/O）→ 重复。**关键规则：每个宏任务执行完后，必须清空微任务队列才能执行下一个宏任务。**

```javascript
// 经典面试题——你能说出打印顺序吗？
console.log("1");                          // 同步，立即执行

setTimeout(() => console.log("2"), 0);     // 宏任务（Task）

Promise.resolve()
  .then(() => console.log("3"))            // 微任务（Microtask）
  .then(() => console.log("4"));           // 微任务

console.log("5");                          // 同步

// 输出顺序：1 → 5 → 3 → 4 → 2
// 解释：同步代码先执行完 → 清空微任务队列（3、4）→ 取一个宏任务（2）

// ── 宏任务 vs 微任务对照表 ──
// 宏任务（Macrotask）：setTimeout、setInterval、setImmediate(Node)、I/O、UI rendering
// 微任务（Microtask）：Promise.then/catch/finally、queueMicrotask、MutationObserver、process.nextTick(Node)

// Web3 实践：确保状态更新在下一帧渲染前完成
async function updateBalances() {
  const balances = await fetchAllBalances();
  // queueMicrotask 确保 React 的批量更新在宏任务之前执行
  queueMicrotask(() => {
    setBalances(balances); // 状态更新
  });
}
```

### 3. 模块系统 — CJS vs ESM

Web3 前端项目的 `package.json` 几乎都要面对模块系统的选择。理解 CommonJS 和 ES Modules 的区别对调试打包问题至关重要。

```javascript
// ━━ CommonJS（CJS）━━
// 运行时加载，同步，值的拷贝
// package.json: { "type": "commonjs" } 或不声明 type

// 导出：module.exports
// utils.js
const INFURA_KEY = "abc123";
function getProvider(chainId) {
  return `https://mainnet.infura.io/v3/${INFURA_KEY}`;
}
module.exports = { getProvider, INFURA_KEY };

// 导入：require()
const { getProvider } = require("./utils");
// 动态导入：可以在条件分支中
if (process.env.NODE_ENV === "test") {
  const mockProvider = require("./mocks/provider");
}

// ━━ ES Modules（ESM）━━
// 编译时静态分析，异步，值的引用（live binding）
// package.json: { "type": "module" } 或 .mjs 扩展名

// 导出：export
// utils.mjs
const INFURA_KEY = "abc123";
export function getProvider(chainId) {
  return `https://mainnet.infura.io/v3/${INFURA_KEY}`;
}
export const CHAINS = { ETH: 1, POLYGON: 137 };

// 导入：import（静态，必须顶层）
import { getProvider, CHAINS } from "./utils.mjs";
// import 会被提升（hoisted），不能放在 if/函数 里
// 动态 import() 可以在任何地方使用（返回 Promise）
const { getProvider: gp } = await import("./utils.mjs");

// ━━ Web3 中的模块使用 ━━

// 1. ethers v5：CJS 导出，支持 require 和默认 import
const { ethers } = require("ethers");  // CJS 风格
import { ethers } from "ethers";        // ESM 风格也可以
const ethers = require("ethers").ethers;

// 2. viem：纯 ESM，tree-shaking 友好
import { createPublicClient, http } from "viem";
// ❌ const { createPublicClient } = require("viem"); // 可能报错

// 3. wagmi：纯 ESM，依赖 viem
import { useAccount, useConnect } from "wagmi";

// 4. Next.js 的混合使用
// pages/_app.tsx (CJS 风格的页面路由)
// app/layout.tsx  (ESM 风格的应用路由，默认 Server Components)
```

#### CJS vs ESM 核心差异表

| 特性 | CommonJS (CJS) | ES Modules (ESM) |
|------|---------------|-------------------|
| 加载时机 | 运行时（动态） | 编译时（静态分析） |
| 加载方式 | 同步（`require`） | 异步（`import`） |
| 导出内容 | 值的**拷贝** | 值的**引用**（live binding） |
| Tree Shaking | ❌ 不可能 | ✅ 可能（静态分析） |
| 顶层 await | ❌ 不支持 | ✅ 支持 |
| 循环依赖 | 可能拿到不完整对象 | 可能报错或拿到 TDZ |
| Node.js 支持 | 默认（`.js` / `.cjs`） | `.mjs` 或 `"type": "module"` |
| 浏览器支持 | ❌ 需要打包工具 | ✅ 原生支持 `<script type="module">` |

```javascript
// Live binding（ESM 独有特性）
// counter.mjs
export let count = 0;
export function increment() { count++; }

// main.mjs
import { count, increment } from "./counter.mjs";
console.log(count); // 0
increment();
console.log(count); // 1 —— ESM 是 live binding，实时反映最新值

// CJS 是值的拷贝：require 时复制一份，不会随模块内部变化而更新
```

### 4. ES6+ 关键特性（Web3 视角）

#### 解构赋值（Destructuring）

```javascript
// 对象解构
const tx = { from: "0xAlice", to: "0xBob", value: 1000000000000000000n, gas: 21000n };
const { from, to, value } = tx;
console.log(from); // "0xAlice"

// 解构 + 重命名 + 默认值
const { from: sender, to: recipient, nonce = 0 } = tx;
// sender = "0xAlice", nonce = 0（tx 中没有 nonce，使用默认值）

// 数组解构：从合约返回多值
const [success, data] = await contract.callStatic.multicall(calls);

// 深层解构
const receipt = {
  transactionHash: "0x...",
  logs: [{ address: "0xUSDC", topics: ["Transfer"] }],
};
const { logs: [{ address: logAddress }] } = receipt;
console.log(logAddress); // "0xUSDC"
```

#### 展开运算符（Spread）与剩余参数（Rest）

```javascript
// 展开：对象合并（不可变更新——React 状态管理的核心）
const tx = { to: "0xBob", value: 100n };
const signedTx = { ...tx, from: "0xAlice", signature: "0x..." };
// signedTx = { to: "0xBob", value: 100n, from: "0xAlice", signature: "0x..." }

// 数组展开
const ethTokens = ["ETH", "WETH"];
const stablecoins = ["USDC", "USDT", "DAI"];
const allTokens = [...ethTokens, ...stablecoins];
// ["ETH", "WETH", "USDC", "USDT", "DAI"]

// 剩余参数：收集不确定数量的参数
function estimateGas(...calls: ContractCall[]) {
  // calls 收集所有参数为数组
  return calls.map(call => provider.estimateGas(call));
}
estimateGas(approveCall, transferCall, stakeCall);

// 配合解构：提取已知 + 收集剩余
const { signature, r, s, v, ...rest } = signedTx;
// rest = { from, to, value, ... } —— 除签名字段外的所有字段
```

#### 模板字符串（Template Literals）

```javascript
const address = "0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045";
const explorer = "etherscan.io";

// 字符串拼接 vs 模板字符串
const url1 = "https://" + explorer + "/address/" + address; // 传统方式
const url2 = `https://${explorer}/address/${address}`;      // 模板字符串

// 多行字符串
const abiJson = `[
  {
    "name": "transfer",
    "type": "function",
    "inputs": [
      { "name": "to", "type": "address" },
      { "name": "amount", "type": "uint256" }
    ]
  }
]`;

// 标签模板（Tagged Template）：函数处理模板字符串
function sql(strings, ...values) {
  // strings: ["SELECT * FROM ", " WHERE address = '", "'"]
  // values:  ["transactions", address]
  // 可以用于 SQL 注入防护、GraphQL 查询构建
}
const query = sql`SELECT * FROM ${table} WHERE address = '${address}'`;
```

#### 可选链（Optional Chaining `?.`）与空值合并（Nullish Coalescing `??`）

```javascript
// 可选链：安全访问深层嵌套属性
// 传统方式
const balance = wallet && wallet.account && wallet.account.balance;

// 可选链——任一环节为 null/undefined 则短路返回 undefined
const balance = wallet?.account?.balance;

// Web3 实际场景：钱包可能未连接
function WalletBalance() {
  // window.ethereum 可能不存在（用户未安装钱包）
  const chainId = window?.ethereum?.chainId;
  // 如果 window.ethereum 是 undefined，整个表达式返回 undefined，不会报错
  return <div>Chain: {chainId ?? "Not connected"}</div>;
}

// 可选链 + 方法调用
const result = contract?.callStatic?.balanceOf?.(address);
// 如果 contract、callStatic 或 balanceOf 任一为 null/undefined，安全返回 undefined

// ── 空值合并（??）vs 逻辑或（||）──
const value1 = 0 || 100;    // 100（0 是 falsy，被跳过）
const value2 = 0 ?? 100;    // 0（0 不是 null/undefined，保留原值）

const fee1 = "" || "0.01";  // "0.01"（空字符串是 falsy）
const fee2 = "" ?? "0.01";  // ""（空字符串不是 null/undefined）

// ?? 只认 null 和 undefined，|| 认所有 falsy 值（0, "", false, NaN, null, undefined）
// ⚠️ Web3 场景：gas 可能为 0 是合法的！
const gasLimit = tx.gasLimit ?? DEFAULT_GAS; // gasLimit=0 是合法值，不应该被 || 覆盖
```

#### BigInt — Web3 的精度基石

```javascript
// BigInt 是 ES2020 引入的原生大整数类型
// 以太坊 uint256 范围：0 ~ 2^256-1 ≈ 1.15 × 10^77
// JavaScript Number 安全范围：±2^53-1 ≈ ±9 × 10^15
// Number 连 1 ETH（10^18 wei）的精度都hold不住！

// 创建 BigInt
const wei1 = 1000000000000000000n;        // n 后缀字面量
const wei2 = BigInt("1000000000000000000"); // 字符串构造（推荐——避免 Number 精度丢失）
const wei3 = BigInt(1e18);                 // ❌ 危险！Number 精度丢失后再转 BigInt

// 运算
const total = wei1 * 2n;       // 算术运算
const half = wei1 / 2n;        // 整数除法（自动截断）
// Math.max(wei1, wei2);       // ❌ Math 不支持 BigInt
// JSON.stringify({ wei: 1n }); // ❌ BigInt 不能 JSON 序列化

// viem 中的 BigInt
import { parseEther, formatEther } from "viem";
const wei = parseEther("1.5");   // 1500000000000000000n
const eth = formatEther(wei);     // "1.5"

// BigInt 序列化方案（发送到 API / 存入 localStorage）
function bigintReplacer(key, value) {
  if (typeof value === "bigint") return value.toString();
  return value;
}
JSON.stringify({ balance: 1n }, bigintReplacer); // '{"balance":"1"}'
```

### 5. 原型链与 this 绑定

#### 原型继承原理

```javascript
// JavaScript 的继承基于原型链（Prototype Chain）
// 每个对象都有 __proto__（隐式原型），指向其构造函数的 prototype（显式原型）

// 构造函数
function ERC20Token(name, symbol) {
  this.name = name;
  this.symbol = symbol;
}

// 在 prototype 上定义方法——所有实例共享同一份
ERC20Token.prototype.transfer = function (to, amount) {
  console.log(`${this.symbol}: transfer ${amount} to ${to}`);
};

const usdc = new ERC20Token("USD Coin", "USDC");
const dai = new ERC20Token("Dai Stablecoin", "DAI");

usdc.transfer("0xAlice", 100); // "USDC: transfer 100 to 0xAlice"

// 原型链查找：usdc → ERC20Token.prototype → Object.prototype → null
console.log(usdc.__proto__ === ERC20Token.prototype); // true
console.log(ERC20Token.prototype.__proto__ === Object.prototype); // true

// ── ES6 class 语法糖 ──
// class 本质上是原型继承的语法糖
class Token {
  constructor(name, symbol) {
    this.name = name;
    this.symbol = symbol;
  }

  transfer(to, amount) {
    console.log(`${this.symbol}: transfer ${amount} to ${to}`);
  }
}

// extends 实现继承
class ERC20WithPermit extends Token {
  constructor(name, symbol) {
    super(name, symbol); // 必须调用 super
  }

  permit(owner, spender) {
    // 新增方法
  }
}

// 原型链：instance → ERC20WithPermit.prototype → Token.prototype → Object.prototype
```

#### this 的四种绑定规则

```javascript
// this 的值取决于函数的调用方式（而非定义位置）

// 1. 默认绑定（独立调用）→ this = undefined（严格模式）或 globalThis
function showThis() { "use strict"; console.log(this); }
showThis(); // undefined

// 2. 隐式绑定（方法调用）→ this = 调用对象
const obj = {
  name: "MetaMask",
  show() { console.log(this.name); }
};
obj.show(); // "MetaMask"

// ⚠️ 隐式丢失：函数赋值后丢失 this
const detached = obj.show;
detached(); // undefined —— 变成了默认绑定

// 3. 显式绑定 → call / apply / bind
function greet(greeting) { console.log(`${greeting}, ${this.name}!`); }
const wallet = { name: "Rainbow" };
greet.call(wallet, "Hello");   // "Hello, Rainbow!"
greet.apply(wallet, ["Hi"]);   // "Hi, Rainbow!"
const boundGreet = greet.bind(wallet); // 返回新函数，永久绑定 this
boundGreet("Hey");             // "Hey, Rainbow!"

// 4. new 绑定 → this = 新创建的对象
function Wallet(name) { this.name = name; }
const metamask = new Wallet("MetaMask");

// ── 箭头函数的 this ──
// 箭头函数没有自己的 this，继承外层作用域的 this（词法作用域）
const dapp = {
  name: "Uniswap",
  wallets: ["MetaMask", "WalletConnect"],
  // ❌ 普通函数：forEach 回调中的 this 是 undefined
  listWalletsWrong: function () {
    this.wallets.forEach(function (w) {
      console.log(this.name, w); // TypeError: cannot read property 'name'
    });
  },
  // ✅ 箭头函数：this 继承自 listWallets 的 this（即 dapp 对象）
  listWallets: function () {
    this.wallets.forEach(w => {
      console.log(this.name, w); // "Uniswap MetaMask"
    });
  },
};

// ⚠️ 箭头函数不能用作构造函数
// const X = () => {};
// new X(); // ❌ TypeError: X is not a constructor

// ⚠️ 箭头函数不能改变 this 绑定
const arrow = () => console.log(this);
arrow.call({ name: "test" }); // 忽略，仍然是外层 this
```

#### this 绑定优先级（从高到低）

| 优先级 | 绑定方式 | 示例 |
|-------|---------|------|
| 1 | `new` 绑定 | `new Fn()` |
| 2 | 显式绑定 | `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)` |
| 3 | 隐式绑定 | `obj.fn()` |
| 4 | 默认绑定 | `fn()` (strict → undefined, sloppy → globalThis) |
| - | 箭头函数 | 继承外层作用域（不是绑定，是词法） |

## 核心原理

### JavaScript 引擎执行模型

```mermaid
graph TD
    subgraph Engine["JS 引擎（V8/SpiderMonkey）"]
        A["源代码"] --> B["Parser<br/>解析为 AST"]
        B --> C["Ignition 解释器<br/>生成字节码"]
        C --> D{"热点检测"}
        D -->|频繁执行| E["TurboFan 优化编译器<br/>JIT 编译为机器码"]
        D -->|偶尔执行| F["解释执行<br/>字节码"]
        E -->|去优化| C
    end

    subgraph Runtime["运行时"]
        G["调用栈<br/>Call Stack"]
        H["堆内存<br/>Heap"]
        I["任务队列<br/>Macro + Micro"]
    end

    C --> G
    style E fill:#f59e0b,color:#000
    style G fill:#7c3aed,color:#fff
```

> JS 引擎执行流程：源码 → AST → 字节码 → JIT 优化编译为机器码。运行时由调用栈（同步执行）+ 堆内存（对象分配）+ 任务队列（异步调度）组成。

### Promise A+ 规范核心

Promise A+ 规范定义了 Promise 的行为标准，ECMAScript 2015 的 Promise 完全遵循该规范。理解它有助于调试异步 Bug。

```javascript
// Promise A+ 核心规则：
// 1. Promise 有三个状态：pending → fulfilled（value）或 rejected（reason）
// 2. 状态转换不可逆
// 3. then 必须返回一个新 Promise（链式调用）

// then 的返回值规则（Promise Resolution Procedure）：
Promise.resolve(1)
  .then(v => v * 2)         // 返回普通值 → 包装为 Promise.resolve(2)
  .then(v => Promise.resolve(v * 3)) // 返回 Promise → 等它 resolve
  .then(v => {
    throw new Error("boom"); // 抛出错误 → 包装为 rejected Promise
  })
  .then(
    v => console.log("fulfilled:", v),
    e => console.log("rejected:", e.message) // "rejected: boom"
  )
  .then(() => console.log("继续执行")); // 错误被处理后，后续 then 正常

// ── Promise 的微任务调度 ──
// 即使在创建时同步 resolve，.then 回调也是异步执行
Promise.resolve("sync");
console.log("1");
// 输出："1" → "sync"
// 因为 .then 回调总是作为微任务入队

// ── 手写简易 Promise（理解原理）──
class MyPromise {
  constructor(executor) {
    this.state = "pending";
    this.value = undefined;
    this.callbacks = [];

    const resolve = (value) => {
      if (this.state !== "pending") return;
      this.state = "fulfilled";
      this.value = value;
      this.callbacks.forEach(cb => queueMicrotask(() => cb.onFulfilled(value)));
    };

    const reject = (reason) => {
      if (this.state !== "pending") return;
      this.state = "rejected";
      this.value = reason;
      this.callbacks.forEach(cb => queueMicrotask(() => cb.onRejected(reason)));
    };

    try { executor(resolve, reject); } catch (e) { reject(e); }
  }

  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const callback = {
        onFulfilled: (value) => {
          try {
            resolve(onFulfilled ? onFulfilled(value) : value);
          } catch (e) { reject(e); }
        },
        onRejected: (reason) => {
          try {
            onRejected ? resolve(onRejected(reason)) : reject(reason);
          } catch (e) { reject(e); }
        },
      };
      if (this.state === "pending") {
        this.callbacks.push(callback);
      } else {
        queueMicrotask(() =>
          this.state === "fulfilled"
            ? callback.onFulfilled(this.value)
            : callback.onRejected(this.value)
        );
      }
    });
  }
}
```

### 闭包的底层原理

闭包不是 JavaScript 的"魔法"——它是**词法作用域**的自然结果。引擎通过 **执行上下文（Execution Context）** 和 **作用域链（Scope Chain）** 实现闭包：

```javascript
function outer() {
  const x = 10; // outer 的变量对象

  function inner() {
    console.log(x); // 通过作用域链访问 outer 的 x
  }

  return inner;
}

const fn = outer(); // outer 执行完，按说 x 应该被垃圾回收
fn(); // 10 —— 但 inner 持有对 x 的引用，x 被保留

// 引擎视角：
// 1. 每个函数创建时，保存一个 [[Environment]] 内部属性 → 指向创建时的词法环境
// 2. 即使外部函数执行完毕，只要内部函数可访问，它的 [[Environment]] 就保留着外部词法环境
// 3. V8 的优化：只保留闭包实际访问的变量（未访问的变量可被 GC）
```

## 面试痛点与核心逻辑

### 🔥🔥🔥🔥🔥 Q1：解释闭包并举例 Web3 场景中的实际使用

**核心逻辑**：闭包 = 函数 + 其外部变量的引用。Web3 场景：(1) 钱包连接后保留 provider 实例——`createProvider()` 返回的 `getBalance` 持有 `provider` 的闭包引用；(2) React 自定义 Hook `useTokenBalance(tokenAddress)` 返回的 `refetch` 函数持有 `tokenAddress` 的闭包；(3) 事件监听器的清理——`useEffect` 的 cleanup 函数持有注册时的闭包引用。闭包的危险：内存泄漏（大对象被闭包持久引用），解法是用 WeakRef 或在适当时机解除引用。

### 🔥🔥🔥🔥🔥 Q2：写出以下代码的执行顺序并解释 Event Loop

```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
```

**核心逻辑**：输出 A → D → C → B。同步代码（A、D）先执行完 → 微任务队列（Promise.then → C）全部清空 → 宏任务队列取一个（setTimeout → B）。关键点：(1) Promise.then 的回调进入微任务队列，比宏任务优先；(2) 即使 setTimeout 延迟是 0ms，也要等当前调用栈清空 + 微任务队列清空后才执行。Web3 中：如果需要在交易确认后立即更新 UI，避免在 setTimeout 中做——用 Promise.then 或 queueMicrotask 更早执行。

### 🔥🔥🔥🔥 Q3：`Promise.all` vs `Promise.allSettled` 的区别？什么场景用哪个？

**核心逻辑**：`Promise.all` 是"全胜或全败"——任何一个 reject 立即整体 reject，适合"全部依赖"场景（如需要同时获取多个合约的状态来决定是否允许操作）。`Promise.allSettled` 总是等所有 Promise 完成（不管成败），返回每个结果的 `{status, value/reason}`，适合"尽力而为"场景（如批量查询多链余额——某条链 RPC 不可用不应影响其他链的结果展示）。`Promise.any` 是"第一个成功"——全失败才 reject，适合多 RPC fallback 场景。`Promise.race` 是"第一个完成（不管成败）"——适合超时控制。

### 🔥🔥🔥🔥 Q4：为什么 Web3 前端必须用 BigInt 而不是 Number？`parseEther` 内部做了什么？

**核心逻辑**：以太坊的 `uint256` 范围是 0 ~ 2^256-1，而 JavaScript `Number` 的整数安全范围是 ±2^53-1。1 ETH = 10^18 wei，这本身已经超过了 2^53（约 9×10^15）的安全范围。`Number.MAX_SAFE_INTEGER` + 1 === `Number.MAX_SAFE_INTEGER` + 2 → true（精度丢失）。`parseEther("1.5")` 内部用 BigInt 计算：150 × 10^16 n = 1500000000000000000n，避免了任何浮点数运算。如果用 `1.5 * 10**18`，JS 会先用浮点数计算，结果已经是近似值。BigInt 的限制：(1) 不能 JSON 序列化——需要 toString() 传输；(2) Math 方法不支持——需手写比较函数；(3) 不能与 Number 混合运算。

## 参考资料

- [MDN: JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide) — JavaScript 官方入门与进阶指南
- [ECMAScript Language Specification](https://tc39.es/ecma262/) — ECMA-262 语言规范（TC39 官方）
- [Promise A+ Specification](https://promisesaplus.com/) — Promise/A+ 规范
- [JavaScript Event Loop (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop) — MDN 的 Event Loop 详解
- [JavaScript Visualizer](https://www.jsv9000.app/) — JavaScript 执行可视化工具
- [You Don't Know JS (YDKJS)](https://github.com/getify/You-Dont-Know-JS) — 深入 JavaScript 核心机制
- [Node.js: ES Modules](https://nodejs.org/api/esm.html) — Node.js ESM 官方文档
- [viem: Utilities](https://viem.sh/docs/utilities/parseEther) — viem 的 parseEther / formatEther 文档
- [TC39 Proposals](https://github.com/tc39/proposals) — TC39 提案（可选链、BigInt 等 ES6+ 特性的演进过程）
- [V8 Blog](https://v8.dev/blog) — V8 引擎博客（JIT 编译、GC 优化等底层原理）
