# ENS（以太坊域名服务）

## 背景与痛点

ENS（Ethereum Name Service）是以太坊上最广泛采用的命名系统——将 `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045` 映射为 `vitalik.eth`。ENS 不仅是域名，更是去中心化身份（DID）的基础设施。常见痛点：

1. **解析链路不理解**：`alice.eth` → Resolver 合约 → 返回地址——但 Resolver 可以是任意合约，存在被替换为恶意合约的风险。
2. **反向解析的用途**：dApp 显示用户地址时想展示 ENS 域名而非 0x...——反向解析需要用户主动设置，非默认存在。
3. **子域名管理**：项目方想给每个用户分配 `user.project.eth` 子域名——Gas 成本和管理复杂度随用户数线性增长。
4. **跨链解析**：ENS 仅原生支持以太坊，解析其他链的地址需要自定义 Resolver 或 CCIP-Read（EIP-3668）。
5. **到期后的宽限期**：域名到期后有 90 天宽限期，期间原所有者可以续费但不能转移——用户界面需要清晰反映这些状态。

## 核心模块（含Demo代码）

### 正向解析 — Name → Address

```typescript
// ens-resolver.ts
import { ethers } from 'ethers';
import { ENS } from '@ensdomains/ensjs';

// 方式 1：ethers.js 原生支持（简单场景）
async function resolveENS_ethers(name: string): Promise<string | null> {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const address = await provider.resolveName(name);
  return address;
}

// 方式 2：ensjs 库（完整功能）
async function resolveENS_ensjs(name: string): Promise<ENSRecord | null> {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);
  const ens = new ENS();
  await ens.setProvider(provider);

  try {
    const record = await ens.getContentHash(name);
    const address = await ens.getAddr(name, 1); // coinType 60 = ETH

    // 同时获取多种记录
    const [ethAddress, btcAddress, textRecords] = await Promise.all([
      ens.getAddr(name, 60),       // ETH
      ens.getAddr(name, 0),        // BTC
      ens.getText(name, 'avatar'), // 头像
      ens.getText(name, 'email'),  // 邮箱
      ens.getText(name, 'url'),    // 网址
    ]);

    return { name, ethAddress, btcAddress, textRecords };
  } catch {
    return null;
  }
}
```

### 反向解析 — Address → Name

```typescript
// reverse-resolver.ts
async function reverseResolve(address: string): Promise<string | null> {
  const provider = new ethers.JsonRpcProvider(process.env.RPC_URL);

  // ethers.js 内置支持
  const ensName = await provider.lookupAddress(address);
  return ensName;
}

// 批量反向解析（如 NFT 持有者列表）
async function batchReverseResolve(addresses: string[]): Promise<Map<string, string>> {
  const results = new Map<string, string>();

  // 并发查询但限制并发数
  const chunks = chunkArray(addresses, 10);
  for (const chunk of chunks) {
    const names = await Promise.allSettled(
      chunk.map(addr => provider.lookupAddress(addr))
    );
    chunk.forEach((addr, i) => {
      if (names[i].status === 'fulfilled' && names[i].value) {
        results.set(addr.toLowerCase(), names[i].value);
      }
    });
  }

  return results;
}

// 用户设置反向解析（合约交互）
async function setReverseRecord(address: string, ensName: string, signer: ethers.Signer) {
  // 1. 调用 ReverseRegistrar 的 setName
  const reverseRegistrar = new ethers.Contract(
    '0xa58E81fe9b61B5c3fE2AFD33CF304c454AbFc7Cb', // ReverseRegistrar
    ['function setName(string memory name) external returns (bytes32)'],
    signer
  );

  const tx = await reverseRegistrar.setName(ensName);
  await tx.wait();
  console.log(`Reverse record set: ${address} → ${ensName}`);
}
```

### 子域名注册与管理

```solidity
// SubdomainRegistrar.sol — 项目方子域名管理
pragma solidity ^0.8.19;

import {ENS} from "@ensdomains/ens-contracts/contracts/registry/ENS.sol";
import {ETHRegistrarController} from "@ensdomains/ens-contracts/contracts/ethregistrar/ETHRegistrarController.sol";

contract SubdomainRegistrar {
    ENS public immutable ens;
    bytes32 public immutable parentNode;
    bytes32 public immutable parentLabel;

    mapping(bytes32 => uint256) public expiryTimes;
    mapping(bytes32 => address) public owners;

    uint256 public constant YEAR_SECONDS = 365 days;
    uint256 public constant REGISTRATION_FEE = 0.01 ether;

    event SubdomainRegistered(bytes32 indexed node, address indexed owner, uint256 expiry);
    event SubdomainRenewed(bytes32 indexed node, uint256 newExpiry);

    constructor(address _ens, bytes32 _parentNode, bytes32 _parentLabel) {
        ens = ENS(_ens);
        parentNode = _parentNode;
        parentLabel = _parentLabel;
    }

    // 注册子域名
    function register(string calldata label, uint256 duration) external payable {
        require(duration >= 1 && duration <= 10, "Invalid duration");
        require(msg.value == REGISTRATION_FEE * duration, "Incorrect fee");

        bytes32 labelHash = keccak256(abi.encodePacked(label));
        bytes32 node = keccak256(abi.encodePacked(parentNode, labelHash));

        // 确保域名可用
        require(ens.owner(node) == address(0), "Already registered");
        require(expiryTimes[node] < block.timestamp, "In grace period");

        // 设置 ENS 解析
        ens.setSubnodeRecord(
            parentNode,
            labelHash,
            msg.sender,                         // owner
            address(0),                         // resolver (使用默认)
            0                                    // ttl
        );

        owners[node] = msg.sender;
        expiryTimes[node] = block.timestamp + duration * YEAR_SECONDS;

        emit SubdomainRegistered(node, msg.sender, expiryTimes[node]);
    }

    // 续费
    function renew(string calldata label, uint256 duration) external payable {
        bytes32 node = keccak256(abi.encodePacked(
            parentNode,
            keccak256(abi.encodePacked(label))
        ));

        require(owners[node] == msg.sender, "Not owner");
        require(msg.value == REGISTRATION_FEE * duration, "Incorrect fee");

        // 从当前到期时间或现在开始计算（取较晚者）
        uint256 currentExpiry = expiryTimes[node];
        uint256 startTime = block.timestamp > currentExpiry
            ? block.timestamp
            : currentExpiry;
        expiryTimes[node] = startTime + duration * YEAR_SECONDS;

        emit SubdomainRenewed(node, expiryTimes[node]);
    }
}
```

### 离线解析（CCIP-Read / EIP-3668）

```typescript
// ccip-read-resolver.ts — 支持链下解析
// 场景：将 ENS 解析到 L2 地址或数据库中的记录

import express from 'express';
import { ethers } from 'ethers';

const app = express();

// CCIP-Read Gateway 端点
app.get('/resolve/:sender/:data', async (req, res) => {
  const { sender, data } = req.params;

  // 解析 calldata
  const iface = new ethers.Interface([
    'function resolve(bytes calldata name, bytes calldata data)',
  ]);
  const decoded = iface.decodeFunctionData('resolve', '0x' + data);

  // 从链下数据库查询
  const ensName = ethers.decodeBytes32String(decoded[0]);
  const record = await db.offchainRecords.findOne({ ensName });

  if (record) {
    // 返回 3xx 重定向响应（CCIP-Read 协议格式）
    const result = ethers.AbiCoder.defaultAbiCoder().encode(
      ['bytes'],
      [record.data]
    );
    res.json({ data: ethers.hexlify(result) });
  } else {
    res.status(404).json({ message: 'Not found' });
  }
});

app.listen(3000, () => console.log('CCIP-Read Gateway on :3000'));
```

### ENS 状态管理

```typescript
// ens-lifecycle.ts
enum ENSState {
  AVAILABLE,      // 可注册
  REGISTERED,     // 活跃中
  GRACE_PERIOD,   // 90 天宽限期
  PREMIUM,        // 溢价期（21 天递减）
  EXPIRED,        // 完全到期
}

async function getENSState(name: string): Promise<{
  state: ENSState;
  owner: string;
  expiry: Date;
  canRenew: boolean;
}> {
  const node = ethers.namehash(name.endsWith('.eth') ? name : `${name}.eth`);

  // 1. 检查是否已注册
  const owner = await ensContract.owner(node);

  if (owner === ethers.ZeroAddress) {
    return { state: ENSState.AVAILABLE, owner, expiry: new Date(0), canRenew: false };
  }

  // 2. 获取到期时间
  const expires = await registrar.expiryTimes(
    ethers.keccak256(ethers.toUtf8Bytes(name.split('.')[0]))
  );
  const expiryDate = new Date(Number(expires) * 1000);
  const now = Date.now();
  const daysSinceExpiry = (now - expiryDate.getTime()) / 86400000;

  // 3. 计算状态
  if (daysSinceExpiry < 0) {
    // 未到期
    return { state: ENSState.REGISTERED, owner, expiry: expiryDate, canRenew: true };
  } else if (daysSinceExpiry <= 90) {
    // 90 天宽限期
    return { state: ENSState.GRACE_PERIOD, owner, expiry: expiryDate, canRenew: true };
  } else if (daysSinceExpiry <= 111) {
    // 21 天溢价期（价格从 $2000 线性降到 $5）
    return { state: ENSState.PREMIUM, owner, expiry: expiryDate, canRenew: false };
  } else {
    // 完全到期，可重新注册
    return { state: ENSState.EXPIRED, owner, expiry: expiryDate, canRenew: false };
  }
}
```

## 核心原理

### ENS 的两层架构：Registry + Resolver 分离设计

ENS (Ethereum Name Service) 的架构设计遵循**关注点分离**原则：Registry 管理**谁拥有这个名字**，Resolver 管理**这个名字解析到什么**。

**第 1 层：Registry 的三层结构**

```
Registry (ens.eth 合约)
  ├── .eth 节点 (namehash('eth'))
  │   ├── vitalik.eth → Resolver A
  │   ├── uniswap.eth → Resolver B  
  │   └── ...
  ├── .xyz 节点 (namehash('xyz'))
  │   └── ...
  └── .addr.reverse (反向解析)
      └── ...
```

核心操作：
- `registry.resolver(namehash('vitalik.eth'))` → Resolver 合约地址
- `resolver.addr(namehash('vitalik.eth'))` → `0xd8dA...` (以太坊地址)

这种分离设计允许用户**独立升级自己的 Resolver**——比如从支持 `addr` 的简单 Resolver 升级到支持 `addr` + `avatar` + `contenthash` 的 Resolver。

**第 2 层：两步注册防抢注**

ENS `.eth` 域名注册使用 commit-reveal 协议防止 MEV 抢注：
1. **Commit**：用户提交 `keccak256(name, owner, secret)` 哈希 → 锁定意图但隐藏实名
2. **Wait**：至少等待 60 秒（以太坊出块时间保证）
3. **Reveal**：提交明文 name + owner + secret → 合约验证哈希匹配 → 注册成功

**第 3 层：CCIP-Read 链下解析**

```mermaid
sequenceDiagram
    participant Client as dApp / 钱包
    participant Resolver as ENS Resolver (L1)
    participant Gateway as CCIP Gateway
    participant Offchain as 链下数据源

    Client->>Resolver: resolve('alice.eth', 'avatar')
    
    Note over Resolver: 检查记录 → 发现指向<br/>链下 Gateway
    
    Resolver-->>Client: OffchainLookup(gateway_url, callData)
    
    Client->>Gateway: HTTP POST (callData)
    Note over Gateway: 查询链下数据库<br/>获取头像 URL 和签名
    
    Gateway-->>Client: { data, signature, expiry }
    
    Client->>Resolver: callback(data, signature)
    Note over Resolver: verifySignature(signer, data, signature)
    Resolver-->>Client: 头像 URL 或实际头像字节
```

> CCIP-Read 本质是**链下查询 + 链上验证**。数据可以存在 L2、IPFS、甚至传统数据库中——只要签名由可信 Signer 生成，Resolver 就能在链上验证。这解决了 ENS 记录大规模存储的 Gas 成本问题（如子域名分发、域名文本记录等）。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| ENS 的注册流程？ | commit（提交哈希）→ wait（等 60s 防抢注）→ reveal（揭示实名）→ 注册成功。两步提交防止 MEV 抢注 |
| 正向解析 vs 反向解析？ | 正向：name → address（查 Resolver）；反向：address → name（查 ReverseRegistrar 合约的 `addr.reverse` 子域名）。反向解析非默认，需用户主动设置 |
| ENS 的 Resolver 架构？ | Registry 合约存储 name → resolver address 映射；Resolver 合约实现 name → record 查询。架构分离允许 Resolver 自由升级（如支持更多记录类型） |
| CCIP-Read 解决什么问题？ | 允许 ENS 解析到链下数据（L2、数据库、IPFS），通过 Gateway 回调实现链下查询 + 链上验证（签名/证明），大幅降低 Gas 成本 |
| ENS 续费过期后怎么办？ | 90 天宽限期：原主人可续费不可转移；21 天溢价期：任何人可注册但价格从 $2000 降到 $5（线性递减）；之后恢复正常价格 |
| 如何实现 Gasless 子域名分发？ | 使用 CCIP-Read + 链下签名：项目方预签名子域名授权 → 用户提交签名 + Merkle Proof → 合约验证后 mint 子域名 NFT（或委托 Claim） |

## 参考资料

- [ENS 官方文档](https://docs.ens.domains/) — 以太坊域名服务完整指南
- [EIP-137: Ethereum Domain Name Service](https://eips.ethereum.org/EIPS/eip-137) — ENS 核心标准
- [EIP-3668: CCIP Read](https://eips.ethereum.org/EIPS/eip-3668) — 链下数据查询与链上验证标准
- [ENS GitHub 组织](https://github.com/ensdomains) — ENS 合约与 SDK 源码
- [ENS Resolution 指南](https://docs.ens.domains/resolution/overview) — 正向/反向解析实现
