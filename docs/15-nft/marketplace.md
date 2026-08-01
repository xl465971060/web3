# NFT 市场合约

## 技术背景

NFT 市场的本质是撮合 NFT 买卖双方的交易平台。中心化市场（OpenSea、Blur、Magic Eden）提供用户友好的界面和高流动性，但存在一些问题：平台可单方面下架 NFT、收取高额手续费、对特定项目有偏向性。

链上市场合约（如 OpenSea 的 Wyvern/Seaport、Blur 的市场合约、LooksRare、Sudoswap 的 AMM 式 NFT 市场）将撮合、交易、版税分配等核心逻辑放在智能合约层，为去中心化交易提供基础。更重要的是——任何人都可以基于这些合约构建自己的市场 UI。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 平台单点控制 | 合约开源、去中心化，平台不能单方面下架 |
| 版税被绕过 | 市场合约在撮合层强制执行版税 |
| 流动性不足 | AMM 式 NFT 池、集合竞价（批量扫货/出货） |
| 手续费过高 | 聚合器（Gem/Blur）跨市场比价 |
| 签名/授权 UX 差 | 链下签名 + 链上撮合 |

## 核心模块与 Demo 代码

### 1. Seaport 协议基础

Seaport 是 OpenSea 开发的开源 NFT 市场协议，支持各种复杂的交换模式。

```solidity
// Seaport 核心数据结构（简化）
struct OrderComponents {
    address offerer;         // 卖方
    address zone;            // 区域合约（额外校验）
    
    OfferItem[] offer;       // 卖方提供的物品
    // { itemType: ERC721/ERC20/ETH, token, identifier, amount }
    
    ConsiderationItem[] consideration; // 买方需要支付的物品
    // 可以是 ETH、ERC-20、或其他 NFT
    
    uint256 startTime;       // 订单生效时间
    uint256 endTime;        // 订单过期时间
    bytes32 zoneHash;       // zone 相关的限制 hash
    uint256 salt;           // 防重放
    bytes32 conduitKey;     // 资产转移通道
}

// 核心撮合函数
interface ISeaport {
    function fulfillOrder(
        Order calldata order,
        bytes32 fulfillerConduitKey
    ) external payable returns (bool fulfilled);
    
    function fulfillAdvancedOrder(
        AdvancedOrder calldata advancedOrder,
        CriteriaResolver[] calldata criteriaResolvers,
        bytes32 fulfillerConduitKey,
        address recipient
    ) external payable returns (bool fulfilled);
}
```

### 2. 基础挂单市场

```solidity
// 简化版 NFT 市场合约
contract SimpleNFTMarket {
    struct Listing {
        address seller;
        address nftContract;
        uint256 tokenId;
        uint256 price;
        bool active;
    }
    
    mapping(bytes32 => Listing) public listings;
    
    // 挂单
    function listNFT(
        address nftContract,
        uint256 tokenId,
        uint256 price
    ) external {
        require(
            IERC721(nftContract).ownerOf(tokenId) == msg.sender,
            "not owner"
        );
        // 要求市场合约有 approve 权限
        require(
            IERC721(nftContract).isApprovedForAll(msg.sender, address(this)) ||
            IERC721(nftContract).getApproved(tokenId) == address(this),
            "not approved"
        );
        
        bytes32 listingId = keccak256(abi.encodePacked(nftContract, tokenId, msg.sender));
        listings[listingId] = Listing({
            seller: msg.sender,
            nftContract: nftContract,
            tokenId: tokenId,
            price: price,
            active: true
        });
        
        emit Listed(listingId, msg.sender, nftContract, tokenId, price);
    }
    
    // 购买
    function buyNFT(bytes32 listingId) external payable {
        Listing storage listing = listings[listingId];
        require(listing.active, "not active");
        require(msg.value >= listing.price, "insufficient payment");
        
        listing.active = false;
        
        // 计算版税和平台费
        uint256 platformFee = (listing.price * 250) / 10000; // 2.5%
        uint256 royalty = calculateRoyalty(listing.nftContract, listing.tokenId, listing.price);
        uint256 sellerProceeds = listing.price - platformFee - royalty;
        
        // 转账
        IERC721(listing.nftContract).safeTransferFrom(listing.seller, msg.sender, listing.tokenId);
        payable(listing.seller).transfer(sellerProceeds);
        payable(platformAddress).transfer(platformFee);
        
        // 返还多余 ETH
        if (msg.value > listing.price) {
            payable(msg.sender).transfer(msg.value - listing.price);
        }
        
        emit Sold(listingId, msg.sender, listing.price);
    }
    
    event Listed(bytes32 indexed listingId, address seller, address nftContract, uint256 tokenId, uint256 price);
    event Sold(bytes32 indexed listingId, address buyer, uint256 price);
}
```

### 3. 链下签名 + 链上撮合 (Gasless Listing)

```solidity
// 卖方在链下签名挂单，无需花费 Gas
// 买方接受时在链上提交签名，Gas 由买方承担

contract SignatureBasedMarket is EIP712 {
    bytes32 private constant LISTING_TYPEHASH = keccak256(
        "Listing(address seller,address nftContract,uint256 tokenId,uint256 price,uint256 nonce,uint256 deadline)"
    );
    
    mapping(address => uint256) public nonces;
    
    struct SignedListing {
        address seller;
        address nftContract;
        uint256 tokenId;
        uint256 price;
        uint256 nonce;
        uint256 deadline;
        bytes signature;
    }
    
    // 卖方：链下生成签名（前端完成，0 Gas）
    function signListing(
        address nftContract,
        uint256 tokenId,
        uint256 price
    ) external view returns (bytes memory) {
        // 在前端用 ethers.js 签名，这里展示链下逻辑
        // const signature = await signer._signTypedData(domain, types, listing);
    }
    
    // 买方：提交签名完成购买
    function buyWithSignature(SignedListing calldata listing) external payable {
        require(block.timestamp <= listing.deadline, "expired");
        require(listing.nonce == nonces[listing.seller], "invalid nonce");
        
        bytes32 digest = _hashTypedDataV4(keccak256(abi.encode(
            LISTING_TYPEHASH,
            listing.seller,
            listing.nftContract,
            listing.tokenId,
            listing.price,
            listing.nonce,
            listing.deadline
        )));
        
        address signer = ECDSA.recover(digest, listing.signature);
        require(signer == listing.seller, "invalid signature");
        
        nonces[listing.seller]++;
        
        // 执行转账
        IERC721(listing.nftContract).safeTransferFrom(listing.seller, msg.sender, listing.tokenId);
        payable(listing.seller).transfer(msg.value);
    }
}
```

### 4. 集合竞价 (Collection Offer)

```solidity
// Blur 式集合竞价：买方对一个集合中的任意 NFT 出价
contract CollectionOffer {
    struct Offer {
        address bidder;
        address nftContract;
        uint256 price;          // 每个 NFT 的价格
        uint256 quantity;       // 想买的个数
        uint256 filled;         // 已成交个数
        bool active;
    }
    
    mapping(bytes32 => Offer) public offers;
    
    // 买方：对某集合做集合竞价
    function makeCollectionOffer(
        address nftContract,
        uint256 price,
        uint256 quantity
    ) external payable {
        require(msg.value == price * quantity, "insufficient deposit");
        
        bytes32 offerId = keccak256(abi.encodePacked(msg.sender, nftContract, block.timestamp));
        offers[offerId] = Offer({
            bidder: msg.sender,
            nftContract: nftContract,
            price: price,
            quantity: quantity,
            filled: 0,
            active: true
        });
    }
    
    // 任何持有该集合 NFT 的人都可以接单
    function acceptOffer(bytes32 offerId, uint256 tokenId) external {
        Offer storage offer = offers[offerId];
        require(offer.active && offer.filled < offer.quantity);
        require(IERC721(offer.nftContract).ownerOf(tokenId) == msg.sender);
        
        offer.filled++;
        if (offer.filled == offer.quantity) {
            offer.active = false;
        }
        
        // 支付并转移 NFT
        IERC721(offer.nftContract).safeTransferFrom(msg.sender, offer.bidder, tokenId);
        payable(msg.sender).transfer(offer.price);
    }
}
```

### 5. Sudoswap — NFT AMM

```solidity
// Sudoswap: 用 AMM 方式交易 NFT
// 流动性池 = ETH + NFT（而非 ERC20 + ERC20）

contract NFTPool {
    struct Pool {
        address lp;
        IERC721 nft;
        uint256[] nftIds;       // 池中 NFT
        uint256 ethBalance;     // 池中 ETH
        uint256 delta;          // 价格变化参数
        uint256 spotPrice;      // 当前价格
        bool isSellPool;        // 卖 NFT 的池还是买 NFT 的池
    }
    
    // delta 控制价格曲线陡峭程度
    // spotPrice = delta^numSold * startPrice
    
    function swapNFTForETH(uint256 numItems) external {
        uint256 totalCost = 0;
        for (uint256 i = 0; i < numItems; i++) {
            totalCost += pool.spotPrice;
            // 下一个更贵/便宜（取决于 bonding curve）
            pool.spotPrice = pool.spotPrice * pool.delta / 1e18;
        }
        
        require(msg.value >= totalCost);
        // 转移 NFT 给买方，ETH 进池
    }
}
```

### 6. 聚合器路由

```typescript
// NFT 聚合器：跨市场寻找最佳价格
class NFTAggregator {
  async getBestPrice(
    nftContract: string,
    tokenId: number
  ): Promise<{ market: string; price: bigint } | null> {
    const markets = [
      { name: "seaport", contract: SEAPORT },
      { name: "blur", contract: BLUR_MARKET },
      { name: "looksrare", contract: LOOKSRARE },
      { name: "x2y2", contract: X2Y2 },
      { name: "sudoswap", contract: SUDOSWAP },
    ];
    
    const prices = await Promise.all(
      markets.map(async (market) => {
        const price = await this.queryPrice(market.contract, nftContract, tokenId);
        return { market: market.name, price };
      })
    );
    
    return prices
      .filter((p) => p.price > 0n)
      .sort((a, b) => Number(a.price - b.price))[0] || null;
  }
}
```

## 核心原理

### NFT 交易的链上机制

NFT 交易的信任问题：**如何确保卖家在收款的同时转移 NFT？**

答案：**approve + transferFrom 模式**（ERC-721 标准设计）或**链上订单 + 原子交换**。

```mermaid
sequenceDiagram
    participant Seller as 卖家
    participant NFT as NFT 合约
    participant Mkt as 市场合约
    participant Buyer as 买家

    Seller->>NFT: approve(市场合约, tokenId)
    Note over NFT: 授权市场转移此 NFT

    Seller->>Mkt: list(tokenId, 1 ETH)
    Note over Mkt: 创建卖家订单 (链下签名或链上)

    Buyer->>Mkt: buy(tokenId){value: 1 ETH}
    Mkt->>NFT: transferFrom(卖家, 买家, tokenId)
    Note over NFT: 验证 Mkt 有 approve 权限
    NFT-->>Mkt: ✅ 转移成功
    
    Mkt->>Seller: transfer(1 ETH)
    Note over Seller: 收到 ETH
    Mkt->>Buyer: 确认购买成功
```

### Seaport 的 consideration 模型

OpenSea 的 Seaport 协议将交易拆解为 offer（买家给什么）和 consideration（卖家收什么）数组：

```
buyer offers: [1 ETH]
seller receives: [{to: seller, 0.95 ETH}, {to: creator, 0.025 ETH}, {to: platform, 0.025 ETH}]
```

这允许**单笔交易完成多方分配**：卖家、创作者版税、平台费一次性结算，无需中间转账。

## 面试核心

**Q1: 为什么需要 `approve` 而不是直接 `transferFrom`？**
> NFT 的所有权在用户手里，市场合约不能直接转移用户的 NFT。`approve` / `setApprovalForAll` 是 ERC-721 标准的安全机制——用户显式授权某个地址（市场合约）代为转移指定 token。这防止了恶意合约偷取 NFT。但 `setApprovalForAll` 授权全部 NFT 有安全隐患。

**Q2: 链下签名挂单的优势和风险？**
> 优势：卖方无需 Gas 即可挂单、支持批量修改/取消（只需更新 nonce）、支持荷兰拍（价格随时间递减）。风险：如果签名在 deadline 内未使用，可能被他人恶意提交；网络变化时签名可能被跨链重放。协议设计时需包含 chainId + nonce + deadline 防止重放。

**Q3: Seaport 的 `consideration` 为什么设计为数组？**
> 允许一笔交易中向多方支付。例如 NFT 卖 1 ETH：(1) 0.95 ETH 给卖方；(2) 0.025 ETH 给版税接收者；(3) 0.025 ETH 给平台。一笔交易完成所有分配，无需中转，Gas 更低。

**Q4: NFT 市场如何实现「接受最高出价」的模式？**
> 卖方可以查看链上所有对某个 NFT 或集合的出价（集合竞价），选择接受最优出价。市场合约的 `acceptOffer` 函数将 NFT 转移给出价者，同时将出价金额转给卖方。这比传统的挂单-等待-成交更快，适合想要快速变现的卖方。

## 参考资料

- [OpenSea SDK (Seaport)](https://github.com/ProjectOpenSea/seaport) — OpenSea 去中心化交易协议
- [Blur 文档](https://docs.blur.foundation/) — 专业 NFT 交易市场协议
- [LooksRare 文档](https://docs.looksrare.org/) — 社区驱动的 NFT 市场
- [EIP-2981: Royalty Standard](https://eips.ethereum.org/EIPS/eip-2981) — NFT 版税标准
- [Reservoir: NFT 流动性聚合](https://docs.reservoir.tools/) — 跨市场 NFT 订单聚合协议
- [Rarible Protocol](https://docs.rarible.org/) — 多链 NFT 市场协议
