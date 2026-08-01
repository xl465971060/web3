# 去中心化存储（IPFS / Arweave / Filecoin）

## 背景与痛点

NFT 元数据、dApp 前端、DAO 治理文档——这些数据存在 AWS S3 上是中心化的单点故障。去中心化存储提供了抗审查替代方案，但实践痛点不少：

1. **数据持久性误区**：IPFS 不是"永久存储"——数据只在有人 pin 的时候才存在，没人 pin 则被 GC 回收。
2. **检索延迟不可预测**：IPFS 公共网关可能需要 5-30 秒找到内容，如果提供者离线则永久超时。
3. **存储证明的复杂性**：Arweave 的"永久存储"需要预付 200 年存储费用，成本计算模型复杂（AR 代币价格波动）。
4. **Filecoin 的证明机制**：复制证明（PoRep）+ 时空证明（PoSt）的计算开销巨大，小文件存储不划算。
5. **网关中心化悖论**：大部分用户通过 ipfs.io 或 cloudflare-ipfs.com 访问，这些网关本身是中心化的。

## 核心模块（含Demo代码）

### IPFS — 内容寻址存储

```bash
# IPFS 本地节点部署
# 1. 安装
wget https://dist.ipfs.tech/kubo/v0.27.0/kubo_v0.27.0_linux-amd64.tar.gz
tar -xvzf kubo_v0.27.0_linux-amd64.tar.gz
cd kubo && sudo bash install.sh

# 2. 初始化
ipfs init --profile=server  # server profile: 优化磁盘和网络

# 3. 配置调优
ipfs config Datastore.StorageMax 50GB
ipfs config Addresses.Gateway /ip4/0.0.0.0/tcp/8080
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin '["*"]'
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods '["PUT","GET","POST"]'

# 4. 启动守护进程
ipfs daemon &

# 5. 添加内容
echo '{"name":"CryptoPunk #1234","image":"ipfs://Qm..."}' > metadata.json
ipfs add metadata.json
# → added QmXyZ... metadata.json
# → 通过 https://ipfs.io/ipfs/QmXyZ... 访问
```

### IPFS Pin 服务 — 保证数据持久性

```typescript
// ipfs-pin-service.ts
import { create } from 'kubo-rpc-client';
import axios from 'axios';

const ipfs = create({ url: 'http://localhost:5001' });

// 1. 本地 Pinning
async function pinLocally(content: Buffer): Promise<string> {
  const { cid } = await ipfs.add(content, {
    pin: true,     // 立即 pin
    cidVersion: 1, // CIDv1（支持 base32 编码）
  });
  return cid.toString();
}

// 2. 远程 Pinning 服务（Pinata / web3.storage）
async function pinRemotely(cid: string, name: string) {
  const response = await axios.post(
    'https://api.pinata.cloud/pinning/pinByHash',
    {
      hashToPin: cid,
      pinataMetadata: {
        name: `nft-metadata-${name}`,
        keyvalues: { app: 'web3-kb', type: 'metadata' }
      },
    },
    {
      headers: {
        'Authorization': `Bearer ${process.env.PINATA_JWT}`,
        'Content-Type': 'application/json',
      },
    }
  );
  return response.data;
}

// 3. Pin 多个副本（至少 3 个 Pin 服务）
async function pinWithRedundancy(content: Buffer, name: string): Promise<string> {
  const cid = await pinLocally(content);

  // 同时 pin 到多个远程服务
  await Promise.allSettled([
    pinata.pinByHash(cid, name),       // Pinata
    web3storage.pin(cid),              // web3.storage (Filecoin 备份)
    estuary.pin(cid),                  // Estuary
  ]);

  return cid;
}

// 4. 定期检查 Pin 状态
async function verifyPins() {
  const pinned = await ipfs.pin.ls();
  for await (const { cid, type } of pinned) {
    // 检查 CID 是否可检索
    const providers = await ipfs.dht.findProviders(cid, { timeout: 10000 });
    if (providers.length === 0) {
      console.warn(`No providers for ${cid}, re-pinning...`);
      await pinRemotely(cid.toString(), 'recovery');
    }
  }
}
```

### Arweave — 永久存储

```typescript
// arweave-upload.ts
import Arweave from 'arweave';
import { readFileSync } from 'fs';

const arweave = Arweave.init({
  host: 'arweave.net',
  port: 443,
  protocol: 'https',
});

async function uploadToArweave(
  filePath: string,
  wallet: any, // Arweave JWK wallet
): Promise<string> {
  const data = readFileSync(filePath);

  // 1. 创建交易（数据上传）
  const transaction = await arweave.createTransaction({ data }, wallet);

  // 2. 添加标签（方便检索）
  transaction.addTag('Content-Type', 'application/json');
  transaction.addTag('App-Name', 'web3-kb');
  transaction.addTag('App-Version', '1.0.0');
  transaction.addTag('Unix-Time', Math.floor(Date.now() / 1000).toString());

  // 3. 签名
  await arweave.transactions.sign(transaction, wallet);

  // 4. 提交
  const response = await arweave.transactions.post(transaction);

  if (response.status === 200) {
    const txId = transaction.id;
    console.log(`Arweave TX: ${txId}`);
    console.log(`View at: https://arweave.net/${txId}`);
    return txId;
  }

  throw new Error(`Arweave upload failed: ${response.status}`);
}

// 费用估算（单位：winston, 1 AR = 10^12 winston）
async function estimateCost(dataSize: number): Promise<string> {
  const price = await arweave.transactions.getPrice(dataSize);
  const arPrice = arweave.ar.winstonToAr(price);
  console.log(`Storing ${dataSize} bytes: ${arPrice} AR`);
  return arPrice;
}

// Arweave GraphQL 查询存储的数据
async function queryStoredData(ownerAddress: string) {
  const query = `
    query {
      transactions(
        owners: ["${ownerAddress}"],
        tags: [{ name: "App-Name", values: ["web3-kb"] }],
        first: 10
      ) {
        edges {
          node {
            id
            tags { name value }
            block { timestamp }
          }
        }
      }
    }
  `;

  const response = await fetch('https://arweave.net/graphql', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ query }),
  });
  return (await response.json()).data.transactions.edges;
}
```

### Filecoin — 可验证存储

```bash
# Filecoin Lotus 轻节点部署（不存储数据，仅交互）
lotus daemon --import-snapshot https://snapshots.mainnet.filops.net/minimal/latest.zst

# 存储交易流程（通过 API）
# 1. 导入数据
lotus client import nft-metadata.json
# → Import 1, Root bafyk...

# 2. 查找存储矿工
lotus client query-ask bafyk... | head -5

# 3. 发起存储交易
lotus client deal \
  bafyk... \                         # Data CID
  f01234 \                           # 矿工 ID
  0.000000005 \                      # 价格（FIL/GB/epoch）
  518400                             # 交易时长（epoch ≈ 180 天）

# Filecoin 的核心证明机制：
# - PoRep (Proof of Replication): 证明数据已被唯一复制
# - PoSt (Proof of Spacetime): 持续证明数据仍被存储
# - WindowPoSt: 每 24 小时提交一次证明
# - WinningPoSt: 出块时提交的证明
```

### 三方案对比

| 特性 | IPFS | Arweave | Filecoin |
|------|------|---------|----------|
| 存储模型 | 内容寻址（按需 Pin） | 永久存储（预付费） | 合约存储（按时间付费） |
| 检索速度 | 快（热门内容） | 中等（需从节点检索） | 慢（密封数据解封） |
| 费用 | 免费（自建）/ 按量（Pin 服务） | 预付（~$1/MB 永久） | 按市场定价（~$0.000001/GB/月） |
| 数据持久性 | 弱（依赖 Pin 服务） | 极强（200 年预付费） | 强（合约约束 + 质押惩罚） |
| 适用场景 | NFT 元数据、dApp 前端 | 永久档案、不可变文档 | 大文件归档、冷存储 |
| 成熟度 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

## 核心原理

### IPFS 内容寻址：CID 即内容指纹

IPFS 的核心创新是**内容寻址（Content Addressing）** ——不是"这个文件在哪里"，而是"这个文件是什么"。

**第 1 层：CID 的生成与验证**

```
原始数据 → SHA-256 哈希 → Multihash 包装 → Multibase 编码 → CID
```

- **CIDv0**：`Qm...` 开头，Base58 编码，固定 SHA-256，仅支持 dag-pb
- **CIDv1**：`bafy...` 开头，Base32 编码，支持 SHA-256/SHA-512/BLAKE2，支持 dag-pb/dag-cbor/raw

关键：CID 是内容哈希——文件的**数字指纹**。任何人可以通过 `ipfs cat <CID>` 获取数据后用哈希验证完整性。如果获取的数据哈希不匹配 CID，说明数据被篡改。

**第 2 层：Merkle DAG 与去重**

大文件在 IPFS 中被切分为 256KB 的块，每个块有自己的 CID，父节点 CID 由所有子节点 CID 的哈希计算。核心优势：
- 如果两个文件的某个块完全相同，它们共享同一个 CID——自动去重
- 修改文件的任何部分只改变部分 CID，未变的部分仍然可寻址

**第 3 层：Arweave 的永久存储经济学**

```mermaid
sequenceDiagram
    participant User as 用户
    participant AR as Arweave 网络
    participant Fund as 存储基金
    participant Miner as 矿工

    User->>AR: 上传 1MB + 支付 AR tokens
    
    rect rgb(230, 255, 230)
    Note over AR,Fund: 费用分配
    AR->>Miner: 即时奖励 (~50%)
    AR->>Fund: 存入存储基金 (~50%)
    end
    
    Note over Fund: 基金通过利息<br/>覆盖未来 200 年存储成本
    
    loop 每时每刻
        Miner->>AR: 提交存储证明 (SPoRA)
        Note over Miner: 证明完整存储<br/>了随机选中的数据块
        AR->>Fund: 从基金支付矿工奖励
    end
    
    Note over Fund: 假设存储成本每年下降 0.5%<br/>200 年后基金仍有余额
```

> Arweave 的"永久存储"依赖两个核心假设：(1) 存储成本持续下降（摩尔定律的延伸），(2) 基金的投资收益率覆盖通货膨胀。这是经济学模型保证的"永久"，而非物理学保证。

## 面试痛点与核心逻辑

| 面试题 | 核心答案 |
|--------|----------|
| IPFS 的数据会消失吗？ | 会！IPFS 是协议不是服务——数据只在有节点"pin"时才保留；没人 pin + GC 运行 = 数据永久丢失；必须使用 Pin 服务或 Filecoin 备份 |
| Arweave 如何保证"永久"？ | 存储基金（Storage Endowment）：用户支付的费用一部分进入基金，基金通过利息覆盖未来 200 年的存储成本；理论假设存储成本每年下降 |
| IPFS 的 CIDv0 vs CIDv1？ | CIDv0：`Qm...`（base58btc，固定哈希），仅支持 sha256；CIDv1：`bafy...`（base32，多编码），支持多种哈希算法和编码 |
| Filecoin 的存储证明为什么重要？ | 没有证明 = 矿工可能丢弃数据但声称存储；PoRep 保证副本唯一（防女巫），PoSt 保证持续存储（防偷懒） |
| 如何设计 NFT 元数据的存储方案？ | 元数据 JSON → IPFS（CID）→ Pinata + web3.storage 双 Pin → Arweave 备份（永久锚定）；图片 → IPFS → NFT.Storage（免费 31GB） |
| 网关的信任问题？ | ipfs.io 网关可以篡改返回内容（尽管 CID 保证了完整性）；解决方案：本地 IPFS 节点验证 + 多个网关对比 + Subdomain Gateway 隔离 |

## 参考资料

- [IPFS 文档](https://docs.ipfs.tech/) — 星际文件系统协议与实现
- [Filecoin 文档](https://docs.filecoin.io/) — 去中心化存储网络，存储证明机制
- [Arweave 文档](https://docs.arweave.org/) — 永久存储协议，存储基金经济学
- [NFT.Storage 文档](https://nft.storage/docs/) — IPFS + Filecoin 的 NFT 数据存储服务
- [web3.storage 文档](https://web3.storage/docs/) — IPFS 存储简化服务
- [IPFS CID 规范](https://docs.ipfs.tech/concepts/content-addressing/) — CIDv0 / CIDv1 内容寻址详解
