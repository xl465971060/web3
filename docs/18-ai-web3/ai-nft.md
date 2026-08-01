# AI + NFT（AI 生成艺术铸造 / 模型代币化 / 水印）

## 背景与痛点

AI 与 NFT 的交叉是 Web3 最活跃的实验领域之一：从 AI 生成的 PFP 项目到模型本身作为 NFT（Model-as-NFT），再到 AI Agent 拥有的 NFT——这个交叉点正在重新定义"创作"和"所有权"。

核心痛点：**(1) 原创性证明**——AI 生成的图像如何证明"这是由特定模型 + 特定提示词生成的"，而非复制粘贴？**(2) 模型所有权**——一个训练好的 AI 模型（权重矩阵）可以被 token 化吗？如果可以，推理权、微调权、商业化权如何细分？**(3) AI 作品的版权**——AI 生成的作品版权归谁？提示词编写者？模型训练者？还是没有人（公共领域）？**(4) 链上生成 vs 链下生成**——AI 推理太慢太重，如何把"生图"和"铸 NFT"两种操作解耦？

## 核心模块

### 1. AI 生成艺术 + NFT 铸造

```solidity
// 链上注册 AI 生成的艺术品
contract AIGeneratedArt is ERC721 {
    struct ArtMetadata {
        string prompt;          // 原始提示词
        string modelId;         // 使用的 AI 模型
        bytes32 imageHash;      // 生成图像的哈希
        uint256 seed;           // 随机种子（可重现）
        uint256 timestamp;
    }

    mapping(uint256 => ArtMetadata) public artMetadata;

    function mintAIGenerated(
        string calldata prompt,
        string calldata modelId,
        bytes32 imageHash,
        string calldata tokenURI
    ) external payable returns (uint256) {
        require(msg.value >= 0.01 ether, "insufficient fee");

        uint256 tokenId = _nextTokenId++;

        artMetadata[tokenId] = ArtMetadata({
            prompt: prompt,
            modelId: modelId,
            imageHash: imageHash,
            seed: block.prevrandao,
            timestamp: block.timestamp
        });

        _safeMint(msg.sender, tokenId);
        _setTokenURI(tokenId, tokenURI);

        return tokenId;
    }

    // 验证某张图片是否由特定 prompt + model + seed 生成
    function verifyGeneration(
        uint256 tokenId,
        bytes32 claimedImageHash
    ) external view returns (bool) {
        ArtMetadata memory meta = artMetadata[tokenId];
        bytes32 expectedHash = keccak256(
            abi.encodePacked(meta.prompt, meta.modelId, meta.seed)
        );
        return expectedHash == claimedImageHash;
    }
}
```

```typescript
// 前端：AI 生成 + 上传 + 铸造
import { OpenAI } from 'openai'

async function generateAndMint(prompt: string) {
  // 1. 使用 DALL-E / Stable Diffusion 生成图像
  const openai = new OpenAI()
  const image = await openai.images.generate({
    prompt,
    model: 'dall-e-3',
    size: '1024x1024',
  })

  // 2. 上传到 IPFS
  const imageCID = await uploadToIPFS(image.data[0].url)

  // 3. 创建 metadata JSON
  const metadata = {
    name: `AI Art: ${prompt.slice(0, 50)}`,
    description: `AI-generated artwork. Prompt: ${prompt}`,
    image: `ipfs://${imageCID}`,
    attributes: [
      { trait_type: 'Model', value: 'DALL-E 3' },
      { trait_type: 'Prompt', value: prompt },
    ],
  }
  const metadataCID = await uploadToIPFS(JSON.stringify(metadata))

  // 4. 铸造 NFT
  const imageBytes = await fetch(image.data[0].url).then(r => r.arrayBuffer())
  const imageHash = keccak256(new Uint8Array(imageBytes))

  const tx = await aiArtContract.mintAIGenerated(
    prompt,
    'dall-e-3',
    `0x${Buffer.from(imageHash).toString('hex')}`,
    `ipfs://${metadataCID}`
  )

  return tx.hash
}
```

### 2. 模型代币化（Model-as-NFT）

```solidity
// 将 AI 模型代币化为 NFT
contract ModelNFT is ERC721 {
    struct ModelMetadata {
        string architecture;   // "GPT-2", "Stable Diffusion", etc.
        bytes32 weightsHash;   // 权重文件的哈希
        address creator;       // 训练者
        string license;        // 使用许可
    }

    struct License {
        address licensee;
        uint256 modelId;
        uint256 expiresAt;
        LicenseType licenseType; // Inference / FineTuning / Commercial
    }

    enum LicenseType { Inference, FineTuning, Commercial }

    mapping(uint256 => ModelMetadata) public models;
    mapping(uint256 => License[]) public licenses;

    function registerModel(
        string calldata architecture,
        bytes32 weightsHash,
        string calldata license,
        string calldata tokenURI
    ) external returns (uint256 modelId) {
        modelId = _nextTokenId++;
        models[modelId] = ModelMetadata(
            architecture, weightsHash, msg.sender, license
        );
        _safeMint(msg.sender, modelId);
        _setTokenURI(modelId, tokenURI);
    }

    function grantLicense(
        uint256 modelId,
        address licensee,
        uint256 duration,
        LicenseType licenseType
    ) external {
        require(ownerOf(modelId) == msg.sender, "not model owner");
        licenses[modelId].push(License({
            licensee: licensee,
            modelId: modelId,
            expiresAt: block.timestamp + duration,
            licenseType: licenseType
        }));
    }
}
```

### 3. AI 生成的水印与原创性证明

```python
from PIL import Image
import hashlib, json, time

def add_verifiable_watermark(image_path, creator_address, prompt):
    """在 AI 生成图像中添加隐写水印"""
    img = Image.open(image_path)

    watermark_data = {
        'creator': creator_address,
        'prompt': prompt,
        'model': 'dall-e-3',
        'timestamp': int(time.time()),
    }

    # LSB 隐写（Least Significant Bit steganography）
    watermark_bytes = json.dumps(watermark_data).encode()
    pixels = img.load()
    data_index = 0

    for y in range(img.height):
        for x in range(img.width):
            if data_index < len(watermark_bytes) * 8:
                r, g, b = pixels[x, y]
                bit = (watermark_bytes[data_index // 8] >> (7 - (data_index % 8))) & 1
                r = (r & 0xFE) | bit
                pixels[x, y] = (r, g, b)
                data_index += 1

    img.save('watermarked_output.png')

    with open('watermarked_output.png', 'rb') as f:
        image_hash = hashlib.sha256(f.read()).hexdigest()

    return image_hash
```

## 核心原理

### AI+NFT 的融合范式

AI+NFT 不是"AI 生成的图片被铸造成 NFT"这么简单，而是三个层次的融合：

| 层次 | 描述 | 代表项目 |
|------|------|----------|
| L1: AI 作为创作工具 | AI 生成图像/音乐/文本 → 铸造成 NFT | Art Blocks, fxhash |
| L2: AI 作为 NFT 属性 | NFT 本身包含 AI 模型，能交互/对话/演化 | Altered State Machine, Parallel |
| L3: AI 作为 NFT 主体 | AI Agent 本身就是 NFT（TBA 钱包 + 自主行为） | Virtuals Protocol |

```mermaid
graph TD
    subgraph "L1: AI 创作"
        AI1["🎨 AI 生成图像"] --> MINT["铸造 NFT"]
        MINT --> OWNER["持有者拥有版权"]
    end

    subgraph "L2: AI 驱动的 NFT"
        OWNER2["持有者"] --> PROMPT["提供 prompt"]
        PROMPT --> MODEL["🔮 链上/链下 AI 模型"]
        MODEL --> EVOLVE["NFT 演化/对话"]
    end

    subgraph "L3: AI Agent NFT"
        AGENT["🤖 AI Agent<br/>= NFT + TBA 钱包"] --> TRADE["自主交易"]
        AGENT --> SOCIAL["社交互动"]
    end

    style AI1 fill:#60a5fa,color:#000
    style MODEL fill:#fbbf24,color:#000
    style AGENT fill:#4ade80,color:#000
```

### 可验证的 AI 生成

AI+NFT 的核心挑战：**如何证明这个作品确实是 AI 生成的，且生成参数是可验证的？**

解决方案：将 prompt + 随机种子 + 模型哈希 记录在链上，任何人可以重现生成过程验证结果。

## 面试痛点与核心逻辑

**Q: AI+NFT 的三层架构？**
- 链上存储 prompt + modelId + seed + imageHash
- 任何第三方可以用相同 prompt + model + seed 重新生成并对比哈希
- 隐写水印进一步证明"此图像由特定创作者铸造"

**Q: Model-as-NFT 的商业模式？**
- Inference-as-a-Service: NFT 持有者可以对外出售推理 API 调用权
- Fine-tuning rights: 买断模型微调权
- Royalty: 每次推理调用自动向模型创作者支付版税

**Q: 为什么 AI + NFT 的数据通常存在 IPFS 而非纯链上？**
- AI 生成图像通常 1MB+，链上存储极其昂贵
- IPFS 提供内容寻址（CID = content hash），与链上哈希自然对齐
- 链上存 metadata hash，IPFS 存实际文件

**核心逻辑**：AI + NFT = 可验证的 AI 生成作品所有权——用链上哈希和链下 IPFS 的组合来证明"这个作品的起源"。

## 参考资料

- [Alethea AI 文档](https://docs.alethea.ai/) — AI 驱动的智能 NFT 平台
- [BrainDrops 文档](https://docs.braindrops.art/) — AI 生成艺术 NFT 平台
- [Botto: 去中心化 AI 艺术家](https://docs.botto.com/) — 社区治理的 AI 艺术创作
- [EIP-6551: Token Bound Accounts](https://eips.ethereum.org/EIPS/eip-6551) — AI Agent 绑定的 NFT 账户
- [Chainlink Functions](https://docs.chain.link/chainlink-functions) — 链下 AI 计算与链上 NFT 桥接
- [Refik Anadol: AI 数据雕塑](https://refikanadol.com/) — AI 生成艺术的先驱实践
