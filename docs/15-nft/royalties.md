# 版税机制

## 技术背景

传统艺术市场中，艺术家不仅通过初次销售获利，还能在二次销售中持续获得版税收入。这种模式在唱片、图书、专利等创意产业中非常普遍。

NFT 出现后，创作者版税（Creator Royalty）被视为革命性概念——每当你创作的艺术品在二级市场转手，你会自动获得交易金额的百分比（通常 5-10%）。这给了数字创作者稳定的长期收入来源。

然而，版税在技术上只是「社会规范」而非「链上强制」。ERC-721 标准本身不包含版税支持，版税完全依赖市场合约自愿执行。2022-2023 年，随着 Blur 等新兴市场出现，一场版税战争爆发——市场通过设为 0.5% 可选版税吸引交易量，创作者收入大幅缩水。

这推动了链上强制版税方案的探索——ERC-2981、过滤注册表、以及合约层强制执行。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 无标准版税接口 | ERC-2981 定义标准查询接口 |
| 市场绕过版税 | Operator Filter Registry、合约黑名单 |
| 版税接收方不灵活 | 支持多方分账（Split 合约） |
| 价格操纵逃避版税 | 版税按交易额而非价格计算 |

## 核心模块与 Demo 代码

### 1. ERC-2981 版税标准

```solidity
// ERC-2981: NFT Royalty Standard
interface IERC2981 {
    // 查询某 token 的版税信息
    function royaltyInfo(
        uint256 tokenId,
        uint256 salePrice
    ) external view returns (address receiver, uint256 royaltyAmount);
}

contract RoyaltyNFT is ERC721, ERC2981 {
    // 统一版税：所有 token 相同
    constructor() ERC721("Royalty NFT", "ROYAL") {
        // 5% 版税，使用 basis points (1/10000)
        _setDefaultRoyalty(msg.sender, 500); // 500 bp = 5%
    }
    
    // 或者：不同 token 不同版税
    function mintWithRoyalty(
        address to,
        uint256 tokenId,
        address royaltyReceiver,
        uint96 feeNumerator
    ) external onlyOwner {
        _safeMint(to, tokenId);
        _setTokenRoyalty(tokenId, royaltyReceiver, feeNumerator);
    }
    
    // 必须 override supportsInterface
    function supportsInterface(bytes4 interfaceId)
        public view override(ERC721, ERC2981)
        returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
}
```

### 2. 市场合约中的版税执行

```solidity
contract RoyaltyEnforcingMarket {
    // 强制执行版税的市场合约
    function executeSale(
        address nftContract,
        uint256 tokenId,
        uint256 price
    ) external payable {
        // 查询版税
        (address royaltyReceiver, uint256 royaltyAmount) = 
            IERC2981(nftContract).royaltyInfo(tokenId, price);
        
        // 市场费 2.5%
        uint256 marketFee = (price * 250) / 10000;
        uint256 sellerAmount = price - royaltyAmount - marketFee;
        
        // 原子性支付：任何一步失败则全部回滚
        IERC721(nftContract).safeTransferFrom(seller, buyer, tokenId); // 需要额外参数
        
        if (royaltyAmount > 0) {
            payable(royaltyReceiver).transfer(royaltyAmount);
        }
        payable(market).transfer(marketFee);
        payable(seller).transfer(sellerAmount);
    }
    
    // 强制版税检查
    function _checkRoyalty(
        address nftContract,
        uint256 tokenId,
        uint256 salePrice,
        uint256 paidRoyalty
    ) internal view {
        (address receiver, uint256 expectedRoyalty) = 
            IERC2981(nftContract).royaltyInfo(tokenId, salePrice);
        
        if (receiver != address(0) && expectedRoyalty > 0) {
            require(
                paidRoyalty >= expectedRoyalty,
                "Insufficient royalty paid"
            );
        }
    }
}
```

### 3. Operator Filter Registry (OpenSea)

```solidity
// Operator Filter: 合约注册哪些市场/操作者可以被允许
// 如果 Blur 不在白名单中，合约拒绝其 transferFrom
contract FilteredNFT is ERC721 {
    IOperatorFilterRegistry public constant OPERATOR_FILTER_REGISTRY =
        IOperatorFilterRegistry(0x000000000000AAeB6D7670E522A718067333cd4E);
    
    constructor() ERC721("Filtered", "FILTER") {
        // 注册该合约
        OPERATOR_FILTER_REGISTRY.register(address(this));
        
        // 订阅默认黑名单
        OPERATOR_FILTER_REGISTRY.subscribe(address(this), address(0));
    }
    
    // 覆写 transferFrom 防止绕过的市场
    function setApprovalForAll(address operator, bool approved) public override {
        // 检查 operator 是否有权操作
        if (approved) {
            require(
                OPERATOR_FILTER_REGISTRY.isOperatorAllowed(address(this), operator),
                "operator not allowed"
            );
        }
        super.setApprovalForAll(operator, approved);
    }
    
    function transferFrom(address from, address to, uint256 tokenId) public override {
        // 在每次转移时检查
        // ... 
        super.transferFrom(from, to, tokenId);
    }
}
```

### 4. 版税分账 (Split)

```solidity
// 0xSplits: 版税收入自动分给多个受益方
// 如：艺术家 60%、工作室 25%、平台 15%
contract RoyaltySplit {
    struct Recipient {
        address account;
        uint32 percentAllocation; // 用 basis points
    }
    
    function distribute() external {
        uint256 totalBalance = address(this).balance;
        
        for (uint256 i = 0; i < recipients.length; i++) {
            Recipient memory r = recipients[i];
            uint256 amount = totalBalance * r.percentAllocation / 10000;
            
            if (amount > 0) {
                (bool success, ) = r.account.call{value: amount}("");
                require(success, "transfer failed");
            }
        }
    }
}

// 或者使用 0xSplits 工厂
// 创建的 Split 合约有独立的 ENS 子域名作为收款地址
```

### 5. 版税战争的攻防

```solidity
// 绕过版税的方式（仅作教学说明）
// 方式 1：Wrapped NFT（将 NFT 包装成新合约，新合约没有版税设置）
contract WrappedNFT is ERC721 {
    IERC721 public original;
    
    // 存入原 NFT → mint Wrapped NFT
    // 交易 Wrapped NFT → 没有版税
    // 提取原 NFT → burn Wrapped NFT
    
    // 这就是版税战争的核心——换一层包装就绕过了
}

// 防御方案：ERC-721 合约检查转移路径
contract RoyaltyProtected is ERC721 {
    // 维护一个「已验证的市场」列表
    mapping(address => bool) public verifiedMarkets;
    
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 tokenId,
        uint256 batchSize
    ) internal view override {
        // 如果是二级市场交易（from != address(0)），检查 to 是否是已验证市场
        if (from != address(0) && !verifiedMarkets[to]) {
            // 可选：要求版税以某种方式被支付
            // 但实际上这很难完全强制执行……
        }
    }
}
```

### 6. 版税设计的权衡

```typescript
// 各种版税执行方案的比较
interface RoyaltyApproaches {
  // 方案 1：社会规范（无强制）
  // OpenSea 2021-2022: 市场主动查询 ERC-2981 并支付
  // 问题：新市场可选择性忽略
  
  // 方案 2：黑名单
  // 合约在 transferFrom 中加入黑名单检查
  // 问题：黑名单维护成本，新市场不断出现
  
  // 方案 3：仅允许白名单市场转移
  // 合约只允许特定市场合约转移 NFT
  // 问题：限制可组合性、去中心化程度
  
  // 方案 4：协议层版税
  // 将版税编码进 token 本身（如 ERC-721C）
  // 在 transfer/approve 层面强制执行
  
  // 方案 5：经济激励
  // 创作者提供额外权益给在遵守版税的市场购买的用户
  // 如在 Blur 买的得不到空投权益
}
```

## 核心原理

### 版税为什么难以在链上强制执行？

NFT 版税的困境源于 ERC-721 标准的设计缺陷：**`transferFrom` 不经过任何市场合约**。

```mermaid
graph TD
    A["NFT 在 OpenSea 交易<br/>版税: 5% → OpenSea 合约扣除 ✅"] --> B["版税收到了"]
    C["NFT 在 Blur 交易<br/>版税: 可选 → 可能不付 ❌"] --> D["版税收不到"]
    E["NFT 钱包直转<br/>transferFrom → 零版税 ❌"] --> D
    F["NFT 在 LooksRare 交易<br/>版税: 按市场规则 → 不一致 ⚠️"] --> G["部分收到"]

    style B fill:#4ade80,color:#000
    style D fill:#f87171,color:#000
    style G fill:#fbbf24,color:#000
```

### 版税执行的三种路线

| 路线 | 机制 | 效果 | 风险 |
|------|------|------|------|
| 市场自愿 | 市场合约主动扣版税 | Blur 后基本崩溃 | 市场可取消 |
| 黑名单 | 对不付版税的市场禁用 `transferFrom` | 可被绕过（用包装合约） | 限制自由交易 |
| ERC-2981 | 标准化的版税查询接口 | 统一查询，不统一执行 | 仍是自愿的 |

根本矛盾：**可编程版税 = 可绕过版税**。因为 ERC-721 的 `transferFrom` 是开放函数，任何合约都可以调用——无法区分"付了版税的市场"和"没付版税的包装合约"。

## 面试核心

**Q1: 版税为什么这么难强制执行？**
> 因为 NFT 的转移本质上是一个 `transferFrom` 调用。市场合约调用这个函数时，NFT 合约无法区分「这是一笔二手交易」还是「用户在自转账」。即使检查 msg.sender 是已知市场，攻击者也可以写一个新合约包装 `transferFrom`——这在技术上无法阻止。版税的最终保障是市场自愿遵守。

**Q2: ERC-2981 和 Operator Filter Registry 的区别？**
> ERC-2981 是被动标准——告诉市场「应该付多少版税」，市场可以选择遵守或忽略。Operator Filter Registry 是主动机制——NFT 合约在其 transfer/approve 函数中检查调用者是否在黑名单上，主动阻止不付版税的市场。前者温和，后者强硬但有中心化风险。

**Q3: 如果版税真的无法被完全强制执行，创作者该怎么办？**
> 多种策略组合：(1) 在遵守版税的市场提供额外权益（空投、白名单）；(2) 部分版税 + 增加初次销售价格；(3) 转向订阅/Access Pass 模型而非版税；(4) 使用社区 token 绑定（持有 NFT 能获得治理权或分红，不通过版税通道）。

**Q4: ERC-1155 的版税如何处理？**
> ERC-2981 同样适用于 ERC-1155——`royaltyInfo(tokenId, salePrice)` 对 FT 和 NFT 都有效。对于 FT，`tokenId` 共享同一版税率（因为同一 id 的 token 是同质的），实际版税额 = `amount * perUnitRoyalty`。

## 参考资料

- [EIP-2981: NFT Royalty Standard](https://eips.ethereum.org/EIPS/eip-2981) — NFT 版税标准提案
- [OpenSea Royalties 文档](https://docs.opensea.io/docs/royalties) — OpenSea 版税机制和 Operator Filter
- [Manifold Royalty Registry](https://github.com/manifoldxyz/royalty-registry-solidity) — 跨市场版税注册表
- [Rarible Royalties](https://docs.rarible.org/reference/royalties/) — Rarible 版税标准和实现
- [EIP-4910: Royalty Bearing NFTs](https://eips.ethereum.org/EIPS/eip-4910) — 版税兼容 NFT 二级市场标准
- [Blur Royalty Policy](https://docs.blur.foundation/) — Blur 的版税政策和市场机制
