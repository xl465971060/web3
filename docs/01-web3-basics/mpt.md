# MPT 树详解：Merkle Patricia Trie

## 背景与痛点

在传统数据库中，验证"某个数据是否存在"需要信任数据库服务提供者。在去中心化的区块链网络中，这是一个致命问题——你无法信任任何一个全节点返回的数据，因为它可能是恶意节点或硬件故障导致的错误数据。

以太坊需要一个数据结构，能同时满足以下需求：

1. **可验证性**：轻客户端无需下载整个状态，就能验证某个账户的余额
2. **高效更新**：每次状态变更（如转账）只需更新少量节点，而非重建整个树
3. **唯一性**：相同的状态必然生成相同的根哈希——这是共识的基础
4. **增量证明**：能生成紧凑的 Merkle Proof 证明某个键值对存在

MPT（Merkle Patricia Trie）正是为满足这四个需求而设计的数据结构。它融合了 Merkle Tree 的哈希验证能力和 Patricia Trie 的前缀压缩能力，是以太坊状态存储的基石。

> 一句话总结：**MPT = Merkle Tree 的密码学安全性 + Patricia Trie 的存储效率 + 以太坊定制的编码规则。**

## 核心模块

### 1. 三种基础数据结构对比

在理解 MPT 之前，需要先理解它融合的三种数据结构：

#### Merkle Tree（默克尔树）

Merkle Tree 是一棵二叉树，每个叶节点是数据块的哈希，每个非叶节点是其两个子节点哈希拼接后的哈希。

```
         Root = hash(H1 + H2)
         /                    \
    H1 = hash(A+B)       H2 = hash(C+D)
    /        \            /        \
  hash(A)  hash(B)    hash(C)  hash(D)
```

**优点**：
- 只需提供少数节点（log₂N 个）就能证明某个数据在树中（Merkle Proof）
- 任何数据修改都会改变根哈希

**缺点**：
- 无法按 key 快速查找（需要遍历所有叶节点）
- 新增/删除节点需要重建整棵树
- 不支持范围查询和前缀查询

#### Patricia Trie（前缀压缩字典树）

Patricia Trie 是标准 Trie（字典树）的优化版，将只有一个子节点的路径压缩为一个节点，减少存储空间。

```
标准 Trie:                    Patricia Trie:
  root                        root
   |                            |
   a                            ab
   |                           /  \
   b                          c    s
  / \                         |    |
 c   s                      "abc" "abs"
 |   |
"abc" "abs"
```

**优点**：
- 按 key 快速查找（O(key_length)）
- 前缀压缩节省空间
- 支持前缀查询

**缺点**：
- 没有哈希验证能力（无法生成加密证明）
- 无法防篡改

#### MPT = Merkle Tree + Patricia Trie

MPT 将 Merkle Tree 的哈希机制嵌入 Patricia Trie 的每个节点中：

```
MPT 节点 = Trie 节点（带 key 前缀信息） + 哈希指针（防篡改 + 可验证）
```

### 2. MPT 的三种节点类型

MPT 定义了三种节点类型，每种都有不同的结构和用途：

#### 2.1 叶节点 (Leaf Node)

存储键值对的最终数据。包含路径的剩余部分和对应的值。

```
结构: [prefix, partialPath, value]

prefix = 0x20 (表示叶节点，剩余路径长度为偶数)
      或 0x30 (表示叶节点，剩余路径长度为奇数，用 0 补齐)

示例:
Key: "0xaabbcc"
Value: "100 ETH"
节点: [0x20, "aabbcc", "100 ETH"]
```

```text
          RootHash
              |
          [Leaf Node]
     partialPath: "aabbcc"
     value: "100 ETH"
     hash: keccak(rlp([0x20, nibbles("aabbcc"), "100 ETH"]))
```

> **叶节点示意图**：叶节点存储完整的剩余路径（`partialPath`）和对应的值。其哈希 = keccak(RPL 编码后的 [prefix, path, value])。

#### 2.2 扩展节点 (Extension Node)

当 Trie 中某条路径只有一个分支时，压缩该路径以节省空间。包含共享的前缀路径和一个指向子节点的哈希指针。

```
结构: [prefix, sharedPath, nextNodeHash]

prefix = 0x00 (表示扩展节点，路径长度为偶数)
      或 0x10 (表示扩展节点，路径长度为奇数)

示例: 
共享前缀 "0xaabb" 下有多个子节点
扩展节点: [0x00, "aabb", hash(BranchNode)]
```

```text
       RootHash
           |
       [Extension Node]
    sharedPath: "aabb"
    nextNode: hash(Branch)
           |
       [Branch Node]
    /  /  |  \  ... 16 children
   c  d   e  f
```

> **扩展节点示意图**：当路径 `aabb` 是多个 key 的公共前缀时，用一个扩展节点压缩这段路径，其 `nextNode` 指向后续的分支节点。这大幅减少了树的高度。

#### 2.3 分支节点 (Branch Node)

包含 17 个元素的数组：16 个十六进制字符（0-f）的子节点指针 + 1 个可选的 value（当分支节点本身也是一个完整 key 的终点时）。

```
结构: [child0, child1, ..., child15, value]

示例:
Branch Node:
  child[0] = null
  child[1] = hash(Leaf "0xaabbc1")
  child[2] = hash(Leaf "0xaabbc2")
  ...
  child[15] = hash(Extension "0xaabbcf")
  value = null (该分支本身不是 key 的终点)
```

```text
              [Branch Node]
   0    1       2    ...  15    value
  null  Leaf   Leaf      Ext    null
         |       |         |
     "0xaabbc1" "0xaabbc2" "0xaabbcf..."
```

> **分支节点示意图**：17 个槽位——前 16 个对应十六进制字符 0-f，每个指向一个子节点；第 17 个槽位存 value。如果某个 key 恰好终止于这个分支节点（如 key=`0xaabb`，剩余路径为空），value 槽位就不为空。

### 3. 以太坊的四种 MPT 树

以太坊维护四种不同的 MPT 树，分别存储不同类型的数据：

```mermaid
graph TD
    BLOCK["Block Header"] --> STATE["stateRoot"]
    BLOCK --> TX["transactionsRoot"]
    BLOCK --> RECEIPT["receiptRoot"]
    STATE --> STORAGE["contractStorageRoot (in each account)"]

    STATE -->|"Global State Trie"| ACCOUNTS["All account states"]
    STORAGE -->|"Per-contract Storage Trie"| SLOTS["Contract storage slots"]
    TX -->|"Per-block Transaction Trie"| TXS["Block transactions"]
    RECEIPT -->|"Per-block Receipt Trie"| LOGS["Tx receipts and logs"]
```

> **四种 MPT 树的关系**：区块头包含三个根哈希（stateRoot、transactionsRoot、receiptRoot）。State Trie 是全局唯一的，存储所有账户；每个合约账户的 storageRoot 指向其专属的 Storage Trie。Transaction Trie 和 Receipt Trie 是每个区块独立的。

| 树类型 | 生命周期 | Key | Value | 用途 |
|--------|---------|-----|-------|------|
| **State Trie** | 全局唯一，持续更新 | keccak(address) | RLP(nonce, balance, storageRoot, codeHash) | 存储所有账户的状态 |
| **Storage Trie** | 每个合约一个 | keccak(storageSlot) | RLP(storageValue) | 存储合约的持久化变量 |
| **Transaction Trie** | 每个区块一个 | 交易在区块中的索引 | RLP(transaction) | 记录本区块所有交易 |
| **Receipt Trie** | 每个区块一个 | 交易在区块中的索引 | RLP(receipt) | 记录每笔交易的执行结果 |

**Query 路径示例：查询合约的某个 storage slot**

```
1. 查 State Trie: key = keccak(contractAddress)
   → 获取 nonce, balance, codeHash, storageRoot

2. 查 Storage Trie (以 storageRoot 为根):
   key = keccak(uint256 slot)    // 如 slot 0 → keccak(0x00..00)
   → 获取存储值 (如代币余额)
```

### 4. MPT 的编码规则

MPT 使用三种编码方式，这是理解 MPT 的关键细节：

| 编码 | 全称 | 用途 | 示例 |
|------|------|------|------|
| **Raw** | 原始字节 | 用户输入的原始 key | `0xabcd` |
| **Hex** (HP) | Hex-Prefix 编码 | 将字节转为半字节序列 + 节点类型前缀 | `[1, 0, 10, 11, 12, 13]` |
| **Compact** | 压缩编码 | 将 Hex 编码的 nibble 序列压回字节 | `0x1abcd0` |

```javascript
// 编码流程 (简化):
// Key: "0xabcd" (2 字节 → 4 个 nibble: a, b, c, d)
// 
// Step 1: Raw → Hex
//   nibbles = [a, b, c, d]
// 
// Step 2: Hex → HP (加上前缀)
//   叶节点: prefix = 0x20 (偶数长度) → [2, 0, a, b, c, d]
//   扩展节点: prefix = 0x00 (偶数长度) → [0, 0, a, b, c, d]
//
// Step 3: HP → Compact (nibble 对打包为字节)
//   叶节点: [0x20, 0xab, 0xcd]
//   扩展节点: [0x00, 0xab, 0xcd]
```

### 5. MPT 的更新过程

当一笔交易改变状态时，MPT 不是"修改"原有节点，而是创建新节点——这称为**写时复制 (Copy-on-Write)**：

```text
更新前:                        更新后:
    Root(v0)                      Root(v1) ← 新根哈希
    /      \                      /      \
  A(v0)   B(v0)                A(v1)   B(v0)
  /   \                        /   \   (复用!未改变的分支完全不变)
 C     D                     C'    D
(修改C)                      (新节点)
```

> **写时复制机制**：只有从根到被修改叶节点的路径上的节点需要重新创建，其余节点通过哈希指针直接复用。这是以太坊能高效处理状态变更的关键——每次交易只影响 O(log N) 个节点。

## 核心原理

### 状态证明 (State Proof / Merkle Proof)

MPT 最重要的应用是生成**状态证明**——轻客户端可以验证某个键值对存在于当前状态中，无需信任任何全节点。

**Merkle Proof 的验证过程：**

```mermaid
sequenceDiagram
    participant LC as Light Client
    participant FN as Full Node

    LC->>FN: Query: balance of 0xAlice?
    FN->>FN: Traverse State Trie
    FN->>LC: value + Merkle Proof (branch nodes)
    LC->>LC: Verify: keccak(proof) equals stateRoot?
    LC->>LC: If yes, value is authentic
    Note over LC: No trust needed!
```

> **状态证明流程**：轻客户端请求数据时，全节点返回数据值 + 从叶节点到根的路径上所有兄弟节点哈希。轻客户端逐级计算哈希，最终与区块头中的 stateRoot 比对——匹配则证明数据真实。

**证明的数学原理：**

```
stateRoot = H(
  H(
    H(Leaf(0xAlice) + sibling_1) + sibling_2
  ) + sibling_3
  ...
)

// 验证者需要：
// 1. 目标叶节点的数据 (key=0xAlice, value=100 ETH)
// 2. 路径上每个兄弟节点的哈希 (sibling_1, sibling_2, ...)
// 3. 区块头中的 stateRoot

// 验证逻辑：从叶节点向根逐级哈希，与 stateRoot 比对
// 复杂度：O(log N)，只需 log N 个哈希运算
```

**Proof 的结构（EIP-1186 `eth_getProof`）：**

```json
{
  "address": "0xAlice",
  "accountProof": [
    "0xf90211a...",  // RLP 编码的路径节点 (Branch/Extension/Leaf)
    "0xf90211b...",
    "..."
  ],
  "balance": "0x56bc75e2d63100000",
  "codeHash": "0xc5d246...",
  "nonce": "0x5",
  "storageHash": "0x56e81f...",
  "storageProof": [
    {
      "key": "0x0",
      "value": "0x1234",
      "proof": ["0xf902...", "..."]
    }
  ]
}
```

### 用 ethers.js 获取和验证 Proof

```javascript
const { ethers } = require("ethers");

async function getAndVerifyProof() {
  const provider = new ethers.JsonRpcProvider("https://eth.llamarpc.com");

  // 1. 获取某个地址在当前区块的账户证明 (EIP-1186)
  const address = "0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984"; // UNI token
  const blockTag = "latest";

  // eth_getProof 是底层 RPC 调用，ethers.js v6 不直接封装
  // 需要直接调用 RPC
  const proof = await provider.send("eth_getProof", [
    address,
    ["0x0"],   // 要验证的 storage slot (如 slot 0 一般是代币总量等)
    blockTag,
  ]);

  console.log("Balance:", ethers.formatEther(BigInt(proof.balance)));
  console.log("Nonce:", parseInt(proof.nonce, 16));
  console.log("Code Hash:", proof.codeHash);
  console.log("Account proof nodes:", proof.accountProof.length);

  // 2. 查看 storage proof
  if (proof.storageProof.length > 0) {
    const storageSlot = proof.storageProof[0];
    console.log("Storage slot key:", storageSlot.key);
    console.log("Storage slot value:", BigInt(storageSlot.value).toString());
    console.log("Storage proof nodes:", storageSlot.proof.length);

    // 验证：slot 0 的值为 0 表示"不存在"或确实为 0
    // 非零值表示该 slot 存储了数据
  }

  // 3. 验证 proof 的核心逻辑 (简化版)
  // 实际验证需要实现 RLP 解码 + MPT 节点解析
  // 这里展示验证的思路：
  function verifyProofBasic(proofNodes, rootHash) {
    // 从第一个节点（叶/扩展节点）开始
    // 逐层计算 keccak(rlp(node))
    // 检查最终计算出的哈希是否等于 rootHash
    //
    // 这是核心：proof 让你可以重建从叶到根的哈希链
    // 如果计算出的根哈希与 stateRoot 匹配 = 数据真实
    console.log("Verification logic: recompute hash chain from leaf to root");
    console.log("Target stateRoot:", rootHash);
    console.log("Number of proof nodes:", proofNodes.length);
  }

  return proof;
}

async function verifyStorageValue() {
  const provider = new ethers.JsonRpcProvider("https://eth.llamarpc.com");

  // 验证 USDC 合约中某个地址的余额
  const usdcAddress = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48";
  const userAddress = "0x47ac0Fb4F2D84898e4D9E7b4DaB3C24507a6D503"; // Binance 7

  // ERC-20 余额存储规则：
  // slot = keccak256(userAddress + storageSlotIndex)
  // 其中 storageSlotIndex 是 mapping 在合约中的 slot 位置
  // 对于 mapping(address => uint256) balances 在 slot 0:
  const slot = ethers.solidityPackedKeccak256(
    ["address", "uint256"],
    [userAddress, 0n]   // 0 = mapping slot index
  );

  console.log("Computed storage slot:", slot);

  const proof = await provider.send("eth_getProof", [
    usdcAddress,
    [slot],
    "latest",
  ]);

  if (proof.storageProof.length > 0) {
    const value = proof.storageProof[0].value;
    // USDC 是 6 位小数
    console.log("USDC balance (raw):", BigInt(value).toString());
    console.log("USDC balance (formatted):",
      Number(BigInt(value)) / 1e6);
  }
}

getAndVerifyProof().catch(console.error);

// 同时运行 storage 验证
setTimeout(() => {
  verifyStorageValue().catch(console.error);
}, 1000);
```

### 为什么 MPT 能支撑轻客户端？

轻客户端（如手机钱包、浏览器扩展）的核心痛点是：**无法存储几百 GB 的全量状态，但又需要验证交易结果。**

MPT 解决了这个问题：

```
全节点存储:  所有 MPT 节点 (数百 GB)
轻客户端存储: 仅区块头 (stateRoot 等 4 个哈希，每区块约 500 字节)

轻客户端查询余额流程:
1. 向全节点请求: "0xAlice 的余额 + Merkle Proof"
2. 全节点返回: balance + accountProof (几个 RLP 编码的节点)
3. 轻客户端验证: keccak(keccak(...(proof_leaf)...)) == stateRoot
4. 如果匹配 → 余额可信，无需信任全节点
```

**信任模型转变：**

```
无 MPT → 必须信任全节点（"Don't trust, verify" 无法实现）
有 MPT → 只需要信任区块头（PoW/PoS 共识保护），验证由密码学保证
```

## 面试痛点与核心逻辑

### Q1: 为什么要用 MPT 而不是普通 Merkle Tree？

**核心逻辑**：普通 Merkle Tree 是静态的——新增/修改数据需要重建整棵树。以太坊每 12 秒产生一个新区块，每个区块包含数百笔交易，每笔交易都可能改变多个账户状态。如果用普通 Merkle Tree：

- 每次状态变更 → 重建整棵树 → O(N) 重哈希 → 不可接受的性能
- 无法按地址快速查找（Merkle Tree 是无序的）

MPT 的优势：
- 写时复制：只更新路径上的 O(log N) 个节点
- 地址作为 key：可快速定位到任意账户
- 前缀压缩：减少存储（Extension 节点）

### Q2: MPT 中四种树的根哈希为什么都在区块头中？

**核心逻辑**：区块头是轻客户端唯一需要下载和验证的数据。将四个根哈希放入区块头意味着：

- **stateRoot**：验证任意账户的余额/状态
- **transactionsRoot**：验证某笔交易是否在区块中
- **receiptRoot**：验证交易执行结果（如是否成功、生成了哪些日志）
- **storageRoot**（在账户中）：验证合约的存储变量

轻客户端只需要下载~500 字节的区块头，就可以独立验证任何链上数据。

### Q3: Extension 节点和 Leaf 节点看起来很像，怎么区分？

**核心逻辑**：区别在 HP 编码的 prefix（第一个 nibble）：

| Prefix | 含义 |
|--------|------|
| `0x0` | Extension, 剩余路径偶数长度 |
| `0x1` | Extension, 剩余路径奇数长度 |
| `0x2` | Leaf, 剩余路径偶数长度 |
| `0x3` | Leaf, 剩余路径奇数长度 |

前缀的第 0 位 = 0 表示 Extension，前缀的第 0 位 = 1 表示 Leaf。第 1 位表示路径长度的奇偶性。

### Q4: 状态过期 (State Expiry) 与 MPT 有什么关系？

**核心逻辑**：随着以太坊运行，State Trie 不断膨胀（即使有 SSTORE 退款机制）。Vitalik 提出的状态过期方案核心是：

- 将 State Trie 按时间分片，过期状态不再由全节点保存
- 用户需要"复活"过期账户时，提交 Merkle Proof 证明过去的状态
- MPT 的 Merkle Proof 能力是状态过期方案可行的前提

### Q5: eth_getProof 的 proof 数组为什么是 RLP 编码而不是 JSON？

**核心逻辑**：proof 数组中的每个元素是一个 RLP 编码的 MPT 节点。RLP 是以太坊的标准序列化格式，原因：

- **确定性**：同样的节点 → 同样的 RLP 字节 → 同样的哈希。JSON 对空格和 key 顺序不保证确定
- **紧凑**：RLP 编码比 JSON 紧凑得多（proof 节点通常几百到几千字节）
- **共识兼容**：EVM 内部使用 RLP 编码计算 stateRoot，proof 必须与之匹配

## 参考资料

- [Ethereum Patricia Tree Spec](https://ethereum.org/en/developers/docs/data-structures-and-encoding/patricia-merkle-trie/) — 以太坊官方 MPT 规范文档
- [Ethereum Yellow Paper - Appendix D](https://ethereum.github.io/yellowpaper/paper.pdf) — 黄皮书中 MPT 的正式数学定义
- [EIP-1186: RPC-Method to get Merkle Proofs](https://eips.ethereum.org/EIPS/eip-1186) — eth_getProof RPC 标准提案
- [Understanding the Ethereum Trie](https://medium.com/shyft-network/understanding-the-ethereum-trie-b1a3e88e741b) — MPT 编码和节点结构的深度解析
- [Ethereum State Trie Architecture Explained](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum) — Vitalik 博客：以太坊中的默克尔化
- [Light Client Protocol](https://ethereum.org/en/developers/docs/nodes-and-clients/light-clients/) — 以太坊轻客户端协议文档
- [RLP Encoding](https://ethereum.org/en/developers/docs/data-structures-and-encoding/rlp/) — RLP 编码规范
