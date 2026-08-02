# 密码学基础

## 背景与痛点

区块链的安全完全建立在密码学之上。没有中心化机构背书，如何证明"这笔交易是我发起的"、"这个资产属于我"？

密码学提供了三个关键能力：
- **身份认证**：公钥密码学
- **完整性验证**：哈希函数
- **不可否认性**：数字签名

## 学习路径

```mermaid
graph LR
    A[🔐 密码学入门] --> B[哈希函数]
    B --> C[非对称加密]
    C --> D[数字签名]
    D --> E[Merkle Tree]
    E --> F[零知识证明简介]

    B1[确定性] -.-> B
    B2[单向性] -.-> B
    B3[抗碰撞] -.-> B
    B4[雪崩效应] -.-> B

    C1[对称 vs 非对称] -.-> C
    C2[secp256k1 曲线] -.-> C
    C3[公钥→地址推导] -.-> C

    D1[hash → sign → verify] -.-> D
    D2[EIP-191 格式] -.-> D
    D3[EIP-712 结构化签名] -.-> D

    E1[Proof = O(log n)] -.-> E
    E2[双哈希防伪造] -.-> E

    style A fill:#4ade80,color:#000,stroke:#22c55e
    style B fill:#fbbf24,color:#000,stroke:#f59e0b
    style C fill:#60a5fa,color:#000,stroke:#3b82f6
    style D fill:#a78bfa,color:#000,stroke:#8b5cf6
    style E fill:#f472b6,color:#000,stroke:#ec4899
    style F fill:#94a3b8,color:#000,stroke:#64748b
```

> **学习建议**：按箭头顺序逐步深入。哈希是基石——理解它之后再学签名，签名懂了再看 Merkle Tree 如何用 O(log n) 做大规模验证。零知识证明是进阶主题，建议基础扎实后再深入。

---

## 核心模块

### 1. 哈希函数 (Hash)

哈希函数是将**任意长度的输入**映射为**固定长度输出**的数学函数。输出称为"哈希值"或"摘要"（digest）。

#### 1.1 四大核心特性

##### ① 确定性 (Determinism)

**同一个输入，永远产生同一个输出。** 无论你在哪台机器、哪个时区、执行多少次，`SHA-256("hello")` 的结果永远是同一个 256 位的值。

```
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824  ← 完全一致
```

**为什么重要？** 确定性保证了任何人都可以独立验证数据的完整性。你在本地算一次哈希，我在链上算一次哈希，只要原始数据一致，结果必然一致。这是去中心化验证的基础——不需要信任任何人，自己算就行。

##### ② 单向性 (One-way / Preimage Resistance)

**给定哈希值 h，无法（在计算可行的时间内）反推出原始输入 m。** 这意味着哈希是"不可逆"的。

```
已知: SHA-256(x) = 2cf24dba...9824
求解: x = ?
```

这不是加密——加密可以解密，哈希不能。数学上，SHA-256 将 2^∞ 种可能的输入映射到 2^256 种输出，这是一个**多对一的映射**，必然存在信息丢失。目前已知最优的攻击方法是暴力穷举，需要约 2^256 次尝试——宇宙的年龄都不够。

##### ③ 抗碰撞性 (Collision Resistance)

**无法找到两个不同的输入 m₁ ≠ m₂，使得 hash(m₁) = hash(m₂)。**

对于 SHA-256，理论上由于输出空间只有 2^256，输入空间远大于此，碰撞**数学上必然存在**。但找到碰撞的计算代价是天文数字。

**生日攻击原理**：根据生日悖论，在 N 个元素的输出空间中，只需约 √N 次随机尝试就有 50% 概率找到碰撞。对 SHA-256 而言：

```
√(2^256) = 2^128 ≈ 3.4 × 10^38

以每秒 10^18（百亿亿）次计算，仍需约 10^13 年
```

这远超宇宙年龄（~1.38 × 10^10 年）。因此 SHA-256 的 **128 位安全级别** 在实践中是不可攻破的。

##### ④ 雪崩效应 (Avalanche Effect)

**输入中哪怕只改变 1 个比特，输出中约一半的比特都会翻转。** 这使得输出看起来完全随机，攻击者无法从输出变化推断输入变化。

```
SHA-256("hello"):  2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("Hello"):  185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969
                    ^                                                         ^
                    注意：仅首字母大小写不同 → 输出完全不同
```

#### 1.2 SHA-256 vs Keccak-256

这是两个不同的哈希算法，差异不仅在于 padding 规则：

| 维度 | SHA-256 | Keccak-256 |
|------|---------|------------|
| **结构** | Merkle-Damgård | 海绵结构 (Sponge) |
| **状态大小** | 256 位 | 1600 位 (rate: 1088, capacity: 512) |
| **轮数** | 64 轮 | 24 轮 |
| **长度扩展攻击** | 易受攻击 | 免疫 |
| **标准化** | FIPS 180-4 (2002) | SHA-3 前身（NIST 竞赛冠军） |
| **使用** | Bitcoin | Ethereum |

**Merkle-Damgård 的问题**：SHA-256 的消息→哈希过程是 `H(m) = compress(mₙ, H(m₁..mₙ₋₁))`——输出可以被"扩展"。知道 `SHA-256(m)` 可以计算出 `SHA-256(m || padding || 附加数据)`，而不知道 m 本身。

**海绵结构如何解决**：Keccak-256 分为"吸收"和"挤压"两个阶段。吸收阶段把所有消息块 XOR 进 1600 位状态后做置换；挤压阶段从状态中读出输出。这种结构天然免疫长度扩展攻击，且允许灵活配置安全级别（capacity 越大越安全，rate 越大越快）。

```python
import hashlib

# SHA-256 (Bitcoin 使用)
data = b"Hello, Blockchain"
sha_hash = hashlib.sha256(data).hexdigest()
print(f"SHA-256: {sha_hash}")  # 64 hex 字符 = 256 位

# Keccak-256 (Ethereum 使用)
# Python 3.9+ 的 hashlib 支持直接调用:
keccak_hash = hashlib.new("sha3_256", data).hexdigest()
# ⚠️ 注意：sha3_256 ≠ keccak256！padding 规则不同
# 要用真正的 keccak256，需要 pycryptodome 或 web3.py:
# from Crypto.Hash import keccak
# k = keccak.new(digest_bits=256)
# k.update(data)
# print(k.hexdigest())
```

```solidity
// Solidity 中的哈希
contract HashDemo {
    function demo() public pure returns (bytes32) {
        // keccak256 — Solidity 原生支持，gas 高效
        return keccak256(abi.encodePacked("hello"));

        // sha256 — 兼容 Bitcoin，gas 成本略高
        // return sha256(abi.encodePacked("hello"));
    }

    // 哈希碰撞风险
    // 两个不同的输入产生相同的哈希
    // SHA-256 需要 2^128 次操作（生日攻击）
    // keccak256 同理 —— 实际不可能
}
```

#### 1.3 区块链中哈希的应用场景

| 场景 | 作用 | 用的哈希 |
|------|------|----------|
| **地址生成** | 公钥 → keccak256 → 取后 20 字节 | keccak256 |
| **Merkle Tree** | 构建交易树/状态树，O(log n) 验证 | keccak256 / SHA-256 |
| **交易 ID** | 每笔交易的唯一标识符 | keccak256 / SHA-256 |
| **工作量证明 (PoW)** | 矿工不断调整 nonce，使区块哈希 < 目标值 | SHA-256 (BTC) |
| **区块链接** | 每个区块包含上一区块的哈希，形成不可篡改的链 | SHA-256 (BTC) |

```python
# 演示：PoW 中哈希的作用
import hashlib

block_data = b"block: hello"
target_prefix = "0000"  # 难度：要求哈希以 4 个 0 开头
nonce = 0

while True:
    candidate = block_data + nonce.to_bytes(8, "big")
    h = hashlib.sha256(candidate).hexdigest()
    if h.startswith(target_prefix):
        break
    nonce += 1

print(f"找到 nonce: {nonce}")
print(f"哈希: {h}")
print(f"尝试了 {nonce:,} 次")
# 这就是矿工做的事情——只不过难度远高于 4 个 0
```

---

### 2. 非对称加密 (Asymmetric Encryption)

#### 2.1 对称加密 vs 非对称加密

加密领域有两大流派，理解它们的区别是关键：

| | 对称加密 | 非对称加密 |
|------|----------|------------|
| **密钥** | 加密和解密用**同一把**密钥 | 公钥加密，私钥解密 |
| **类比** | 保险箱：同一把钥匙开和关 | 邮箱：任何人能投信（公钥），只有主人能开（私钥） |
| **速度** | 快（AES ~GB/s） | 慢（RSA/ECDSA ~1000 ops/s） |
| **密钥分发** | 问题大：如何安全传递密钥？ | 公钥可以公开传输 |
| **区块链用途** | 不直接用 | 签名 + 地址生成 |
| **常见算法** | AES, ChaCha20 | ECDSA, EdDSA, RSA |

区块链中，非对称加密的核心用途不是"加密通信"，而是**数字签名**——用私钥签名证明"这是我发的"，别人用公钥验证。

#### 2.2 为什么是 ECDSA？

以太坊和 Bitcoin 都选择了 **ECDSA（椭圆曲线数字签名算法）**，原因如下：

- **密钥短，安全性高**：256 位 ECDSA 密钥的安全性 ≈ 3072 位 RSA 密钥。私钥仅 32 字节，非常适合链上存储和传输。
- **签名体积小**：ECDSA 签名约 64-65 字节（r+s+v），RSA 签名动辄 256-512 字节。每字节在链上都是 gas 成本。
- **计算效率高**：椭圆曲线上的点乘比 RSA 的大数模幂运算快得多，验证更省 gas。
- **经过充分验证**：secp256k1 曲线自 Bitcoin 2009 年上线以来，经受住了十几年真实攻击考验。

#### 2.3 secp256k1 曲线参数

以太坊和 Bitcoin 使用 **secp256k1** 曲线，定义在有限域 F_p 上：

```
曲线方程：y² = x³ + 7   (即 a=0, b=7)

p  = 2²⁵⁶ - 2³² - 2⁹ - 2⁸ - 2⁷ - 2⁶ - 2⁴ - 1
   = FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFE FFFFFC2F

n  = FFFFFFFF FFFFFFFF FFFFFFFF FFFFFFFE BAAEDCE6 AF48A03B BFD25E8C D0364141
     (曲线阶，即生成点 G 的循环子群大小)

G  = (79BE667E F9DCBBAC 55A06295 CE870B07 029BFCDB 2DCE28D9 59F2815B 16F81798,
      483ADA77 26A3C465 5DA4FBFC 0E1108A8 FD17B448 A6855419 9C47D08F FB10D4B8)
     (生成点：曲线上一个固定的基点)
```

几个关键数字：
- **私钥**：一个 256 位随机数，范围 [1, n-1]，Hex 长度 64 字符
- **公钥**：椭圆曲线上一个点 (x, y)，Hex 长度 128 字符（未压缩）
- **地址**：20 字节（40 Hex 字符），从公钥推导

#### 2.4 公钥 → 地址的推导过程

这是面试高频问题：

```
1. 生成私钥（256 位随机数）
   私钥: 0x18e14a7b6a307f426a94f8114701e7c8e774e7f9a47e2c2035db29a206321725

2. 椭圆曲线乘法：公钥 = 私钥 × G
   公钥: (0x50863ad64a...（x坐标）, 0xa83d5cbb...（y坐标）)

3. 拼接 x 和 y 坐标（未压缩格式: 0x04 || x || y）
   未压缩公钥: 0x04 || 64字节x || 64字节y = 130 字符 hex

4. keccak256(未压缩公钥) → 32 字节哈希
   哈希: 0x9a4c...7f8b（64 hex 字符）

5. 取最后 20 字节 → 地址
   地址: 0x9a4c...（40 hex 字符）
```

```javascript
// 用 ethers.js 演示完整推导
const { ethers } = require("ethers");

// 1. 生成密钥对
const wallet = ethers.Wallet.createRandom();
console.log("私钥:", wallet.privateKey);  // 64 hex 字符 = 32 字节
console.log("公钥:", wallet.publicKey);   // 128 hex 字符 = 64 字节 (未压缩)
console.log("地址:", wallet.address);     // 40 hex 字符 = 20 字节

// 地址推导原理:
// address = keccak256(publicKey).slice(-20) 的后 20 字节
// ethers 自动做了: pubKey → keccak256 → last 20 bytes → checksum → address

// 2. 签名
const message = "Hello Web3";
const signature = await wallet.signMessage(message);
// 65 字节: r (32B) + s (32B) + v (1B)

// 3. 验证
const recoveredAddress = ethers.verifyMessage(message, signature);
console.log(recoveredAddress === wallet.address); // true
```

#### 2.5 为什么"私钥丢了就没了"——数学原理

私钥是 256 位随机数，搜索空间是 2^256：

```
2^256 = 115,792,089,237,316,195,423,570,985,008,687,907,853,269,984,665,640,564,039,457,584,007,913,129,639,936

≈ 1.16 × 10^77
```

对比：
- 可观测宇宙的原子数：~10^80
- 地球上沙粒数：~10^18
- 私钥空间：接近宇宙原子数量级

**暴力猜私钥比在宇宙中找特定一颗沙粒还难。** 没有后门、没有恢复机制、没有"我忘了密码"。私钥就是你资产的唯一凭证——这就是去中心化的代价：**绝对所有权 = 绝对责任**。

---

### 3. 数字签名 (Digital Signature)

数字签名是区块链中最核心的密码学操作。每一笔链上交易都必须有有效签名。

#### 3.1 签名的三个步骤

```
签名流程:
  ┌──────────┐      ┌──────────────┐      ┌──────────────┐
  │ 1. Hash  │ ──→  │  2. Sign     │ ──→  │ 3. Verify    │
  │          │      │              │      │              │
  │ 消息 m   │      │ σ = Sign(d,  │      │ Verify(Q, m, │
  │ → h=H(m)│      │  h)          │      │  σ) → ✔/✘    │
  └──────────┘      └──────────────┘      └──────────────┘
    输入: 任意          输入: 私钥d + 哈希h     输入: 公钥Q + 消息 + 签名
    输出: 32字节固定     输出: (r, s, v)         输出: true/false
```

**为什么需要先 hash？**
1. **效率**：ECDSA 只能签名 32 字节的数据。直接签大文件需要先压缩
2. **安全性**：哈希确保输入长度固定，防止某些针对原始签名的数学攻击
3. **完整性**：任何微小的消息改动都会导致完全不同的哈希，签名立即失效

#### 3.2 EIP-191：签名格式标准化

EIP-191 是以太坊签名消息的标准格式。它要求在签名前在消息前添加一个前缀：

```
签名内容 = "\x19Ethereum Signed Message:\n" + len(message) + message
最终签名 = sign(keccak256(签名内容))
```

**为什么加这个前缀？**

1. **防止跨链重放**：`\x19` 是比特币签名前缀的延续，确保以太坊签名不会在比特币等其他链上被误用
2. **防止签名钓鱼**：没有这个前缀，攻击者可以诱导用户在不知情的情况下签署一笔交易（因为交易数据的哈希和普通消息的哈希可能碰巧相同）
3. **人可读**："Ethereum Signed Message:\n32" 让用户在使用钱包签名时能看清楚正在签的是什么

```solidity
// 链上签名验证 — EIP-191 格式
contract SignatureVerifier {
    // 注意：用 OZ 的 ECDSA 或 MessageHashUtils 更安全，这里演示原理
    // import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";

    function verify(
        address _signer,
        bytes32 _messageHash,
        bytes memory _signature
    ) public pure returns (bool) {
        // EIP-191: 构造以太坊签名消息
        bytes32 ethSignedMessageHash = keccak256(
            abi.encodePacked("\x19Ethereum Signed Message:\n32", _messageHash)
        );

        // 从签名中恢复出签名者地址
        address recovered = recoverSigner(ethSignedMessageHash, _signature);
        return recovered == _signer;
    }

    function recoverSigner(
        bytes32 _ethSignedMessageHash,
        bytes memory _signature
    ) internal pure returns (address) {
        // 解析签名: r(32B) + s(32B) + v(1B)
        bytes32 r;
        bytes32 s;
        uint8 v;

        assembly {
            r := mload(add(_signature, 32))
            s := mload(add(_signature, 64))
            v := byte(0, mload(add(_signature, 96)))
        }

        // Solidity 的 ecrecover 预编译
        // ⚠️ 注意：ecrecover 不检查 s 的范围（signature malleability）
        // 生产环境必须用 OpenZeppelin 的 ECDSA.tryRecover
        return ecrecover(_ethSignedMessageHash, v, r, s);
    }
}
```

#### 3.3 EIP-712：结构化签名

EIP-191 只能签 raw hash，用户看到的是乱码。**EIP-712** 引入了"类型化数据签名"——用户签名时钱包会显示可读的字段名和值。

```solidity
// EIP-712 结构化签名（OpenZeppelin + ethers.js）

// ============ 合约端 ============
import "@openzeppelin/contracts/utils/cryptography/EIP712.sol";
import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";

contract PermitToken is EIP712 {
    using ECDSA for bytes32;

    bytes32 private constant PERMIT_TYPEHASH = keccak256(
        "Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)"
    );

    mapping(address => uint256) public nonces;

    constructor() EIP712("MyToken", "1") {}

    function permit(
        address owner,
        address spender,
        uint256 value,
        uint256 deadline,
        bytes memory signature
    ) external {
        require(block.timestamp <= deadline, "expired");

        bytes32 structHash = keccak256(
            abi.encode(PERMIT_TYPEHASH, owner, spender, value, nonces[owner]++, deadline)
        );

        bytes32 digest = _hashTypedDataV4(structHash);
        address signer = digest.recover(signature);

        require(signer == owner, "invalid signature");
        // ... 执行授权逻辑
    }
}
```

**EIP-712 的优势：**

| 对比 | EIP-191 | EIP-712 |
|------|---------|---------|
| 用户看到 | 一串 hex 哈希 | 结构化字段和值 |
| 抗钓鱼 | 较弱（哈希不透明） | 强（钱包显示完整上下文） |
| 域名绑定 | 无 | `EIP712("MyToken", "1")` 绑定合约 |
| 典型用途 | 登录认证 | Gasless 交易、Permit、订单签名 |
| chainId | 不包含 | 包含（防跨链重放） |

> **实际场景**：Uniswap 的 Permit2、OpenSea 的 Seaport 订单、ERC-2612 Permit 都使用 EIP-712。用户签名时 Metamask 会弹出结构化的确认窗口，而非一串无意义的 hex。

---

### 4. Merkle Tree

```solidity
contract MerkleAirdrop {
    bytes32 public merkleRoot;
    mapping(address => bool) public claimed;

    function claim(
        uint256 amount,
        bytes32[] calldata proof
    ) external {
        require(!claimed[msg.sender], "Already claimed");

        // 叶子节点 = keccak256(address + amount)
        bytes32 leaf = keccak256(
            abi.encodePacked(msg.sender, amount)
        );

        require(
            verifyProof(proof, merkleRoot, leaf),
            "Invalid proof"
        );

        claimed[msg.sender] = true;
        // 转账 amount
    }

    function verifyProof(
        bytes32[] memory proof,
        bytes32 root,
        bytes32 leaf
    ) internal pure returns (bool) {
        bytes32 computedHash = leaf;
        for (uint256 i = 0; i < proof.length; i++) {
            // 按字典序排序再拼接，确保确定性
            if (computedHash < proof[i]) {
                computedHash = keccak256(
                    abi.encodePacked(computedHash, proof[i])
                );
            } else {
                computedHash = keccak256(
                    abi.encodePacked(proof[i], computedHash)
                );
            }
        }
        return computedHash == root;
    }
}
```

> ⚠️ 生产环境请使用 OpenZeppelin 的 `MerkleProof` 库，它包含了双哈希叶子（防第二原像攻击）和多元素证明（MultiProof）。

---

## 核心原理

### ECDSA 签名的完整数学推导

ECDSA（Elliptic Curve Digital Signature Algorithm）在以太坊中使用 secp256k1 曲线。签名的生成和验证本质上是有限域上的模运算，理解其数学基础才能真正掌握签名可锻性（malleability）和签名恢复的根因。

**签名生成**（由私钥持有者执行）：

给定：私钥 `d`，消息哈希 `z`（32字节），曲线阶 `n`，生成点 `G`

1. 选择随机数 `k` ∈ [1, n-1]（必须是密码学安全的随机数！）
2. 计算椭圆曲线点 `(x₁, y₁) = k × G`
3. 计算 `r = x₁ mod n`（若 r=0 则返回步骤1）
4. 计算 `s = k⁻¹(z + r·d) mod n`（若 s=0 则返回步骤1）
5. 签名为 `(r, s)`，以太坊额外附加 `v = 27 + (y₁ mod 2)` 用于公钥恢复

> ⚠️ **随机数 k 的安全性至关重要**：如果两个签名使用了相同的 k 值，攻击者可以直接推导出私钥。2010 年 Sony PS3 的 ECDSA 私钥泄露就是因为这个原因。2013 年 Android 的 Bitcoin 钱包也因为随机数生成器的 bug 导致私钥泄露。

**签名验证方程**：

给定公钥 `Q = d × G`，签名 `(r, s)`：
1. 计算 `w = s⁻¹ mod n`
2. 计算 `u₁ = z·w mod n`，`u₂ = r·w mod n`
3. 计算点 `(x₁, y₁) = u₁×G + u₂×Q`
4. 若 `r ≡ x₁ (mod n)`，签名有效

**签名可锻性（Signature Malleability）**：

同一个消息可以生成两个不同的有效签名 `(r, s)` 和 `(r, n-s)`：
```
验证方程：s⁻¹(z×G + r×Q) 与 (n-s)⁻¹(z×G + r×Q)
会恢复出两个不同的点，但都满足验证条件（因为椭圆曲线关于 x 轴对称）
```

EIP-2 通过要求 `s ≤ n/2`（取较小的 s 值）来消除这种可锻性。Solidity 的 `ecrecover` 不检查此约束，所以链上验证签名时必须显式检查。

### Keccak-256 vs SHA-256：海绵结构 vs Merkle-Damgård

以太坊选择 Keccak-256 而非 SHA-256 不仅是历史原因，更涉及底层哈希结构的设计哲学：

```mermaid
graph TD
    subgraph SHA256["SHA-256 (Merkle-Damgård)"]
        A1[消息块1] --> C1[压缩函数]
        A2[消息块2] --> C2[压缩函数]
        C1 -->|链接值| C2
        C2 --> D1[256位输出]
    end

    subgraph Keccak["Keccak-256 (海绵结构)"]
        B1[消息吸收] --> S1[状态置换<br/>1600位]
        S1 --> S2[f: 24轮迭代<br/>θ, ρ, π, χ, ι]
        S2 --> E1[挤压输出]
        E1 --> D2[256位输出]
    end

    style SHA256 fill:#1a1a2e,color:#fff
    style Keccak fill:#1a1a2e,color:#fff
```

SHA-256 使用 Merkle-Damgård 结构——分块处理，可能存在长度扩展攻击（length extension attack）。Keccak-256 使用**海绵结构（sponge construction）**——消息被"吸收"进一个 1600 位状态，经过 24 轮置换（由 θ, ρ, π, χ, ι 五个子步骤组成），然后"挤压"输出。

海绵结构的关键优势：对长度扩展攻击免疫，且速率（rate）和容量（capacity）的分离允许在不同安全级别之间灵活切换（SHA3-224/256/384/512 共享相同的置换函数，仅参数不同）。

### Merkle Tree 的密码学安全边界

Merkle Proof 之所以只需 O(log n) 个节点即可验证，在于哈希函数的**抗原像性**：攻击者无法找到两个不同的叶子集产生相同的 Merkle Root。

叶子的哈希 `leaf = keccak256(data)` 提供了**第二原像抗性**（second preimage resistance）。但若使用 `abi.encodePacked` 拼接叶子数据（而非 `keccak256` 先做单个哈希），则存在"兄弟节点伪造"攻击——攻击者可以将两个相邻叶子值拼接成单个值来伪造证明。这就是为什么 OpenZeppelin 的 MerkleProof 库使用**双哈希**：`leaf = keccak256(keccak256(data))`。

```mermaid
graph TD
    Root["Root: H(H₀₁ + H₂₃)"] --> H01["H₀₁: H(H₀ + H₁)"]
    Root --> H23["H₂₃: H(H₂ + H₃)"]
    H01 --> H0["H₀: H(data₀)"]
    H01 --> H1["H₁: H(data₁)"]
    H23 --> H2["H₂: H(data₂)"]
    H23 --> H3["H₃: H(data₃)"]

    H0 -.->|Merkle Proof<br/>for data₀| P1["✓ H₁ (兄弟)"]
    H23 -.->|Merkle Proof<br/>for data₀| P2["✓ H₂₃ (路径)"]

    style Root fill:#4ade80,color:#000
    style H0 fill:#fbbf24,color:#000
    style P1 fill:#60a5fa,color:#000
    style P2 fill:#60a5fa,color:#000
```

验证 data₀ 的 Merkle Proof 只需 **H₁**（兄弟节点）和 **H₂₃**（路径上的互补节点）——仅 2 个哈希节点即可验证 4 个叶子，O(log₂ n)。

---

## 面试痛点与核心逻辑

1. **为什么以太坊用 keccak256 而不是 SHA-256？**
   → 历史原因：以太坊设计时 SHA-3 标准尚未最终确定，所以用的是 NIST 竞赛冠军 Keccak 的原始版本（padding 规则不同）
   → 技术原因：海绵结构天然免疫长度扩展攻击
   → 实际影响：在 Solidity 中 `keccak256` 比 `sha256` 更省 gas

2. **私钥丢了怎么办？**
   → 丢了就是丢了，没有任何恢复机制
   → 搜索空间 2^256 ≈ 1.16×10^77，暴力破解在热寂之前都不可能
   → 这就是去中心化的代价：**绝对所有权 = 绝对责任**
   → 实践建议：助记词离线保存（钢板/纸），硬件钱包，多签

3. **ECDSA 签名的 malleability 问题**
   → 同一个消息可以有两个有效签名（s 和 n-s）
   → Ethereum 通过 EIP-2 限制 s 的范围（s ≤ n/2）解决
   → 链上验证签名时如果用 `ecrecover` 必须手动检查
   → 推荐用 OpenZeppelin 的 `ECDSA.tryRecover`，它自动做了这一检查

4. **Merkle Proof 为什么是 O(log n)？**
   → 只需要提供从叶子到根的路径上的兄弟节点
   → 树高 h = log₂(n)，最多需要 h 个节点
   → 对 100 万地址的空投，只需 ~20 个哈希（而非 100 万个）

5. **EIP-191 vs EIP-712 怎么选？**
   → EIP-191：简单场景（登录认证、一次性签名），数据是 hash
   → EIP-712：需要用户可读确认（Permit、订单、多参数签名）
   → EIP-712 绑定 domain + chainId，天然防跨链重放

6. **为什么地址是从公钥推导的，不能直接从私钥推导？**
   → 实际上可以——地址 = keccak256(私钥 × G) 的后 20 字节
   → 但公钥是可公开传递的中间产物，概念上"私钥→公钥→地址"更清晰
   → 且压缩公钥/未压缩公钥的区分在推导中产生影响

## 参考资料

- [Ethereum Cryptography](https://ethereum.org/en/developers/docs/accounts/#cryptography) — 以太坊官方文档：账户与密码学基础
- [SEC 1: Elliptic Curve Cryptography](https://www.secg.org/sec1-v2.pdf) — SECG 发布的椭圆曲线密码学标准，定义 secp256k1 参数
- [BIP-32: Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) — HD 钱包标准，定义主密钥→子密钥派生机制
- [BIP-39: Mnemonic Code for Generating Deterministic Keys](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) — 助记词标准（12/24 个单词→种子）
- [Keccak Team](https://keccak.team/) — Keccak 算法官方页面，SHA-3 竞赛冠军（以太坊使用 keccak256 前身版本）
- [EIP-2: Homestead Hard-fork Changes](https://eips.ethereum.org/EIPS/eip-2) — 包含 ECDSA 签名 malleability 修复（限制 s 值范围）
- [EIP-191: Signed Data Standard](https://eips.ethereum.org/EIPS/eip-191) — 以太坊签名消息格式标准
- [EIP-712: Typed structured data hashing and signing](https://eips.ethereum.org/EIPS/eip-712) — 类型化数据签名标准
- [Merkle Proof Explanation (Vitalik's Blog)](https://vitalik.eth.limo/general/2022/11/19/proof_systems.html) — Vitalik 对数种证明系统（含 Merkle Proof）的对比讲解
