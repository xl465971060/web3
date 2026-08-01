# 元数据与存储

## 技术背景

NFT 的价值很大程度上来自于它的「内容」——图片、视频、音乐、3D 模型、游戏属性等。但以太坊的存储成本极高（约 640K Gas 存 1KB，按 30 Gwei 计算约 $50-100/KB），链上存储大文件完全不经济。

这导致了一个棘手的问题：NFT 的 tokenURI 通常指向一个中心化服务器（如 AWS S3）或 IPFS 网关上的 JSON 文件。如果服务器下线、域名过期、或 IPFS 节点不再 pin 该文件，NFT 就会变成无意义的 tokenId。

元数据（Metadata）和存储方案的设计直接决定了 NFT 的持久性、可组合性和去中心化程度。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 链上存储成本高 | 将数据存在去中心化存储，链上只存 hash |
| 中心化服务器单点故障 | IPFS/Arweave 持久存储 |
| 元数据可篡改 | 冻结元数据、链上生成 SVG |
| 揭示（Reveal）机制 | 盲盒 → 开盒的时间和实现 |
| 大文件成本 | 分层存储（链上 hash + IPFS 内容 + 链下索引） |

## 核心模块与 Demo 代码

### 1. TokenURI 与 Metadata JSON 标准

```json
{
  "name": "Bored Ape #1234",
  "description": "A bored ape yacht club member",
  "image": "ipfs://QmXxx...abc/1234.png",
  "animation_url": "ipfs://QmYyy...def/1234.mp4",
  "external_url": "https://boredapeyachtclub.com/1234",
  "attributes": [
    { "trait_type": "Background", "value": "Blue" },
    { "trait_type": "Fur", "value": "Golden Brown" },
    { "trait_type": "Eyes", "value": "Bored" },
    { "trait_type": "Mouth", "value": "Bored Unshaven" },
    { "trait_type": "Hat", "value": "Party Hat 2" }
  ]
}
```

```solidity
// 三种 tokenURI 模式
contract MetadataPatterns {
    // 模式 1：指向外部 URL
    string public baseURI = "https://api.mynft.com/metadata/";
    
    function tokenURIV1(uint256 tokenId) public view returns (string memory) {
        return string(abi.encodePacked(baseURI, tokenId.toString()));
    }
    
    // 模式 2：IPFS
    string public ipfsBase = "ipfs://QmHash123456789/";
    
    function tokenURIV2(uint256 tokenId) public view returns (string memory) {
        return string(abi.encodePacked(ipfsBase, tokenId.toString(), ".json"));
    }
    
    // 模式 3：链上全量 data: URI
    function tokenURIV3(uint256 tokenId) public view returns (string memory) {
        // 直接在链上生成 SVG，返回 data:application/json;base64,...
        string memory svg = generateSVG(tokenId);
        string memory json = Base64.encode(bytes(string(abi.encodePacked(
            '{"name":"OnChain #', tokenId.toString(), '",',
            '"image":"data:image/svg+xml;base64,', 
            Base64.encode(bytes(svg)), '"}'
        ))));
        return string(abi.encodePacked("data:application/json;base64,", json));
    }
}
```

### 2. 链上 SVG NFT (全链上)

```solidity
// 完全链上的 NFT——元数据和图片都存储在合约中
contract OnChainSVG is ERC721 {
    uint256 public constant MAX_SUPPLY = 1024;
    uint256 public totalSupply;
    
    // 存储每个 token 的属性
    mapping(uint256 => bytes32) public seeds;
    
    function mint() external {
        require(totalSupply < MAX_SUPPLY);
        totalSupply++;
        
        // 用区块 hash 和时间戳生成伪随机种子
        bytes32 seed = keccak256(
            abi.encodePacked(blockhash(block.number - 1), totalSupply, msg.sender)
        );
        seeds[totalSupply] = seed;
        
        _safeMint(msg.sender, totalSupply);
    }
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        bytes32 seed = seeds[tokenId];
        
        // 从种子派生颜色
        string memory color1 = _getColor(uint256(seed) % 360);
        string memory color2 = _getColor(uint256(seed >> 128) % 360);
        uint256 shape = uint256(seed) % 5;
        
        string memory svg = string(abi.encodePacked(
            '<svg xmlns="http://www.w3.org/2000/svg" width="400" height="400">',
            '<rect width="400" height="400" fill="hsl(', color1, ', 70%, 50%)" rx="20"/>',
            _generateShape(shape, color2),
            '<text x="200" y="380" text-anchor="middle" fill="white" font-size="20">',
            '#', tokenId.toString(),
            '</text></svg>'
        ));
        
        string memory json = Base64.encode(bytes(string(abi.encodePacked(
            '{"name":"OnChain #', tokenId.toString(), '",',
            '"description":"Fully on-chain generative art",',
            '"image":"data:image/svg+xml;base64,', Base64.encode(bytes(svg)), '",',
            '"attributes":[',
            '{"trait_type":"Shape","value":"', _shapeName(shape), '"},',
            '{"trait_type":"Color 1","value":"hsl(', color1, ',70%,50%)"},',
            '{"trait_type":"Color 2","value":"hsl(', color2, ',70%,50%)"}',
            ']}'
        ))));
        
        return string(abi.encodePacked("data:application/json;base64,", json));
    }
    
    function _generateShape(uint256 shapeIndex, string memory color) internal pure returns (string memory) {
        if (shapeIndex == 0) {
            return string(abi.encodePacked(
                '<circle cx="200" cy="180" r="100" fill="hsl(', color, ', 70%, 50%)"/>'
            ));
        } else if (shapeIndex == 1) {
            return string(abi.encodePacked(
                '<rect x="100" y="80" width="200" height="200" fill="hsl(', color, ', 70%, 50%)"/>'
            ));
        }
        // ...更多形状
    }
}
```

### 3. IPFS 上传与 Pin 服务

```typescript
// 使用 Pinata SDK 上传到 IPFS
import pinataSDK from "@pinata/sdk";

async function uploadMetadata(
  name: string,
  imageFile: File
): Promise<string> {
  const pinata = new pinataSDK({
    pinataApiKey: process.env.PINATA_API_KEY!,
    pinataSecretApiKey: process.env.PINATA_SECRET_API_KEY!,
  });
  
  // 1. 上传图片
  const imageResult = await pinata.pinFileToIPFS(imageFile);
  const imageCid = imageResult.IpfsHash;
  // image = ipfs://QmXxx.../image.png
  
  // 2. 构造 metadata JSON
  const metadata = {
    name,
    description: "My awesome NFT",
    image: `ipfs://${imageCid}`,
    attributes: [
      { trait_type: "Rarity", value: "Legendary" }
    ]
  };
  
  // 3. 上传 metadata
  const metadataResult = await pinata.pinJSONToIPFS(metadata);
  const metadataCid = metadataResult.IpfsHash;
  
  // 4. 返回 metadata URI
  return `ipfs://${metadataCid}`;
}
```

### 4. Arweave 永久存储

```typescript
// Arweave: 永久存储（一次付费，永久保存）
import Arweave from "arweave";

const arweave = Arweave.init({
  host: "arweave.net",
  port: 443,
  protocol: "https",
});

async function storePermanently(data: string): Promise<string> {
  const transaction = await arweave.createTransaction({
    data: data,
  });
  
  // 添加标签
  transaction.addTag("Content-Type", "application/json");
  transaction.addTag("App-Name", "MyNFT");
  
  // 签名并提交
  await arweave.transactions.sign(transaction);
  await arweave.transactions.post(transaction);
  
  const txId = transaction.id;
  // ar://txId → 永久的 arweave URL
  
  return `ar://${txId}`;
}

// 或使用 Bundlr (Irys) 加速上传
async function storeWithBundlr(data: Buffer): Promise<string> {
  const bundlr = new Bundlr(
    "https://node1.bundlr.network",
    "arweave", // 支付代币
    privateKey
  );
  
  const receipt = await bundlr.upload(data, [
    { name: "Content-Type", value: "image/png" }
  ]);
  
  return `https://arweave.net/${receipt.id}`;
}
```

### 5. 盲盒与 Reveal 机制

```solidity
contract BlindBoxNFT is ERC721 {
    bool public revealed;
    string public notRevealedURI; // 盲盒通用图片
    string public baseURI;         // 揭示后的 base URI
    
    // 阶段 1：Mint 盲盒（metadata 指向同一张问号图）
    function mint() external payable {
        uint256 tokenId = _nextTokenId++;
        _safeMint(msg.sender, tokenId);
        // tokenURI 返回 notRevealedURI → 所有人看到一样的图
    }
    
    // 阶段 2：Reveal（由项目方调用）
    function reveal() external onlyOwner {
        require(!revealed, "already revealed");
        
        // 方式 A：更新 baseURI
        revealed = true;
        
        // 方式 B：链上随机重新分配 tokenId 对应的特性
        // 使用 Chainlink VRF 或其他随机源打乱
    }
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        if (!revealed) {
            return notRevealedURI;
        }
        return string(abi.encodePacked(baseURI, tokenId.toString(), ".json"));
    }
}
```

### 6. 分层存储架构

```yaml
# 推荐的分层存储架构
layers:
  - chain:         # 链上
      - tokenId → metadata_hash (32 bytes)
      - provenance_hash (链上记录发行前的完整资产哈希)
  
  - arweave:       # 永久数据层
      - metadata JSON (包含 name, attributes, 低分辨率缩略图 hash)
      - 缩略图 (200x200, 嵌入 metadata 中或独立存储)
  
  - ipfs/filecoin:  # 内容寻址存储
      - 全分辨率图片/视频
      - 3D 模型文件
      - 音频文件
  
  - indexer:        # 链下索引
      - OpenSea / Rarible 元数据缓存
      - 自定义索引器 (快速检索属性)
```

## 核心原理

### NFT 元数据的存储层次

NFT 的元数据不是"链上一个 JSON"，而是一个**多层的引用链**：

```
链上合约 → tokenURI(tokenId) → URI (ipfs://Qm...) → JSON → image URL
```

```mermaid
graph LR
    CONTRACT["ERC-721 合约<br/>tokenURI(42)"] --> URI["URI 字符串<br/>ipfs://QmXxx..."]
    URI --> JSON["JSON 元数据<br/>{name, description, image}"]
    JSON --> IMG["图像文件<br/>ipfs://QmYyy..."]
    JSON --> ATTR["属性<br/>[{trait: 'Background', value: 'Blue'}]"]

    subgraph "存储位置选项"
        ONCHAIN["完全链上<br/>(SVG / Base64)"]
        IPFS["IPFS<br/>(去中心化, 内容寻址)"]
        ARWEAVE["Arweave<br/>(永久存储, 一次性付费)"]
        HTTP["中心化 HTTP<br/>(可篡改, 不推荐)"]
    end

    style CONTRACT fill:#60a5fa,color:#000
    style ONCHAIN fill:#4ade80,color:#000
    style HTTP fill:#f87171,color:#000
```

### IPFS CID 的内容寻址

IPFS 的 CID 不是"文件位置"，而是"文件内容的哈希"——同一内容永远有同一 CID：

```
CID = multihash(文件内容)
```

如果需要更新元数据（如揭示 NFT 的稀有度）：
- **不可变方案**：提前将 final metadata 上传 IPFS，`baseURI` 在 reveal 时更新为指向 final metadata
- **可变方案**：`baseURI` 是可变状态变量，项目方可以随时修改——但这是中心化风险

## 面试核心

**Q1: IPFS 和 Arweave 选哪个？**
> IPFS 是按需 pin，不保证永久存在——如果没人 pin，数据会丢失。适合成本敏感、生命周期有限的 NFT。Arweave 一次付费永久存储（200+ 年预期），适合需要永久保存的高价值资产。Filecoin 介于两者之间（经济合约存储）。实际生产中常用 IFPS + Arweave 双保险。

**Q2: 链上 SVG 的 Gas 限制怎么办？**
> 复杂的 SVG 可轻易超过合约 24KB 的大小限制。解决方案：(1) 使用 `library` 拆分代码；(2) 压缩 SVG（去掉空格、简化路径）；(3) 使用生成参数（种子）而非存储完整 SVG——用户端可根据种子重新渲染。

**Q3: tokenURI 返回的 JSON 可以修改吗？**
> 取决于实现。如果 `baseURI` 是可变状态变量，且未冻结，项目方可以随时更新指向的 URL 来修改元数据。这既是灵活性（修 bug）也是风险（项目方 rug）。解决方案：(1) 合约级冻结（`_frozen` 标志）；(2) 使用 IPFS/Arweave 的 CID 确保内容不可变；(3) 链上生成确保彻底不被篡改。

**Q4: 为什么 NFT 市场能显示「稀有度排名」？**
> 市场（如 OpenSea）读取 `tokenURI` → 解析 `attributes` 数组 → 统计各 trait 的出现频率 → 计算每个 NFT 的综合稀有度分数。这是链下计算，不消耗 Gas。关键数据源仍然是合约返回的 metadata JSON。

## 参考资料

- [OpenSea Metadata Standards](https://docs.opensea.io/docs/metadata-standards) — OpenSea NFT 元数据标准规范
- [EIP-721 Metadata Extension](https://eips.ethereum.org/EIPS/eip-721#specification) — ERC-721 元数据 JSON Schema 扩展
- [IPFS 官方文档](https://docs.ipfs.tech/) — 去中心化内容寻址存储协议
- [Arweave 文档](https://docs.arweave.org/) — 永久数据存储协议
- [Pinata: IPFS 管理平台](https://docs.pinata.cloud/) — IPFS 上传和网关管理服务
- [NFT.Storage](https://nft.storage/docs/) — 专为 NFT 设计的去中心化存储服务
