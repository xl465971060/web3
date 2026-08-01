# 账户模型：EOA vs 合约账户、HD 钱包、BIP32/39/44

## 背景与痛点

区块链世界的账户体系与传统的"用户名+密码"模型截然不同。Bitcoin 最早采用 UTXO（未花费交易输出）模型——每一笔钱像一张钞票，花掉整张找回零钱，不存在"账户余额"概念。这种模型虽然隐私性好，但编写复杂逻辑（如多签、限流提款）极其困难。

以太坊在 2015 年引入了**账户模型**（Account Model），将状态直接映射为账户→余额的键值对，使得智能合约编程成为可能。但这也带来了新痛点：私钥丢失意味着资产永久锁定；一个私钥只能管理一个账户，管理大量地址极其繁琐；用户需要备份杂乱无章的私钥文件。

HD 钱包（Hierarchical Deterministic Wallet）和 BIP32/39/44 正是为了解决这些痛点而生：**一个助记词派生无限子密钥**，用户只需备份 12-24 个英文单词。但 BIP 协议栈本身概念密集——助记词、种子、路径、硬化派生——面试中常考其密码学原理和推导过程。

## 核心模块

### 1. EOA vs 合约账户

以太坊有两种账户类型：

| 特性 | EOA（外部账户） | 合约账户 |
|------|----------------|---------|
| 控制方式 | 私钥签名 | 合约代码 |
| 发起交易 | ✅ | ❌ |
| 存储代码 | ❌ | ✅ |
| 创建方式 | 生成密钥对 | EOA 部署或合约工厂 |
| 存储状态 | ❌ | ✅ (storage) |

```solidity
// 判断地址类型的底层方法
function isContract(address addr) internal view returns (bool) {
    uint256 size;
    assembly {
        size := extcodesize(addr)
    }
    return size > 0;
}
// 注意：构造函数中 extcodesize 为 0——合约正在部署时代码尚未存储
```

### 2. BIP39：助记词生成

BIP39 定义了将熵（128-256 位随机数）转换成助记词的标准流程：

1. 生成 128-256 位熵（Entropy）
2. 计算 SHA256 哈希，取前 `熵长度/32` 位作为校验和
3. 拼接熵+校验和，每 11 位一组映射到 BIP39 词表（2048 个单词）

```javascript
// 使用 ethers.js 生成助记词
const { ethers } = require("ethers");

// 生成 12 个单词的助记词（128 位熵）
const wallet = ethers.Wallet.createRandom();
console.log("助记词:", wallet.mnemonic.phrase);
// 输出示例: "abandon abandon abandon ... art"

// 从助记词恢复
const restoredWallet = ethers.Wallet.fromPhrase(wallet.mnemonic.phrase);
console.log("地址:", restoredWallet.address);
```

128 位熵（12 个单词）的校验和是 4 位，共 132 位 ÷ 11 = 12 个单词。安全强度是 2^128 —— 对于普通用户足够，机构建议 256 位（24 个单词）。

### 3. BIP32：HD 钱包派生

BIP32 定义了从单个种子（Seed）派生出树状密钥结构的算法：

- **主密钥**：HMAC-SHA512("Bitcoin seed", seed) → 512 位，左 256 位为主私钥，右 256 位为链码
- **子密钥派生**：`CKDpriv(Kpar, cpar, i) → (Ki, ci)`
  - 普通派生：i < 2^31，使用父公钥+链码+i
  - 硬化派生：i ≥ 2^31，使用父私钥+链码+i（防止父公钥泄露导致所有子密钥泄露）

```javascript
// HD 钱包派生演示
const { HDNodeWallet } = require("ethers");

const hdNode = HDNodeWallet.fromPhrase(wallet.mnemonic.phrase);

// m/44'/60'/0'/0/0 — Ethereum 标准路径
// 44' = 硬化 BIP44, 60' = 硬化 ETH, 0' = 硬化 account, 0 = 普通 chain, 0 = 地址索引
const path = "m/44'/60'/0'/0/0";
const derived = hdNode.derivePath(path);
console.log("派生地址:", derived.address);
```

### 4. BIP44：多币种分层路径

BIP44 在 BIP32 之上定义了多币种、多账户的树状结构：

```
m / purpose' / coin_type' / account' / change / address_index
```

| 层级 | 值示例 | 含义 |
|------|--------|------|
| purpose | 44' | BIP44 标识 |
| coin_type | 60' | 以太坊（0'=BTC, 60'=ETH, 501'=Solana） |
| account | 0' | 用户账户索引 |
| change | 0 or 1 | 0=外部地址（收款），1=找零地址 |
| address_index | 0,1,2... | 具体地址编号 |

```javascript
// 派生前 5 个以太坊地址
for (let i = 0; i < 5; i++) {
    const account = hdNode.derivePath(`m/44'/60'/0'/0/${i}`);
    console.log(`地址 ${i}:`, account.address);
}
```

## 核心原理

### ECDSA 密钥生成的椭圆曲线数学

以太坊账户的安全性建立在 secp256k1 椭圆曲线上的离散对数难题（ECDLP）之上。理解私钥→公钥→地址的推导过程需要从有限域运算开始：

**私钥生成**：私钥 `k` 是一个 256 位的随机数（严格来说 ∈ [1, n-1]，其中 n 是曲线阶）。以太坊要求 `k` 对所有 256 位空间均匀分布。

**公钥推导**（椭圆曲线标量乘法）：

```
公钥 K = k × G
```

其中 G 是 secp256k1 曲线的生成点（基点）。这个乘法不是普通算术乘法，而是**椭圆曲线点加法**的重复操作：

- 点加法：给定曲线上两点 P 和 Q，可在曲线上找到唯一点 R = P + Q
- 标量乘法 k×G 本质是将 G 与自己相加 k 次，但通过**倍加法（double-and-add）**算法只需 O(log k) 次操作

secp256k1 曲线方程：`y² = x³ + 7 (mod p)`，其中 `p = 2²⁵⁶ - 2³² - 977`。

**地址推导**：以太坊地址不是简单的公钥哈希，而是：

```
address = rightmost_20_bytes(keccak256(public_key_bytes))
```

其中 `public_key_bytes` 是以太坊前缀 `0x04` + x坐标(32B) + y坐标(32B) = 65 字节。Keccak-256 输出 32 字节，取后 20 字节，加上 `0x` 前缀得到 42 字符的地址。

### HD 钱包派生树：从助记词到无限地址

HD 钱包的派生本质是**确定性密钥派生函数（CKD）**的递归应用：

```
主种子 → HMAC-SHA512("Bitcoin seed", seed) → (master_private_key, chain_code)
子密钥 → CKDpriv(parent_private_key, chain_code, index) → (child_private_key, child_chain_code)
```

HMAC-SHA512 扮演关键角色：它用 512 位的输出同时生成密钥材料和链码（各 256 位），链码作为额外的熵源使子密钥无法从父公钥反向推导（硬化派生时）。

```mermaid
sequenceDiagram
    participant Entropy as 🎲 128-256位熵
    participant BIP39 as 📝 BIP39 编码器
    participant PBKDF2 as 🔐 PBKDF2-HMAC-SHA512
    participant HMAC as 🔗 HMAC-SHA512
    participant Keys as 🔑 子密钥树

    Entropy->>BIP39: 1. 生成随机熵<br/>+ 校验和(SHA256前4-8位)
    BIP39->>BIP39: 2. 每11位→词表单词<br/>(2048 words)
    BIP39->>PBKDF2: 3. 助记词 + passphrase<br/>2048轮迭代
    PBKDF2->>HMAC: 4. 512位种子
    HMAC->>HMAC: 5. "Bitcoin seed" + seed
    HMAC->>Keys: 6. 左256位=主私钥<br/>右256位=链码
    Keys->>Keys: 7. CKD递归派生<br/>m/44'/60'/0'/0/0
    Note over Keys: 硬化派生(≥2³¹)<br/>使用父私钥+链码<br/>防止子密钥泄露回溯
```

### 签名恢复的底层机制

ECDSA 签名的独特之处在于可以从签名中**恢复公钥**（Ethereum 的 `ecrecover`）：

签名 (r, s, v) 的恢复过程基于椭圆曲线运算：

```
1. 计算 R = r⁻¹(s × R' - z × G) mod n
   其中 R' 是曲线点，其 x 坐标 = r
   z = 消息哈希（32字节）
   v = recid 参数（27 或 28）标识 y 坐标的奇偶性

2. 从 R 恢复完整公钥，再哈希得到地址
```

这与传统 ECDSA 验证（给定公钥验证签名）不同——以太坊利用恢复机制节省链上存储：交易中不需要包含 from 地址（从签名恢复），节省 20 字节。

## 面试痛点与核心逻辑

### Q1: 为什么合约账户不能主动发起交易？

**核心逻辑**：EOA 通过 ECDSA 签名证明自己对 nonce 的控制权，而合约没有私钥——它只能作为被调用方，通过 `tx.origin` 和 `msg.sender` 区分调用链。合约如果被允许主动发起交易，gas 费的"谁支付"问题无法解决（合约本身不能 hold ETH 用于 gas）。

### Q2: 为什么助记词的最后一个单词有时会是校验词？

**核心逻辑**：最后一个单词的 11 位中，校验和嵌入在最末几位。12 个单词中约 4 位是校验和（熵 128 位），这意味着校验位占据最后一个单词的一部分——验证时重算 SHA256 前几位，不匹配则拒绝。并非所有单词都"有效"，对 BIP39 词表有强约束。

### Q3: 硬化派生 vs 普通派生的安全性差异

**核心逻辑**：硬化派生使用父私钥+索引作为 HMAC-SHA512 输入，即使攻击者获得父公钥和所有子私钥也无法反推父私钥。而普通派生使用父公钥+索引——如果父公钥泄露且任一子私钥泄露，攻击者可计算出父私钥（`parent_private = child_private - L256(hmac)`），导致整棵子树被攻破。这就是为什么 BIP44 路径中 purpose、coin_type、account 三层都是硬化派生（带 `'`）。

### Q4: `extcodesize` 检查安全吗？

**核心逻辑**：不完全安全。构造函数执行期间 `extcodesize` 返回 0，攻击者可以在构造函数中回调你的合约，绕过 `isContract` 检查。这就是为什么 OpenZeppelin 推荐用 `tx.origin == msg.sender` 来防御合约调用（但这也阻止了多签钱包等正常用例）。正确做法是使用 `_msgSender()` 或 Context 抽象。

### Q5: 助记词跨钱包不兼容的根因是什么？

**核心逻辑**：虽然 BIP39 标准化了助记词→种子的 PBKDF2 过程，但派生路径（derivation path）因钱包而异。MetaMask 默认 `m/44'/60'/0'/0/0`，Ledger Live 使用 `m/44'/60'/0'/0`（不带地址索引），而某些交易所使用 `m/44'/60'/0'`。同一个助记词在不同钱包中如果派生路径不同，会生成完全不同的地址集合。恢复时需手动指定 Path。

## 参考资料

- [Ethereum Accounts](https://ethereum.org/en/developers/docs/accounts/) — 以太坊官方文档：EOA 与合约账户的完整说明
- [BIP-32: Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) — HD 钱包标准，定义硬化派生与普通派生
- [BIP-39: Mnemonic Code](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) — 助记词生成标准，含校验和位计算
- [BIP-44: Multi-Account Hierarchy](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) — 多币种 HD 钱包路径规范（m/44'/60'/0'/0）
- [EIP-55: Mixed-case Checksum Address Encoding](https://eips.ethereum.org/EIPS/eip-55) — 地址大小写校验和编码标准
- [ERC-4337: Account Abstraction](https://eips.ethereum.org/EIPS/eip-4337) — 账户抽象提案，允许智能合约作为账户发起交易
- [EIP-1271: Standard Signature Validation for Contracts](https://eips.ethereum.org/EIPS/eip-1271) — 智能合约签名验证标准
