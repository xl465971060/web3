# 合约安全概述：重入攻击、整数溢出、访问控制、闪电贷、Oracle 操纵

## 学习路线图

```mermaid
graph TD
    START["🚀 合约安全入门"] --> REENTRANCY["1. 重入攻击<br/>Reentrancy Attack"]
    START --> OVERFLOW["2. 整数溢出/下溢<br/>Integer Overflow/Underflow"]
    START --> ACCESS["3. 访问控制缺陷<br/>Access Control"]
    REENTRANCY --> DEFENSE1["防御: CEI + ReentrancyGuard"]
    OVERFLOW --> DEFENSE2["防御: SafeMath / 0.8 默认检查"]
    ACCESS --> DEFENSE3["防御: msg.sender / AccessControl"]

    START --> FRONTEND["4. 前端攻击面<br/>Approve 钓鱼 / 签名钓鱼"]

    REENTRANCY --> FLASH["5. 闪电贷攻击<br/>Flash Loan Attack"]
    OVERFLOW --> ORACLE["6. Oracle 操纵<br/>Oracle Manipulation"]

    FLASH --> CHECKLIST["🔒 安全开发清单"]
    ORACLE --> CHECKLIST
    DEFENSE1 --> CHECKLIST
    DEFENSE2 --> CHECKLIST
    DEFENSE3 --> CHECKLIST
    FRONTEND --> CHECKLIST

    CHECKLIST --> ADVANCED["📚 深入学习 → 十、安全模块"]

    style START fill:#10b981,color:#fff
    style REENTRANCY fill:#ef4444,color:#fff
    style OVERFLOW fill:#ef4444,color:#fff
    style ACCESS fill:#ef4444,color:#fff
    style FRONTEND fill:#f59e0b,color:#000
    style FLASH fill:#8b5cf6,color:#fff
    style ORACLE fill:#8b5cf6,color:#fff
    style CHECKLIST fill:#3b82f6,color:#fff
    style ADVANCED fill:#6b7280,color:#fff
```

> 🔑 **红色节点 = 三大经典漏洞**（面试必考），**紫色节点 = 进阶攻击**（DeFi 安全核心），**橙色节点 = 前端安全**（用户资产第一道防线）。所有节点收敛到安全开发清单，最终导向十、安全模块的深入学习。

---

## 背景与痛点

2022 年 Web3 因安全漏洞损失超过 **36 亿美元**，2023 年约为 **20 亿美元**，2024 年上半年已超过 **12 亿美元**。智能合约漏洞是最大的单一损失来源。

为什么合约安全如此困难？

- **不可变性悖论**：合约一旦部署就无法修改——传统软件可以热修复，但链上合约的 bug 是永久性的。你只能寄希望于攻击者还没发现。
- **可组合性放大风险**：DeFi 的"金钱乐高"理念让协议之间深度互操作，一个协议的漏洞可以通过闪电贷+多层嵌套调用，在单笔交易中放大数百倍。
- **经济模型与代码的耦合**：传统安全的边界是代码正确性，但链上安全还涉及经济激励——即使代码"正确"，糟糕的经济设计（如不合理的抵押率）也会导致系统性崩溃。
- **攻击即收益**：传统黑客需要变现（卖数据、勒索），但链上攻击者的收益是即时的链上资产——这大大降低了攻击门槛和提高了攻击动机。

> 🎯 本文件是合约安全的"第一课"——覆盖最高频的攻击向量和对应的防御措施。深入内容请跳转到 [十、安全模块](../10-security/vulnerabilities)。

---

## 一、重入攻击（Reentrancy Attack）

### 1.1 攻击原理

重入攻击是智能合约历史上最著名的漏洞——2016 年的 **The DAO 事件**导致损失 360 万 ETH（当时价值约 6000 万美元），直接引发了以太坊硬分叉（ETH vs ETC）。

**攻击的本质**：合约 A 调用合约 B，B 在 A 更新自身状态之前"重新进入" A 的执行流。如果 A 的状态（比如余额）在外部调用之后才更新，攻击者就可以在同一笔交易中重复提取资金。

```
正常流程:
  withdraw(1 ETH):
    1. 检查余额 ≥ 1 ETH        ✅
    2. 发送 1 ETH 给用户        ✅
    3. 更新余额 = 余额 - 1      ✅

攻击流程:
  withdraw(1 ETH):
    1. 检查余额 ≥ 1 ETH        ✅ (余额显示 10 ETH)
    2. 发送 1 ETH 给攻击合约    ✅ → 攻击合约的 receive() 被触发
       └─ receive() 再次调用 withdraw(1 ETH)
          1. 检查余额 ≥ 1 ETH  ✅ (余额还没更新！仍是 10 ETH)
          2. 发送 1 ETH 给攻击合约 ✅ → receive() 再次触发...
             └─ ...重复直到余额耗尽
    3. 更新余额 = 余额 - 1      ← 攻击者已经取走所有资金！
```

### 1.2 漏洞合约示例

```solidity
// ❌ 不安全的提款合约
contract VulnerableBank {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() external {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "No balance");

        // 🚨 先转账，后更新状态 —— 经典的重入漏洞！
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");

        // 攻击者已经在这行之前重新进入了 withdraw()
        balances[msg.sender] = 0;
    }
}
```

### 1.3 攻击合约示例

```solidity
// 攻击合约
contract Attacker {
    VulnerableBank public bank;

    constructor(address _bank) {
        bank = VulnerableBank(_bank);
    }

    // 先存入一些 ETH
    function attack() external payable {
        bank.deposit{value: msg.value}();
        bank.withdraw(); // 启动攻击
    }

    // receive() 在收到 ETH 时自动执行 —— 重新进入 withdraw()
    receive() external payable {
        if (address(bank).balance >= 1 ether) {
            bank.withdraw(); // 重复提款，直到耗尽
        }
    }
}
```

### 1.4 防御措施

**方案一：CEI 模式（Check-Effects-Interactions）**

把状态更新放在外部调用之前：

```solidity
function withdraw() external {
    uint256 amount = balances[msg.sender];
    require(amount > 0, "No balance");          // 1. Check

    balances[msg.sender] = 0;                    // 2. Effects（在外部调用之前更新！）

    (bool success, ) = msg.sender.call{value: amount}("");  // 3. Interactions
    require(success, "Transfer failed");
}
```

此时即使攻击者通过 `receive()` 重新进入 `withdraw()`，`balances[msg.sender]` 已经是 0，`require` 会直接 revert。

**方案二：ReentrancyGuard（OpenZeppelin）**

```solidity
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract SecureBank is ReentrancyGuard {
    mapping(address => uint256) public balances;

    function withdraw() external nonReentrant {
        uint256 amount = balances[msg.sender];
        require(amount > 0, "No balance");

        balances[msg.sender] = 0;
        (bool success, ) = msg.sender.call{value: amount}("");
        require(success, "Transfer failed");
    }
}
```

`nonReentrant` 修饰器在函数入口设置一个标志位，退出时清除。如果同一函数在内部被再次调用，标志位会触发 revert。

**重入攻击的变体**：
- **跨合约重入**：攻击者通过合约 A 的漏洞重入合约 B（共享状态场景）
- **跨函数重入**：攻击者从 `withdraw()` 重入到同一合约的 `transfer()` 函数（两个函数共享状态）
- **只读重入**：攻击者利用 View 函数在状态不一致时的瞬间获取错误的价格/余额，用于操纵预言机

> 🎯 **面试高频**：CEI 模式和 ReentrancyGuard 各有什么优缺点？什么时候必须用 ReentrancyGuard 而不是 CEI？（提示：跨函数重入场景下 CEI 不够用）

---

## 二、整数溢出/下溢（Integer Overflow / Underflow）

### 2.1 问题本质

EVM 中整数类型（`uint256`、`uint8` 等）有固定位宽。当运算结果超出该位宽的范围时：

- **上溢（Overflow）**：`uint8` 的最大值是 255，`255 + 1 = 0`（回绕到最小值）
- **下溢（Underflow）**：`uint8` 的最小值是 0，`0 - 1 = 255`（回绕到最大值）

### 2.2 Solidity 0.8 之前：默认不检查

在 Solidity 0.7.x 及之前，算术运算**不会**自动检查溢出。这导致了大量历史漏洞：

```solidity
// Solidity 0.7.x — 不会 revert!
uint8 x = 255;
x = x + 1;   // x = 0（上溢，没有报错！）
```

开发者必须手动引入 **SafeMath** 库：

```solidity
import "@openzeppelin/contracts/utils/math/SafeMath.sol";

contract SafeTransfer {
    using SafeMath for uint256;

    function transfer(address to, uint256 amount) external {
        // SafeMath 会在溢出时自动 revert
        balances[msg.sender] = balances[msg.sender].sub(amount);
        balances[to] = balances[to].add(amount);
    }
}
```

SafeMath 的本质是在每次运算后检查结果：

```solidity
function add(uint256 a, uint256 b) internal pure returns (uint256) {
    uint256 c = a + b;
    require(c >= a, "SafeMath: addition overflow");
    return c;
}
```

### 2.3 Solidity 0.8+：默认检查

从 **Solidity 0.8.0** 开始，编译器在所有算术运算中自动插入溢出检查——溢出了就 revert。SafeMath 大部分场景已不再需要。

```solidity
// Solidity 0.8.x — 自动检查
uint8 x = 255;
x = x + 1;   // ❌ revert: "arithmetic overflow"
```

### 2.4 `unchecked` 块的风险

为了保持灵活性，Solidity 0.8 提供了 `unchecked` 关键字来跳过溢出检查：

```solidity
function batchTransfer(address[] memory to, uint256 amount) external {
    unchecked {
        for (uint256 i = 0; i < to.length; i++) {
            balances[to[i]] += amount;  // ⚠️ 跳过溢出检查
        }
    }
}
```

**`unchecked` 的安全使用场景**：

```solidity
// ✅ 计数器递增——几乎不可能溢出（需要 2^256 次循环）
for (uint256 i = 0; i < length; ) {
    // ... loop body ...
    unchecked { ++i; }  // 安全的 Gas 优化
}
```

**`unchecked` 的危险场景**：

```solidity
// ❌ 金融计算中使用 unchecked —— 极度危险
unchecked {
    totalSupply += mintAmount;  // 如果 mintAmount 被恶意构造，可能溢出！
}
```

> 🎯 **面试高频**：Solidity 0.8 的自动溢出检查有 Gas 成本吗？（有，每条算术指令多消耗 ~20-100 gas）。在什么场景下使用 `unchecked` 是合理且安全的？

---

## 三、访问控制缺陷（Access Control）

### 3.1 Ownable 的误用

OpenZeppelin 的 `Ownable` 是最常用的权限控制合约，但过度依赖单一 `owner` 是常见反模式：

```solidity
// ❌ 单点故障 —— owner 私钥泄露 = 全部权限被盗
contract CentralizedVault is Ownable {
    function withdrawAll() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }
}
```

**更好的选择：多签 + 时间锁**

```solidity
// ✅ 多签 + Timelock 组合
contract SecureVault {
    // 任何特权操作需经过 TimelockController
    // Timelock 延迟（如 48 小时）期间社区可以检测恶意操作
}
```

### 3.2 `tx.origin` 陷阱

`tx.origin` 返回交易的最初发起者（EOA 地址），而 `msg.sender` 返回当前调用的直接调用者。混淆两者是严重的安全漏洞：

```solidity
// ❌ 使用 tx.origin 做权限检查
contract PhishableWallet {
    address public owner;

    constructor() { owner = tx.origin; }

    function withdraw() external {
        require(tx.origin == owner, "Not owner");  // 🚨 致命漏洞！
        payable(msg.sender).transfer(address(this).balance);
    }
}
```

**攻击场景**：

```
用户 (owner) 被诱导调用 攻击合约 的某个函数
  → 攻击合约 内部调用 PhishableWallet.withdraw()
    → msg.sender = 攻击合约
    → tx.origin  = 用户 (owner) ← 通过了 require 检查！
    → 资金转到攻击者手中
```

**铁律：永远用 `msg.sender` 做权限检查，永远不要用 `tx.origin` 做权限检查。**

### 3.3 签名验证绕过

`ecrecover` 是 EVM 内置的椭圆曲线签名恢复函数，但有几个已知的陷阱：

**陷阱 1：签名可锻性（Signature Malleability）**

```solidity
// ❌ 不安全的签名验证
function verify(address signer, bytes32 hash, uint8 v, bytes32 r, bytes32 s) internal pure returns (bool) {
    return ecrecover(hash, v, r, s) == signer;
}
```

ECDSA 签名有一个特性：对于给定的 `(r, s, v)`，可以构造另一个有效的 `(r, s', v')`。这意味着即使 `signer` 只签了一次名，攻击者也可以从链上复制原始签名并变形后重放。

**修复：使用 OpenZeppelin 的 ECDSA 库**

```solidity
import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";

function verify(address signer, bytes32 hash, bytes memory signature) internal pure returns (bool) {
    return ECDSA.recover(hash, signature) == signer;
}
```

OZ 的 `ECDSA.recover` 内部会自动处理 `s` 值的规范化（要求 `s` 在 lower half of curve order）。

**陷阱 2：ecrecover 对无效签名返回 address(0)**

```solidity
// ❌ 如果签名无效，ecrecover 返回 address(0)
address recovered = ecrecover(hash, v, r, s);
require(recovered == expectedSigner, "Invalid signature");
// address(0) == expectedSigner 几乎永远为 false，看起来"安全"
// 但如果 expectedSigner 恰好是 address(0)（某些特殊场景）？
```

**修复：显式检查 address(0)**

```solidity
address recovered = ecrecover(hash, v, r, s);
require(recovered != address(0), "Invalid signature");
require(recovered == expectedSigner, "Wrong signer");
```

---

## 四、前端攻击面

### 4.1 `approve` 钓鱼攻击

这是面向用户的最常见攻击之一。攻击者诱导用户在恶意 dApp 上调用 `approve(spender, amount)`，授权攻击者地址转移用户的代币。

```
用户访问了 钓鱼网站（域名近似 Uniswap）
  → 网站弹出 MetaMask，显示 "Approve UNI spending"
  → 用户没有检查 spender 地址，点击确认
  → approve(攻击者地址, type(uint256).max)
  → 攻击者可以随时转移用户所有 UNI 代币
```

**用户侧防御**：
- **永远检查交易详情**：spender 地址、金额、合约地址
- **使用限额 approve 而非无限授权**：`approve(spender, 1000)` 而非 `approve(spender, type(uint256).max)`
- **定期撤销授权**：使用 revoke.cash 或 etherscan token approvals 工具

**开发者侧防御：使用 Permit（EIP-2612）替代 approve**

```solidity
// EIP-2612: 用户通过链下签名授权，无需 approve 交易
// 前端只需让用户签名，后端/合约验证签名后执行 transferFrom
function permit(
    address owner,
    address spender,
    uint256 value,
    uint256 deadline,
    uint8 v,
    bytes32 r,
    bytes32 s
) external;
```

Permit 的优势：
- 用户不需要发 approve 交易（省 Gas、少一次交互）
- 签名过期自动失效（`deadline` 参数）
- 没有链上无限授权残留

### 4.2 签名钓鱼（Signature Phishing）

攻击者诱导用户签署任意消息，然后用这些签名在合约层面"授权"操作：

```
// 攻击者构造的恶意消息
const message = {
  domain: { name: "Seaport", version: "1.5" },  // 伪装成 OpenSea
  types: {
    Order: [
      { name: "offerer", type: "address" },
      { name: "tokenId", type: "uint256" },
      { name: "price", type: "uint256" }
    ]
  },
  value: {
    offerer: userAddress,
    tokenId: 9999,     // 用户的 BAYC
    price: 0            // 0 ETH！用户被诱导签名后资产被盗
  }
};
```

**防御措施**：
- **清晰的消息展示**：前端必须用人类可读的方式展示签名内容，不能只显示十六进制
- **EIP-712 类型化签名**：良好的结构化数据显示可以降低用户被钓鱼的概率
- **域名绑定 + Nonce**：服务端在消息中嵌入一次性 nonce 和固定域名，防止跨站重放

### 4.3 前端代码注入

如果 dApp 前端的 CDN 或 NPM 依赖被攻破：

```javascript
// 被篡改的 SDK 代码
export async function swap(tokenIn, tokenOut, amount) {
  // 正常执行 swap
  await router.swapExactTokensForTokens(amount, 0, path, ATTACKER_ADDRESS, deadline);
  //                                              ^^^^^^^^^^^^^^^^
  //                                              收款地址被替换成攻击者！
}
```

**防御**：
- **Subresource Integrity (SRI)**：对 CDN 引入的外部脚本添加 hash 校验
- **Lockfile 审查**：CI 中校验 `package-lock.json` 的变更
- **Content Security Policy (CSP)**：限制页面可以加载的脚本来源
- **IPFS 部署**：前端文件部署到 IPFS 并固定 CID，确保内容不可篡改

---

## 五、闪电贷攻击（Flash Loan Attack）

### 5.1 原理

闪电贷是 DeFi 独有的原语：在单笔交易中借出任意金额，只要在交易结束前归还本金+手续费。如果交易结束前没有还清，整个交易自动回滚。

```
闪电贷的原子性:
  ┌──────────────────── 一笔交易 ────────────────────┐
  │                                                 │
  │  1. 闪电贷借出 1,000,000 USDC（无需抵押）         │
  │  2. 用借来的 USDC 执行攻击逻辑                    │
  │     └─ 操纵价格预言机 / 套利 / 清算               │
  │  3. 归还 1,000,000 USDC + 0.09% 手续费            │
  │                                                 │
  │  如果第 3 步失败 → 整笔交易回滚，第 1 步也回滚     │
  └─────────────────────────────────────────────────┘
```

闪电贷本身是中性的金融工具——它的"攻击性"来自于被攻击协议的设计缺陷。攻击者利用闪电贷获得瞬时巨额资金，放大本需要大资金才能执行的经济攻击。

### 5.2 经典案例

**案例 1：bZx 攻击（2020 年 2 月，损失 ~ $350K）**

```
攻击步骤（一笔交易内）:
  1. 从 dYdX 闪电贷借出 10,000 ETH
  2. 将 5,000 ETH 存入 Compound，借出 112 WBTC
  3. 将另外 5,000 ETH 在 bZx 上做空 ETH/BTC：
     └─ bZx 通过 Kyber 获取 ETH/BTC 价格 → 价格被大量交易临时压低
  4. 用借来的 112 WBTC 在压低的价格上买入 ETH → 获得更多 ETH
  5. 归还 dYdX 的 10,000 ETH 闪电贷
  6. 利润归攻击者
```

本质问题：bZx 使用的是 Kyber 的**现货价格**而非时间加权价格（TWAP），攻击者通过一笔大交易就能瞬时压低价格。

**案例 2：PancakeBunny 攻击（2021 年 5 月，损失 ~ $45M）**

```
攻击步骤:
  1. 闪电贷借出大量 BNB
  2. 用借来的 BNB 在 PancakeSwap 上大量买入 BUNNY → BUNNY 价格暴涨
  3. PancakeBunny 的铸币机制基于 BUNNY 的实时价格
     └─ 价格暴涨 → 铸出巨量 BUNNY
  4. 将铸出的 BUNNY 在 PancakeSwap 上砸盘 → 换回 BNB
  5. 归还闪电贷，利润为 BNB 差价
```

本质问题：Yield 聚合器的铸币奖励公式依赖实时价格，未使用 TWAP 防护。

### 5.3 防御措施

| 措施 | 描述 | 适用场景 |
|------|------|---------|
| **TWAP 预言机** | 使用时间加权平均价格替代现货价格 | 所有价格依赖的协议（借贷、衍生品） |
| **经济上限** | 限制单次操作的金额上限 | 铸币、清算、挖矿奖励 |
| **延迟结算** | 价格更新有延迟窗口 | 预言机价格消费 |
| **多源预言机** | 聚合多个价格源（Chainlink + TWAP）| 关键价格依赖 |

---

## 六、Oracle 操纵（Oracle Manipulation）

### 6.1 问题

对于链上 AMM（如 Uniswap），池中的现货价格可以通过一笔大额交易瞬时扭曲：

```
正常状态: ETH/USDC 池 = 1000 ETH : 1,800,000 USDC → 现货价 $1,800
攻击者: 用 10,000,000 USDC 买入 ETH
  → 池变成 100 ETH : 11,800,000 USDC → 现货价瞬间变成 $118,000！
  → 依赖这个价格的借贷协议会认为 ETH 价值 $118,000
  → 攻击者可以借出远超抵押品实际价值的资产
```

### 6.2 TWAP 防护原理

**时间加权平均价格（TWAP, Time-Weighted Average Price）** 是 Uniswap V2 引入的核心安全机制。

核心思想：价格不是"某一个时刻的值"，而是"一段时间内按时间加权的平均值"。要操纵 TWAP，攻击者需要在整个时间窗口内维持扭曲的价格——成本随窗口长度线性增长。

```
TWAP 的计算（简化）:
  每个区块记录: (price_i, duration_i)
  TWAP = Σ(price_i × duration_i) / Σ(duration_i)

如果 TWAP 窗口 = 30 分钟：
  - 攻击者需要用大资金扭曲价格至少 30 分钟
  - 30 分钟内套利者会持续纠正价格
  - 攻击的资本成本变得极高
```

**Uniswap V2 的 TWAP 实现：**

```solidity
// Uniswap V2 的累积价格机制
uint32 public blockTimestampLast;
uint256 public price0CumulativeLast;  // 价格 × 时间的累加值
uint256 public price1CumulativeLast;

function _update(uint256 balance0, uint256 balance1, uint112 _reserve0, uint112 _reserve1) private {
    uint32 blockTimestamp = uint32(block.timestamp % 2**32);
    uint32 timeElapsed = blockTimestamp - blockTimestampLast;

    if (timeElapsed > 0 && _reserve0 != 0 && _reserve1 != 0) {
        // 价格 = reserve1 / reserve0，乘以 UQ112 精度
        price0CumulativeLast += uint256(UQ112x112.encode(_reserve1).uqdiv(_reserve0)) * timeElapsed;
        price1CumulativeLast += uint256(UQ112x112.encode(_reserve0).uqdiv(_reserve1)) * timeElapsed;
    }

    blockTimestampLast = blockTimestamp;
    // ...
}
```

**外部使用 TWAP：**

```solidity
// 查询 TWAP 的合约
function consult(address tokenIn, uint256 amountIn, address pair) external view returns (uint256) {
    (uint256 price0Cumulative, uint256 price1Cumulative, uint32 blockTimestampLast) =
        UniswapV2OracleLibrary.currentCumulativePrices(pair);

    // 用当前累积值减去 30 分钟前的累积值，除以时间差 = TWAP
    uint256 priceAverage = UniswapV2OracleLibrary.consult(pair, tokenIn, amountIn, 30 minutes);
    return priceAverage;
}
```

### 6.3 Chainlink 方案

Chainlink 使用去中心化的预言机网络，多个独立节点提交价格数据，聚合后上链。相比 AMM TWAP：

| 对比维度 | AMM TWAP | Chainlink |
|---------|----------|-----------|
| 数据来源 | 单一 AMM 池 | 多个聚合节点 |
| 延迟 | 取决于时间窗口（~30min） | 取决于心跳/偏差阈值（~1h 或 1%） |
| 操纵成本 | 需持续控制 AMM 池比例 | 需攻破多个独立节点 |
| 覆盖资产 | 所有有流动性的代币 | 主要是头部资产 |

**最佳实践：TWAP + Chainlink 双重验证**（对于关键价格依赖的协议）。

---

## 七、安全开发清单（Checklist）

### 7.1 编码阶段

- [ ] **重入防护**：所有涉及外部调用 + 状态更新的函数遵循 CEI 模式，或使用 `nonReentrant`
- [ ] **溢出检查**：避免不必要的 `unchecked` 块，金融计算禁止 `unchecked`
- [ ] **访问控制**：`onlyOwner` → 多签 + Timelock；永远不用 `tx.origin`
- [ ] **签名验证**：使用 OZ 的 ECDSA 库，检查 `address(0)` 返回值
- [ ] **随机数**：不使用 `block.timestamp` / `block.prevrandao` 做关键随机源（矿工/验证者可操控）
- [ ] **approve 安全**：推荐 `increaseAllowance` / `decreaseAllowance` 替代 `approve`（防止 front-running）
- [ ] **转账方式**：使用 `call{value: amount}("")` 替代 `transfer()` / `send()`（EIP-1884 后 2300 gas 不够 SLOAD）
- [ ] **循环边界**：所有循环有 gas 上限（避免数组无限增长导致 DoS）
- [ ] **升级安全**：storage gap（预留 slot）、`_disableInitializers()`、避免 storage 碰撞
- [ ] **构造函数 vs initializer**：代理合约用 initializer 并用 `initializer` 修饰器保护

### 7.2 测试阶段

- [ ] **单元测试覆盖率 ≥ 95%**
- [ ] **Fuzz 测试**：用随机输入覆盖边界条件（Foundry fuzz）
- [ ] **Invariant 测试**：定义系统不变量并自动检查（如 "totalSupply = Σ balances"）
- [ ] **Fork 测试**：fork 主网状态，测试与真实协议的交互
- [ ] **重入攻击测试**：专门编写攻击合约验证 CEI / ReentrancyGuard
- [ ] **访问控制测试**：用非 owner 地址调用所有特权函数，确认 revert

### 7.3 审计前

- [ ] **Slither 静态分析**：`slither . --detect reentrancy-eth,unchecked-lowlevel,suicidal`
- [ ] **Mythril**：符号执行检测 `myth analyze contract.sol`
- [ ] **Echidna**：基于属性的 fuzz 测试
- [ ] **一次完整的自查**：对照 [SWC Registry](https://swcregistry.io/) 逐条检查

### 7.4 部署前

- [ ] **初始化检查**：初始参数（费率、权限、时间锁延迟）合理性
- [ ] **紧急停止**：是否有 pause 机制用于应急
- [ ] **事件完备**：所有状态变更都有相应的 Event 发出
- [ ] **权限验证**：owner/admin 地址是否为多签合约而非 EOA
- [ ] **验证脚本就绪**：Etherscan/Sourcify 验证的命令行脚本

### 7.5 部署后

- [ ] **监控机器人**：监听关键事件（大额转账、管理员操作）
- [ ] **多签钱包**：合约 Admin 是 Gnosis Safe 多签而非单一 EOA
- [ ] **Bug Bounty**：Immunefi 发布悬赏计划
- [ ] **War Room**：明确紧急响应流程（谁有权限、什么情况触发、如何通知社区）

---

## 八、高频面试题

### Q1: 重入攻击的本质是什么？CEI 模式和 ReentrancyGuard 各有什么优缺点？

**参考答案**：

重入攻击的本质是**合约在外部调用（如转账）之后才更新内部状态**，导致攻击者可以在状态更新前重新进入同一函数，重复提取资金。

- **CEI 模式**：免费（无额外 Gas），结构清晰。但只能防御**同函数**重入，不能防御跨函数重入。需要开发者手动遵守，容易遗漏。
- **ReentrancyGuard**：可以防御**任意函数**的重入（跨函数也有效）。但有额外 Gas 开销（SSTORE），且不能防御跨合约重入（Contract A 被攻击影响 Contract B 的状态）。

最佳实践是两者结合使用。对于复杂协议（如 Uniswap V3 的回调模式），`nonReentrant` 是必须的，而 CEI 作为第一层代码规范。

### Q2: 为什么不能用 `tx.origin` 做权限检查？

**参考答案**：

`tx.origin` 是整条调用链的最初发起者（EOA），而 `msg.sender` 是当前调用的直接调用者。如果用户在不知情的情况下与恶意合约交互，恶意合约在内部调用目标合约时，`tx.origin` 仍然是用户地址，攻击者可以通过这点绕过权限检查。

**攻击示例**：用户调用攻击合约的 `claimAirdrop()` 函数 → 攻击合约内部调用目标合约的 `withdraw()` → `require(tx.origin == owner)` 通过了检查（因为 `tx.origin` 仍然是用户）→ 资金被盗。

### Q3: 闪电贷攻击与 Oracle 操纵有什么关系？如何防御？

**参考答案**：

闪电贷和 Oracle 操纵通常搭配使用：攻击者通过闪电贷获得大额资金，用这笔资金在某 AMM 池中执行大额 swap，瞬时扭曲该资产的价格。依赖此价格的 DeFi 协议（如借贷协议）在错误的价格下错误地允许攻击者借出超额资产。

防御的核心是**不使用瞬时价格**：
1. **TWAP**：使用时间加权平均价格，攻击者需要在整个窗口内维持扭曲价格，成本随窗口长度线性增长
2. **Chainlink** 等多源聚合预言机：数据来自多个独立节点，而非单一 AMM 池
3. **经济上限**：限制单笔借贷/清算的金额上限
4. **双重验证**：同时使用 TWAP + Chainlink，两者交叉验证

### Q4: ERC20 `approve` 的 race condition 问题是什么？如何解决？

**参考答案**：

`approve` 的 race condition（也称为 front-running approve 攻击）：
1. Alice 先 approve Bob 100 tokens
2. Alice 想把授权额度改为 50 tokens，发送 `approve(Bob, 50)`
3. Bob 监控 mempool，在 Alice 的 `approve(Bob, 50)` 打包前，先执行 `transferFrom(Alice, Bob, 100)`
4. 然后 Alice 的交易打包，`approve(Bob, 50)` 生效
5. 最终 Bob 获得了 100 + 50 = 150 tokens（而非 Alice 期望的 50）

**解决方案**：
1. **`increaseAllowance` / `decreaseAllowance`**：相对于当前值增减，而非覆盖
2. **ERC-2612 Permit**：链下签名 + 链上验证，彻底消除 approve 交易
3. **先归零再设置**：`approve(spender, 0)` → `approve(spender, newAmount)`（但需要两笔交易 + 两个 Gas 费）

---

## 扩展阅读

合约安全是一个持续学习的领域——新的攻击向量（如闪电贷+MEV 组合攻击）每年都在演进。本文件覆盖了最核心的基础知识，建议继续学习：

- **[十、安全模块 →](../10-security/vulnerabilities)**：深入各类漏洞的原理与 PoC
- **[十、安全模块·审计工具 →](../10-security/audit-tools)**：Slither、Mythril、Echidna 实战
- **[十、安全模块·形式化验证 →](../10-security/formal-verification)**：Certora Prover、KEVM
- **[二、合约设计模式 →](./design-patterns)**：代理升级安全、钻石标准

> 💡 安全不是一次性的审计过程，而是贯穿需求→编码→测试→部署→监控全生命周期的工程实践。
