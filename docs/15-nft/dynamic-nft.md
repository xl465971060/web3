# 动态 NFT

## 技术背景

传统 NFT 是「铸造即确定」的静态资产——一张图片、一段视频、一组固定的属性，永远不变。但现实世界中的资产是动态的：一台车的里程数会变、一块地的价格会变、一个选手的排名会变。

动态 NFT（dNFT, Dynamic NFT）将这种变化性引入链上资产。NFT 的元数据、视觉呈现、甚至功能都可以基于链上数据或链下预言机数据自动更新。2021 年 Chainlink 推动的 dNFT 概念让 NFT 不再是「一件死物」，而是「活的可编程资产」。

典型场景包括：根据链上价格自动更新的游戏角色装备、反映现实世界运动员数据的体育卡牌、随着借贷还款状态变化的金融 NFT、基于天气/时间变化的环境 NFT。

## 解决的痛点

| 痛点 | 静态 NFT | 动态 NFT |
|------|---------|---------|
| 游戏装备属性 | 铸造后永远不变 | 随战斗升级、附魔变化 |
| 现实数据无法反映 | NBA Top Shot 只记录一个瞬间 | 实时 MVP 排名会影响卡牌稀有度 |
| 身份/声誉 | POAP 只有参与记录 | 随链上行为动态更新 reputation |
| DeFi 头寸 | 作为收据不可变 | Uniswap V3 LP NFT 实时反映头寸状态 |

## 核心模块与 Demo 代码

### 1. 基于时间的动态 NFT

```solidity
// 随时间推移变换外观——如一天中不同时间的天空
contract DayNightNFT is ERC721 {
    uint256 public sunrise = 6 hours;   // UTC 06:00
    uint256 public sunset = 18 hours;   // UTC 18:00
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        uint256 timeOfDay = block.timestamp % 1 days;
        
        string memory period;
        string memory bgColor;
        
        if (timeOfDay >= sunrise && timeOfDay < sunset) {
            period = "Day";
            bgColor = "#87CEEB"; // 天空蓝
        } else {
            period = "Night";
            bgColor = "#191970"; // 午夜蓝
        }
        
        return _generateSVG(tokenId, period, bgColor, timeOfDay);
    }
    
    function _generateSVG(
        uint256 tokenId,
        string memory period,
        string memory bgColor,
        uint256 timeOfDay
    ) internal pure returns (string memory) {
        uint256 sunPosition = timeOfDay * 100 / 1 days;
        
        return string(abi.encodePacked(
            'data:application/json;base64,',
            Base64.encode(bytes(string(abi.encodePacked(
                '{"name":"DayNight #', tokenId.toString(), '",',
                '"description":"Changes with time of day",',
                '"image":"data:image/svg+xml;base64,',
                Base64.encode(bytes(string(abi.encodePacked(
                    '<svg viewBox="0 0 400 400">',
                    '<rect width="400" height="400" fill="', bgColor, '"/>',
                    '<circle cx="', uint2str(sunPosition), '" cy="200" r="40" fill="gold"/>',
                    '</svg>'
                )))),
                '","attributes":[{"trait_type":"Period","value":"', period, '"}]}'
            ))))
        ));
    }
}
```

### 2. 基于 Chainlink 预言机的动态 NFT

```solidity
// 基于 ETH/USD 价格变化的动态 NFT
// ETH > $3000 → 黄金边框，ETH < $2000 → 灰色边框
contract PriceReactiveNFT is ERC721, ChainlinkClient {
    using Chainlink for Chainlink.Request;
    
    AggregatorV3Interface public priceFeed;
    uint256 public lastPrice;
    
    constructor(address _priceFeed) ERC721("Price NFT", "PRICE") {
        priceFeed = AggregatorV3Interface(_priceFeed);
    }
    
    // Chainlink Automation 定期触发更新
    function checkUpkeep(bytes calldata) external view returns (bool) {
        (, int256 price, , , ) = priceFeed.latestRoundData();
        uint256 currentPrice = uint256(price) / 1e8; // 去除 8 位小数
        
        // 价格变化超过 5% 时触发更新
        if (lastPrice == 0) return true;
        uint256 change = absDiff(currentPrice, lastPrice) * 100 / lastPrice;
        return change >= 5;
    }
    
    function performUpkeep(bytes calldata) external {
        (, int256 price, , , ) = priceFeed.latestRoundData();
        lastPrice = uint256(price) / 1e8;
        // tokenURI 会根据 lastPrice 动态生成
    }
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        string memory rarity;
        string memory borderColor;
        
        if (lastPrice >= 3000) {
            rarity = "Legendary";
            borderColor = "#FFD700"; // 金
        } else if (lastPrice >= 2500) {
            rarity = "Epic";
            borderColor = "#9B30FF"; // 紫
        } else if (lastPrice >= 2000) {
            rarity = "Rare";
            borderColor = "#4169E1"; // 蓝
        } else {
            rarity = "Common";
            borderColor = "#808080"; // 灰
        }
        
        // 生成带颜色边框的动态 SVG...
        return _buildTokenURI(tokenId, rarity, borderColor);
    }
}
```

### 3. 基于链上状态的进度式 NFT

```solidity
// 升级/锻造 NFT：累计一定条件后升级
contract EvolvingNFT is ERC721 {
    struct NFTState {
        uint256 level;          // 1-100
        uint256 experience;     // 经验值
        uint256 lastEvolveTime;
        uint256 evolutionStage; // 幼年/成年/传说
    }
    
    mapping(uint256 => NFTState) public states;
    
    // 战斗获得经验
    function gainExperience(uint256 tokenId, uint256 amount) external {
        require(ownerOf(tokenId) == msg.sender || 
                msg.sender == gameContract, "not allowed");
        
        NFTState storage state = states[tokenId];
        state.experience += amount;
        
        // 检查升级
        uint256 newLevel = _calculateLevel(state.experience);
        if (newLevel > state.level) {
            state.level = newLevel;
            emit LevelUp(tokenId, newLevel);
        }
        
        // 检查进化阶段
        uint256 newStage = _calculateStage(state.level);
        if (newStage != state.evolutionStage) {
            state.evolutionStage = newStage;
            state.lastEvolveTime = block.timestamp;
            emit Evolved(tokenId, newStage);
        }
    }
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        NFTState memory state = states[tokenId];
        
        // 根据 level 和 stage 返回不同的 metadata
        string memory stageName;
        if (state.evolutionStage == 0) stageName = "Baby";
        else if (state.evolutionStage == 1) stageName = "Adult";
        else stageName = "Legendary";
        
        return _generateMetadata(tokenId, state.level, stageName);
    }
}
```

### 4. 用户交互驱动的动态 NFT

```solidity
// 基于持有者行为变化的「活」NFT
contract InteractiveNFT is ERC721 {
    mapping(uint256 => uint256) public feedCount;      // 喂食次数
    mapping(uint256 => uint256) public lastFedTime;
    mapping(uint256 => uint256) public happiness;       // 0-100
    
    uint256 public constant DECAY_RATE = 1; // 每小时降低 1 点幸福值
    
    // 持有者喂饱 NFT
    function feed(uint256 tokenId) external {
        require(ownerOf(tokenId) == msg.sender, "not owner");
        require(block.timestamp - lastFedTime[tokenId] >= 1 hours);
        
        feedCount[tokenId]++;
        lastFedTime[tokenId] = block.timestamp;
        
        // 幸福值恢复
        happiness[tokenId] = min(100, happiness[tokenId] + 20);
        
        // 喂食达到一定次数 → NFT 进化
        if (feedCount[tokenId] == 10) {
            emit Evolved(tokenId, 1);
        }
    }
    
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        // 计算当前幸福值（随时间衰减）
        uint256 currentHappiness = _calculateCurrentHappiness(tokenId);
        
        // 根据幸福值改变 NFT 的表情
        string memory expression;
        if (currentHappiness >= 80) expression = "😄";
        else if (currentHappiness >= 50) expression = "😐";
        else if (currentHappiness >= 20) expression = "😟";
        else expression = "😢";
        
        return _generateMetadata(tokenId, currentHappiness, expression);
    }
    
    function _calculateCurrentHappiness(uint256 tokenId) internal view returns (uint256) {
        uint256 hoursPassed = (block.timestamp - lastFedTime[tokenId]) / 1 hours;
        uint256 decay = hoursPassed * DECAY_RATE;
        
        if (decay >= happiness[tokenId]) return 0;
        return happiness[tokenId] - decay;
    }
}
```

### 5. 多数据源融合的动态 NFT

```typescript
// 链下渲染引擎：聚合多源数据生成最终 visual
interface DataSources {
  // Chainlink: ETH price
  // OpenWeather API: 位置天气
  // The Graph: DeFi 头寸状态
  // Dune Analytics: 自定义查询
}

class DynamicRenderer {
  async render(tokenId: number, chainData: any): Promise<string> {
    // 1. 读取链上基础属性
    const baseTrait = chainData.baseTrait;
    
    // 2. 获取预言机数据
    const ethPrice = await getChainlinkPrice();
    const weather = await getWeather(tokenId);
    
    // 3. 根据规则融合
    let skyColor: string;
    if (weather === "sunny" && ethPrice > 3000) {
      skyColor = "#FFD700"; // 金色晴天
    } else if (weather === "rainy") {
      skyColor = "#808080"; // 灰色雨天
    } else {
      skyColor = "#87CEEB"; // 默认蓝
    }
    
    // 4. 生成 SVG/Canvas
    return this.generateImage(tokenId, baseTrait, skyColor);
  }
}
```

## 核心原理

### 动态 NFT 的三层架构

动态 NFT 不是"NFT 本身在变"，而是**元数据随外部条件变化**：

```mermaid
graph TD
    subgraph "数据源"
        ORACLE["预言机<br/>(价格/天气/比分)"]
        ONCHAIN["链上状态<br/>(持有时间/Staking)"]
        USER["用户交互<br/>(升级/合成)"]
    end

    subgraph "更新触发"
        KEEPER["Chainlink Automation<br/>(定时触发)"]
        TX["用户交易触发"]
        EVENT["事件驱动<br/>(价格变化 >5%)"]
    end

    subgraph "渲染层"
        RENDER["tokenURI()<br/>动态生成 JSON/SVG"]
        METADATA["链上 SVG<br/>或 IPFS 可变 URI"]
    end

    ORACLE --> KEEPER
    ONCHAIN --> EVENT
    USER --> TX

    KEEPER --> RENDER
    EVENT --> RENDER
    TX --> RENDER

    RENDER --> METADATA

    style ORACLE fill:#fbbf24,color:#000
    style RENDER fill:#60a5fa,color:#000
    style METADATA fill:#4ade80,color:#000
```

### 链上 SVG 生成原理

完全链上 NFT 的核心：`tokenURI` 返回的不是 IPFS 链接，而是 Base64 编码的 SVG + JSON：

```solidity
function tokenURI(uint256 tokenId) public view returns (string memory) {
    string memory svg = generateSVG(tokenId);  // 根据 tokenId 动态生成 SVG
    string memory json = Base64.encode(
        abi.encodePacked(
            '{"name":"Dynamic #', tokenId, '","image":"data:image/svg+xml;base64,',
            Base64.encode(bytes(svg)), '"}'
        )
    );
    return string(abi.encodePacked("data:application/json;base64,", json));
}
```

关键约束：所有生成逻辑必须在 Solidity 中实现——没有 JavaScript、没有 Canvas API，只有字符串拼接和 Base64。

## 面试核心

**Q1: 动态 NFT 的「动态」是在哪里发生的？**
> 有两种模式：(1) **合约内动态**：`tokenURI()` 函数每次调用时根据当前链上状态（时间、预言机价格、mapping 数据）重新计算并返回不同结果。元数据 JSON 不在链上存储，而是「运行时生成」；(2) **链下动态**：使用 `tokenURI` 返回一个服务器 API URL，服务器根据实时数据返回不同元数据。前者更去中心化但受链上计算限制，后者更灵活但依赖中心化服务。

**Q2: 动态 NFT 的刷新问题如何解决？**
> NFT 市场（如 OpenSea）会缓存 metadata。即使 `tokenURI` 返回新内容，市场可能不刷新。解决方案：(1) 调用 OpenSea 的 `refreshMetadata` API；(2) 在 `tokenURI` 中嵌入版本号/时间戳使 URL 变化；(3) 使用 `MetadataUpdate` 事件（ERC-4906）通知索引器更新。

**Q3: Chainlink Automation 和手动更新有什么区别？**
> Chainlink Automation（原 Keepers）是去中心化的触发服务——当满足预设条件（如价格变化 >5%），Chainlink 节点自动调用 `performUpkeep`。优势是去中心化、可靠、节省用户 Gas。缺点是触发有延迟（几分钟到一小时）和每笔操作有 LINK 费用。手动更新由用户/项目方自己触发，灵活但不可靠。

**Q4: 动态 NFT 的 Gas 优化有哪些？**
> (1) **懒更新**：不主动更新所有 token，只在 tokenURI 被调用时才计算最新状态；(2) **批量更新**：多个 token 在一次交易中更新；(3) **链下计算**：将复杂计算移到链下渲染服务；(4) **存储优化**：使用 compact storage（如 uint128 打包两个值进一个 slot）；(5) **使用统计数据而非存储全量**：如存 `lastFedTime + feedCount` 而非每分钟的完整记录。

## 参考资料

- [Chainlink VRF 文档](https://docs.chain.link/vrf/) — 可验证随机函数，用于动态 NFT 铸造
- [EIP-4906: Metadata Update Event](https://eips.ethereum.org/EIPS/eip-4906) — 链上元数据更新事件标准
- [Chainlink Automation](https://docs.chain.link/chainlink-automation/) — 自动化智能合约执行服务
- [IPFS 动态元数据](https://docs.ipfs.tech/concepts/content-addressing/) — IPFS 内容寻址与动态更新
- [ERC-721 标准](https://eips.ethereum.org/EIPS/eip-721) — 动态 NFT 的底层代币标准
- [EIP-5553: NFT 信誉系统](https://eips.ethereum.org/EIPS/eip-5553) — 支持动态属性的 NFT 扩展
