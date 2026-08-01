# ERC 标准：ERC20/721/1155/4337/4626/6551 详解

## 背景与痛点

以太坊的 ERC（Ethereum Request for Comments）标准既是技术规范也是社区共识。2015 年 Fabian Vogelsteller 提出 ERC20 时，目标是让所有代币共享同一套接口——钱包不需要为每个代币写定制代码。今天 ERC20 已成为加密货币的"HTTP 协议"，但它的设计缺陷（approve 的 race condition、没有回调通知）催生了 ERC223、ERC777 等改进尝试。

ERC721 在 2018 年 CryptoKitties 热潮中被标准化，使 NFT 从概念变成市值数十亿美金的资产类别。ERC1155 进一步融合了同质化与非同质化代币。而 ERC4337（账户抽象）、ERC4626（收益金库标准）、ERC6551（代币绑定账户）代表了新一代标准——它们不是"又一个代币类型"，而是从根本上改变用户与链上资产的交互方式。

痛点在于：每个 ERC 标准的**动机、核心接口、安全边界和与其他标准的组合方式**各不相同。面试中常见"ERC721 vs ERC1155 该如何选择"、"ERC4337 的 UserOperation 和传统 tx 有什么区别"、以及更深层的"EIP 到 ERC 的流程是怎样的"。

## 核心模块

### 1. ERC20 — 同质化代币

```solidity
// 核心接口
interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address to, uint256 amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address from, address to, uint256 amount) external returns (bool);

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
}

// ⚠️ 经典安全缺陷：approve 的 race condition
// 若 Alice 先 approve Bob 100 tokens，后改主意想改成 50：
// Bob 在 Alice 的 approve(50) 交易确认前，抢先执行 transferFrom(100)
// → Bob 得到了 100 + 50 = 150 tokens！
// 缓解方案：increaseAllowance / decreaseAllowance
```

```solidity
// 正确的 approve 模式
function safeApprove(address spender, uint256 amount) external {
    uint256 currentAllowance = allowance(msg.sender, spender);
    require(currentAllowance == 0 || amount == 0, "Reset to 0 first");
    _approve(msg.sender, spender, amount);
}
```

### 2. ERC721 — 非同质化代币（NFT）

```solidity
interface IERC721 {
    function ownerOf(uint256 tokenId) external view returns (address);
    function safeTransferFrom(address from, address to, uint256 tokenId) external;
    function transferFrom(address from, address to, uint256 tokenId) external;
    function approve(address to, uint256 tokenId) external;
    function getApproved(uint256 tokenId) external view returns (address);
    function setApprovalForAll(address operator, bool approved) external;
    function isApprovedForAll(address owner, address operator) external view returns (bool);

    event Transfer(address indexed from, address indexed to, uint256 indexed tokenId);
}

// ERC721 Metadata 扩展
interface IERC721Metadata {
    function name() external view returns (string memory);
    function symbol() external view returns (string memory);
    function tokenURI(uint256 tokenId) external view returns (string memory);
}
```

```solidity
// 完整示例：带版税的 ERC721
contract RoyaltyNFT is ERC721, ERC2981 {
    constructor() ERC721("ArtToken", "ART") {
        // 设置 5% 版税（500 basis points）
        _setDefaultRoyalty(msg.sender, 500);
    }

    function mint(address to, uint256 tokenId) external {
        _safeMint(to, tokenId);
    }

    // ERC2981：版税标准，marketplace 通过 royaltyInfo 查询
    function supportsInterface(bytes4 interfaceId)
        public view override(ERC721, ERC2981) returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
}
```

### 3. ERC1155 — 多代币标准

```solidity
interface IERC1155 {
    function safeTransferFrom(address from, address to, uint256 id, uint256 amount, bytes calldata data) external;
    function safeBatchTransferFrom(address from, address to, uint256[] calldata ids, uint256[] calldata amounts, bytes calldata data) external;
    function balanceOf(address account, uint256 id) external view returns (uint256);
    function balanceOfBatch(address[] calldata accounts, uint256[] calldata ids) external view returns (uint256[] memory);
    function setApprovalForAll(address operator, bool approved) external;
    function isApprovedForAll(address account, address operator) external view returns (bool);
}

contract GameItems is ERC1155 {
    constructor() ERC1155("https://game.example/api/item/{id}.json") {
        // id=0: 金币（同质化，fungible）
        _mint(msg.sender, 0, 1000000 * 10**18, ""); // 100万金币
        // id=1: 传说之剑（非同质化，只有一把）
        _mint(msg.sender, 1, 1, "");
        // id=2: 药水（半同质化，限 1000 瓶）
        _mint(msg.sender, 2, 1000, "");
    }
}
// ERC1155 优势：批量转账一次交易完成、共享同一合约地址（Gas 省）
```

### 4. ERC4337 — 账户抽象（Account Abstraction）

```solidity
// UserOperation 结构：替代传统 tx（EIP-4337）
struct UserOperation {
    address sender;             // 智能合约钱包地址
    uint256 nonce;              // 防重放
    bytes initCode;             // 钱包尚未部署时的创建代码
    bytes callData;             // 执行逻辑
    uint256 callGasLimit;
    uint256 verificationGasLimit;
    uint256 preVerificationGas;
    uint256 maxFeePerGas;
    uint256 maxPriorityFeePerGas;
    bytes paymasterAndData;     // 代付者（可为第三方支付 gas）
    bytes signature;
}
// 核心创新：用户不直接持有 gas token，可让第三方（paymaster）代付
// 入口点合约（EntryPoint）验证签名并执行
```

```solidity
// 简易 4337 钱包示例
contract SimpleAccount {
    address public owner;

    constructor(address _owner) { owner = _owner; }

    function execute(address dest, uint256 value, bytes calldata func) external {
        // EntryPoint 已验证签名
        (bool success, ) = dest.call{value: value}(func);
        require(success);
    }

    function validateUserOp(UserOperation calldata userOp)
        external view returns (uint256 validationData)
    {
        // 验证 ECDSA 签名
        bytes32 hash = keccak256(abi.encode(userOp));
        address signer = hash.toEthSignedMessageHash().recover(userOp.signature);
        if (signer == owner) return 0; // 验证通过
        return 1; // 验证失败
    }
}
```

### 5. ERC4626 — 收益金库标准

```solidity
// Tokenized Vault 标准接口（简化）
interface IERC4626 is IERC20 {
    function asset() external view returns (address);     // 底层资产
    function totalAssets() external view returns (uint256);
    function convertToShares(uint256 assets) external view returns (uint256);
    function convertToAssets(uint256 shares) external view returns (uint256);
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
    function mint(uint256 shares, address receiver) external returns (uint256 assets);
    function withdraw(uint256 assets, address receiver, address owner) external returns (uint256 shares);
    function redeem(uint256 shares, address receiver, address owner) external returns (uint256 assets);

    event Deposit(address indexed caller, address indexed owner, uint256 assets, uint256 shares);
    event Withdraw(address indexed caller, address indexed receiver, address indexed owner, uint256 assets, uint256 shares);
}
// Yearn V3、Aave V3 aToken、Compound cToken V3 都可包装为 ERC4626
// LayerZero 跨链金库可利用 ERC4626 的统一接口
```

### 6. ERC6551 — 代币绑定账户（Token Bound Account）

```solidity
// ERC6551：每个 NFT 拥有自己的智能合约钱包
// 核心注册表
interface IERC6551Registry {
    function createAccount(
        address implementation,
        bytes32 salt,
        uint256 chainId,
        address tokenContract,
        uint256 tokenId
    ) external returns (address);

    function account(
        address implementation,
        bytes32 salt,
        uint256 chainId,
        address tokenContract,
        uint256 tokenId
    ) external view returns (address);
}

// 使用场景：
// 1. NFT 持有其他资产（ETH/ERC20/其他 NFT）
// 2. NFT 作为 DAO 成员参与治理
// 3. 游戏角色自动管理装备和道具
// 4. Soulbound 场景：NFT 积累链上声誉
```

## 核心原理

### ERC20 approve 攻击的数学本质

ERC20 `approve` 的前置竞态（frontrunning race condition）本质是**交易排序的不确定性与状态依赖操作的冲突**：

```
时间线：
  t0: Alice 已 approve Bob 100 tokens
  t1: Alice 提交 approve(Bob, 50) — 意图是减少到 50
  t2: Bob 看到 t1 在 mempool，抢先发送 transferFrom(Alice, Bob, 100)
  t3: 矿工先打包 Bob 的 tx（更高 gas），后打包 Alice 的 tx
  
  结果：Bob 获得 100（在先的 tx）+ 50（新的 allowance）= 150 tokens!
```

问题的根因是 `approve(X)` 是对**绝对值的写操作**，而非相对于当前值的增减操作。如果 Alice 当前 allowance = 100，执行 `approve(50)` 和 Bob 的 `transferFrom(100)` 在同一个区块中的排序无关——因为两者操作的是不同 nonce 的不同 transaction，但引用同一个状态：

- 如果 `transferFrom(100)` 先执行：state[allowance] = 0（已消耗），然后 `approve(50)` 将 allowance 设为 50
- 如果 `approve(50)` 先执行：state[allowance] = 50，然后 `transferFrom(100)` revert（余额不足）

### ERC721 的 tokenId 独特性和 ERC1155 的合并设计

```mermaid
classDiagram
    class ERC20 {
        +totalSupply() uint256
        +balanceOf(address) uint256
        +transfer(address, uint256)
        +approve(address, uint256)
    }
    class ERC721 {
        +ownerOf(uint256) address
        +safeTransferFrom(address,address,uint256)
        +getApproved(uint256) address
        +setApprovalForAll(address,bool)
        tokenId → 唯一性保证
    }
    class ERC1155 {
        +balanceOf(address, uint256) uint256
        +safeTransferFrom(address,address,uint256,uint256,bytes)
        +safeBatchTransferFrom(address,address,uint256[],uint256[],bytes)
        id 可有多份副本
    }
    ERC20 <|-- ERC1155: 同质化扩展
    ERC721 <|-- ERC1155: 非同质化扩展
    
    note for ERC1155 "单合约支持<br/>同质化+非同质化+半同质化"
```

ERC1155 批处理的核心价值：发送 100 种不同的游戏道具给一个玩家，只需 1 笔交易（1 次 gas 开销），而 ERC721 需要 100 笔独立的 `safeTransferFrom`。这在游戏、NFT 空投等场景节省数百倍的 Gas。

### ERC4337 EntryPoint 的验证-执行分离与 DoS 防御

ERC4337 引入了一个精巧的**验证-执行两阶段 Gas 经济模型**来防止 DoS 攻击：

```
Phase 1: Validation（验证阶段）
  - 调用 account.validateUserOp()
  - 验证签名、nonce、paymaster 数据
  - Gas 由 sender 的 deposit 支付
  - ❗ 禁止访问外部合约（只能检查自己的 storage）
  - ❗ 禁止使用 banned opcodes（GAS, TIMESTAMP 等）

Phase 2: Execution（执行阶段）
  - 调用 account.execute() 或 paymaster 逻辑
  - 实际执行用户操作
  - Gas 由 paymaster 或 sender 支付
  - ✅ 可以调用任何外部合约
```

这种分离确保：即使有大量恶意 UserOperation 在 mempool 中，bundler 可以快速模拟验证阶段并丢弃无效的 UserOperation，不消耗真实链上 Gas。

## 面试痛点与核心逻辑

### Q1: ERC20 的 approve 攻击（front-running）有哪些缓解方案？

**核心逻辑**：(1) increaseAllowance/decreaseAllowance 避免覆盖；(2) ERC20Permit（EIP-2612）用链下签名取代 approve，不触及链上 allowance；(3) 将 allowance 从 X 改为 Y 时先设 0 再设新值（两个独立 tx 仍有竞态，但组合攻击难度更高）；(4) 应用层检查 `tx.origin` 或使用 flashbots 防抢跑。

### Q2: ERC1155 为什么不能完全替代 ERC721？

**核心逻辑**：ERC1155 不强制每个 tokenId 的唯一性——id=1 可以有 1000 个副本（半同质化）。ERC721 保证每个 tokenId 的全局唯一性，ownerOf(tokenId) 返回单一地址。OpenSea 等 marketplace 需要 ERC721 的转移事件来追踪 NFT 所有权，ERC1155 的 TransferSingle/TransferBatch 事件模型不同。此外，ERC1155 的 `approve` 只有全局 operator 模式（setApprovalForAll），没有单 token 授权（这对 DeFi 借贷很重要）。

### Q3: ERC4337 入口点（EntryPoint）如何防止 DoS 攻击？

**核心逻辑**：(1) EntryPoint 模拟执行 `validateUserOp` 前的 gas 检查——若验证失败则直接丢弃，不消耗 bundle 的 gas；(2) 分离 verificationGasLimit 和 callGasLimit——验证部分失败不消耗执行 gas；(3) 信誉系统：paymaster 和 aggregator 若导致 batch 失败会被降级；(4) EntryPoint 本身不存储用户状态，无状态→无重放。简言之，validation 失败向 sender 收费，execution 失败向 paymaster 收费。

### Q4: ERC4626 的 `previewDeposit`/`previewMint` 返回值是否可靠？

**核心逻辑**：这些是 view 函数，返回值是当前状态的快照，与实际执行可能不一致（前一个交易改变了 totalAssets）。deposit/mint 在交易执行时才锁定最终汇率。DeFi 聚合器通常用 `maxDeposit`/`maxMint`（考虑限额）+ `previewDeposit` 的链下计算，然后通过 `deposit(assets, receiver)` 执行，用返回值而非 expect 精确数量（接受滑点）。

### Q5: ERC6551 的 Token Bound Account 会带来哪些新的安全风险？

**核心逻辑**：(1) NFT 转卖后，TBA 中的资产随 NFT 转移（买家获得历史积累的资产），可能造成价格操纵或"毒资产"转移；(2) TBA 创建函数用 CREATE2，salt 若可预测则地址被抢跑；(3) TBA 与 DeFi 协议交互时权限是 TBA 合约而非 NFT holder——如果协议用 `msg.sender == ownerOf(tokenId)` 检查需要适配；(4) 递归所有权：NFT A 的 TBA 持有 NFT B，B 的 TBA 持有……需要设置深度限制。

## 参考资料

- [EIP-20: Token Standard](https://eips.ethereum.org/EIPS/eip-20) — ERC20 同质化代币标准提案
- [EIP-721: Non-Fungible Token Standard](https://eips.ethereum.org/EIPS/eip-721) — ERC721 非同质化代币标准提案
- [EIP-1155: Multi Token Standard](https://eips.ethereum.org/EIPS/eip-1155) — ERC1155 多代币标准提案（同质化+非同质化）
- [Ethereum Token Standards](https://ethereum.org/en/developers/docs/standards/tokens/) — 以太坊官方代币标准概述
- [EIP-4626: Tokenized Vault Standard](https://eips.ethereum.org/EIPS/eip-4626) — 收益聚合金库标准
- [EIP-2612: Permit Extension for ERC20](https://eips.ethereum.org/EIPS/eip-2612) — 无 Gas 审批提案
- [OpenZeppelin Token Implementations](https://docs.openzeppelin.com/contracts/5.x/tokens) — 各 ERC 标准的参考实现
