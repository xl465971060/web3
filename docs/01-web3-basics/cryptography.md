# 密码学基础

## 背景与痛点

区块链的安全完全建立在密码学之上。没有中心化机构背书，如何证明"这笔交易是我发起的"、"这个资产属于我"？

密码学提供了三个关键能力：
- **身份认证**：公钥密码学
- **完整性验证**：哈希函数
- **不可否认性**：数字签名

## 核心模块

### 1. 哈希函数 (Hash)

特性：确定性、单向性、抗碰撞、雪崩效应

```python
import hashlib

# SHA-256 (Bitcoin 使用)
data = b"Hello, Blockchain"
hash_result = hashlib.sha256(data).hexdigest()
# 输出: 固定 256 位 (64 字符 hex)

# Keccak-256 (Ethereum 使用)
# solidity: keccak256(abi.encodePacked("hello"))
# 与 SHA3-256 略有不同 (padding 规则)

# 哈希的应用场景
# 1. 地址生成
# 2. Merkle Tree
# 3. 交易 ID
# 4. 工作量证明
```

```solidity
// Solidity 中的哈希
contract HashDemo {
    function demo() public pure returns (bytes32) {
        // keccak256 哈希
        return keccak256(abi.encodePacked("hello"));
        
        // sha256 (Bitcoin 兼容)
        // return sha256(abi.encodePacked("hello"));
    }
    
    // 哈希碰撞风险
    // 两个不同的输入产生相同的哈希
    // SHA-256: 2^128 次操作（生日攻击）
    // 实际不可能
}
```

### 2. 非对称加密 (Asymmetric Encryption)

```javascript
// ECDSA (Elliptic Curve Digital Signature Algorithm)
// 以太坊使用 secp256k1 曲线

const { ethers } = require("ethers");

// 1. 生成密钥对
const wallet = ethers.Wallet.createRandom();
console.log("私钥:", wallet.privateKey);  // 64 hex 字符
console.log("公钥:", wallet.publicKey);   // 128 hex 字符
console.log("地址:", wallet.address);     // 20 字节 (40 hex 字符)

// 地址推导: keccak256(publicKey) 的后 20 字节

// 2. 签名
const message = "Hello Web3";
const signature = await wallet.signMessage(message);
// signature = r (32B) + s (32B) + v (1B) = 65 字节

// 3. 验证
const recoveredAddress = ethers.verifyMessage(message, signature);
console.log(recoveredAddress === wallet.address); // true
```

### 3. 数字签名 (Digital Signature)

```solidity
// 链上签名验证
contract SignatureVerifier {
    function verify(
        address _signer,
        bytes32 _messageHash,
        bytes memory _signature
    ) public pure returns (bool) {
        // EIP-191 格式
        bytes32 ethSignedMessageHash = keccak256(
            abi.encodePacked("\x19Ethereum Signed Message:\n32", _messageHash)
        );
        
        // 从签名恢复地址
        address recovered = ethSignedMessageHash.recover(_signature);
        return recovered == _signer;
    }
    
    // EIP-712 类型化签名（更安全）
    // 防止签名重放和钓鱼
}
```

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

## 面试痛点与核心逻辑

1. **为什么以太坊用 keccak256 而不是 SHA-256？**
   → 历史原因：以太坊设计时 SHA-3 标准尚未最终确定
   → keccak256 是 SHA-3 前身，padding 规则不同

2. **私钥丢了怎么办？**
   → 丢了就是丢了，没有任何恢复机制
   → 这就是去中心化的代价：绝对所有权 = 绝对责任

3. **ECDSA 签名的 malleability 问题**
   → 同一个消息可以有两个有效签名 (s 和 n-s)
   → Ethereum 通过 EIP-2 限制 s 的范围解决

4. **Merkle Proof 为什么是 O(log n)？**
   → 只需要提供从叶子到根的路径上的兄弟节点
   → 树高 h = log₂(n)，最多需要 h 个节点

## 参考资料

- [Ethereum Cryptography](https://ethereum.org/en/developers/docs/accounts/#cryptography) — 以太坊官方文档：账户与密码学基础
- [SEC 1: Elliptic Curve Cryptography](https://www.secg.org/sec1-v2.pdf) — SECG 发布的椭圆曲线密码学标准，定义 secp256k1 参数
- [BIP-32: Hierarchical Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) — HD 钱包标准，定义主密钥→子密钥派生机制
- [BIP-39: Mnemonic Code for Generating Deterministic Keys](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) — 助记词标准（12/24 个单词→种子）
- [Keccak Team](https://keccak.team/) — Keccak 算法官方页面，SHA-3 竞赛冠军（以太坊使用 keccak256 前身版本）
- [EIP-2: Homestead Hard-fork Changes](https://eips.ethereum.org/EIPS/eip-2) — 包含 ECDSA 签名 malleability 修复（限制 s 值范围）
- [Merkle Proof Explanation (Vitalik's Blog)](https://vitalik.eth.limo/general/2022/11/19/proof_systems.html) — Vitalik 对数种证明系统（含 Merkle Proof）的对比讲解
