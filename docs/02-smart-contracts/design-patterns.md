# 合约设计模式：代理升级、工厂、钻石标准、提款模式、检查-效果-交互

## 背景与痛点

智能合约一旦部署就不可修改——这是区块链的核心价值，也是开发者最大的噩梦。代码中有 bug 怎么办？业务逻辑需要升级怎么办？传统 Web2 只需一次热更新，但在链上你需要提前设计升级路径。

常见的模式痛点：
- **可升级性悖论**：用户既想要"代码即法律"的确定性，又要求项目能修 bug。透明的代理模式解决了升级问题，但引入了 storage 碰撞、选择器冲突和中心化风险。
- **合约大小限制**：EIP-170 规定合约字节码不能超过 24,576 字节（约 24KB）。复杂协议（如 Uniswap V3、Aave V3）轻松突破此限制，需要架构上的"分而治之"。
- **资金安全**：提款模式（Pull over Push）和检查-效果-交互模式不是可选的"最佳实践"，而是防止重入攻击的底线要求。
- **Gas 优化**：工厂模式批量部署合约、钻石标准的"功能面"切分——这些不是过度设计，是链上经济模型下的必然需求。

## 核心模块

### 1. 代理升级模式（Transparent / UUPS / Beacon）

```solidity
// === UUPS 代理模式（推荐）===
// 升级逻辑在 implementation 中，proxy 极简
contract UUPSProxy {
    address public implementation;
    constructor(address _impl) { implementation = _impl; }

    fallback() external payable {
        address impl = implementation;
        assembly {
            calldatacopy(0, 0, calldatasize())
            let result := delegatecall(gas(), impl, 0, calldatasize(), 0, 0)
            returndatacopy(0, 0, returndatasize())
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }
}

// Implementation 中包含 upgradeTo 逻辑
contract MyContractV1 is UUPSUpgradeable {
    uint256 public value;
    function setValue(uint256 _val) external { value = _val; }
    // _authorizeUpgrade 由 UUPSUpgradeable 调用
    function _authorizeUpgrade(address) internal override onlyOwner {}
}

// V2 升级时保持 storage 布局一致
contract MyContractV2 is UUPSUpgradeable {
    uint256 public value;
    string public name; // ✅ 追加 slot 1，不影响 slot 0
    // ❌ 不能删除或重排已有变量
}
```

### 2. 工厂模式（Factory + CREATE2）

```solidity
// 工厂模式：批量部署同构合约
contract PairFactory {
    event PairCreated(address token0, address token1, address pair);

    function createPair(address tokenA, address tokenB)
        external returns (address pair)
    {
        // 确定性地址计算
        bytes32 salt = keccak256(abi.encodePacked(tokenA, tokenB));
        bytes memory bytecode = type(UniswapV2Pair).creationCode;

        assembly {
            pair := create2(0, add(bytecode, 0x20), mload(bytecode), salt)
        }
        IUniswapV2Pair(pair).initialize(tokenA, tokenB);
        emit PairCreated(tokenA, tokenB, pair);
    }
}

// 预测地址（在部署前即可知道合约地址）
function predictAddress(address factory, address tokenA, address tokenB)
    public pure returns (address)
{
    bytes32 salt = keccak256(abi.encodePacked(tokenA, tokenB));
    bytes32 initCodeHash = keccak256(type(UniswapV2Pair).creationCode);
    return address(uint160(uint256(keccak256(abi.encodePacked(
        bytes1(0xff), factory, salt, initCodeHash
    )))));
}
```

### 3. 钻石标准（EIP-2535 Diamonds）

```solidity
// 钻石标准：突破 24KB 限制，按"功能面"组织合约
contract Diamond {
    // 每个函数选择器映射到一个 facet 地址
    mapping(bytes4 => address) public facets;

    // 注册功能面
    function diamondCut(FacetCut[] memory _cuts) external onlyOwner {
        for (uint i = 0; i < _cuts.length; i++) {
            for (uint j = 0; j < _cuts[i].selectors.length; j++) {
                facets[_cuts[i].selectors[j]] = _cuts[i].facet;
            }
        }
    }

    fallback() external payable {
        address facet = facets[msg.sig];
        require(facet != address(0), "Function not found");
        assembly {
            calldatacopy(0, 0, calldatasize())
            let result := delegatecall(gas(), facet, 0, calldatasize(), 0, 0)
            returndatacopy(0, 0, returndatasize())
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }
}
// 优点：无 24KB 限制、按模块升级、Gas 略高于单合约但低于多个独立合约
// 缺点：存储冲突管理复杂、调试困难、需要专用工具（hardhat-diamond-abi）
```

### 4. 提款模式（Pull over Push）

```solidity
// ❌ 推送模式：危险！
contract BadAuction {
    function finalizeAll() external {
        for (uint i = 0; i < bidders.length; i++) {
            // 若任一 bidder 是恶意合约（fallback revert），所有退款阻塞
            payable(bidders[i]).transfer(refunds[i]);
        }
    }
}

// ✅ 提款模式：安全
contract GoodAuction {
    mapping(address => uint256) public pendingReturns;

    function claimRefund() external {
        uint256 amount = pendingReturns[msg.sender];
        require(amount > 0, "No refund");
        pendingReturns[msg.sender] = 0; // 先更新状态
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok, "Transfer failed");
    }
}
```

### 5. 检查-效果-交互（Checks-Effects-Interactions）

```solidity
contract SecureVault {
    mapping(address => uint256) public balances;

    // ✅ 正确顺序：检查→效果→交互
    function withdraw(uint256 amount) external {
        // 1. 检查（Checks）
        require(amount <= balances[msg.sender], "Insufficient");

        // 2. 效果（Effects）——先更新状态
        balances[msg.sender] -= amount;

        // 3. 交互（Interactions）——最后才调用外部合约
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok, "Transfer failed");
    }
    // 即使 msg.sender 在 receive() 中重入 withdraw()，
    // balances 已经扣减，重入时 checks 会失败
}
```

## 核心原理

### DELEGATECALL 的上下文转发与 Storage 布局约束

代理模式的核心机制是 DELEGATECALL——一条将代码逻辑与存储上下文分离的 EVM 指令。理解其底层语义是避免灾难性升级错误的关键：

```
Proxy.storage  ←→  Implementation.code
(数据在这)          (逻辑在这)

用户调用 Proxy → Proxy.fallback() → delegatecall(implementation)
  → 执行 Implementation.function()
  → 所有 SLOAD/SSTORE 读取的是 Proxy 的 storage！
  → msg.sender 仍为用户地址
  → address(this) 为 Proxy 地址
```

**Storage 布局的强制约束**：由于 storage 是按槽位（slot）编号的，从 slot 0 开始连续排列，两个合约版本必须保持：
- 不能删除已有变量（会导致后续变量槽位前移）
- 不能在已有变量之前插入（同上）
- 不能改变变量类型（会导致解码错误）

```mermaid
graph TD
    subgraph V1["V1 存储布局"]
        S0_V1["slot 0: uint256 value"]
        S1_V1["slot 1: address owner"]
        S2_V1["slot 2: uint256 fee"]
    end
    subgraph V2_OK["V2 正确的存储布局"]
        S0_V2["slot 0: uint256 value ✅"]
        S1_V2["slot 1: address owner ✅"]
        S2_V2["slot 2: uint256 fee ✅"]
        S3_V2["slot 3: string name ✅ 追加"]
    end
    subgraph V2_BAD["V2 错误的存储布局"]
        S0_BAD["slot 0: address owner ← 移位!"]
        S1_BAD["slot 1: uint256 value ← 错位!"]
        S2_BAD["slot 2: string name"]
    end
    V1 --> V2_OK
    V1 -.->|❌ 删除+重排| V2_BAD
    style V2_OK fill:#4ade80,color:#000
    style V2_BAD fill:#f87171,color:#000
```

### Transparent Proxy vs UUPS 的选择器冲突解决

这两种代理模式的根本区别在于**升级函数的位置**：

```mermaid
sequenceDiagram
    participant User as 用户
    participant Proxy as 代理合约
    participant Admin as 管理员
    participant Impl as 实现合约V2

    Note over Proxy,Impl: Transparent Proxy
    User->>Proxy: call transfer()
    Proxy->>Proxy: msg.sender == admin?<br/>Yes→管理函数 / No→fallback
    Proxy->>Impl: delegatecall transfer()
    
    Note over Proxy,Impl: UUPS Proxy
    User->>Proxy: call transfer()
    Proxy->>Impl: delegatecall transfer()
    Admin->>Proxy: call upgradeTo(V2)
    Proxy->>Impl: delegatecall upgradeTo(V2)
    Impl->>Impl: 修改 storage 中的 implementation 地址
```

Transparent Proxy 的代理合约需要区分"发给 admin 的升级调用"和"发给用户的 fallback 调用"——这要求 `admin != address(0)` 且 proxy 检查 `msg.sender == admin`。开销：每次非 admin 调用多一次 SLOAD（约 2100 gas）。

UUPS 将升级逻辑放在 implementation 中，proxy 只做纯转发——更 gas 高效且没有选择器冲突。但风险是：V2 若不包含升级函数，合约永久无法升级。

### CREATE2 确定性部署的哈希构造

CREATE2 的地址公式体现了以太坊地址推导的密码学严谨性：

```
address = keccak256(0xff + sender + salt + keccak256(init_code))[12:]
```

这四个组成部分各自有安全意义：
- `0xff`（1 字节）：防与 CREATE 冲突的魔数（EIP-1014）
- `sender`（20 字节）：部署者地址——防跨工厂伪造
- `salt`（32 字节）：用户提供的确定性参数——Uniswap 用 tokenA+tokenB 作为 salt
- `keccak256(init_code)`（32 字节）：初始化代码的哈希——init_code 不同（包括构造函数参数不同）则地址不同

任何一环变化都会产生完全不同的地址。这也是"反事实地址"（counterfactual address）的密码学基础——你可以在部署前确定合约地址。

## 面试痛点与核心逻辑

### Q1: Transparent Proxy 和 UUPS 的核心区别？选哪个？

**核心逻辑**：Transparent Proxy 将升级逻辑放在 Proxy 中，管理员通过 Proxy 直接调用升级函数。UUPS 将升级逻辑放在 Implementation 中，Proxy 只做 delegatecall。UUPS 的优势：Proxy 更小（降低部署 Gas 约 30%）、所有方法通过同一 delegatecall（无选择器冲突）。但风险是 V2 若忘记包含 upgradeTo 函数，合约永久无法升级。推荐新项目用 UUPS。

### Q2: 为什么 CREATE2 不能覆盖已有合约？

**核心逻辑**：EIP-1014 明确规定：如果地址上已有代码或 nonce 非零，CREATE2 返回失败但不 revert（返回 address(0)）。这是为了防止新部署覆盖已有合约导致资金锁死。Uniswap V2 利用此特性：如果 pair 已存在则跳过部署直接返回地址。

### Q3: 钻石标准与「一个 Proxy + 多个 Implementation」的差异？

**核心逻辑**：多 Proxy 方案每个合约有独立 storage 和 24KB 限制，跨合约调用需 CALL（Gas 成本高）。钻石标准所有 facet 共享一个 storage 通过 delegatecall，函数间调用零额外成本。但 cost 是 storage 管理风险——所有 facet 共享一个 slot 空间，需通过 DiamondStorage 模式隔离：`keccak256("diamond.standard.storage")` 作为基槽位。

### Q4: 重入攻击除了检查-效果-交互，还有哪些防御手段？

**核心逻辑**：(1) ReentrancyGuard（OpenZeppelin 的 nonReentrant modifier，使用瞬态状态 _status 标记锁定）；(2) 提款模式避免自动转账；(3) 限制 Gas（transfer 的 2300 gas，但不可靠）；(4) pull-based 资金归集（先记账，后统一清算）。重入的本质是"外部调用可重入原合约"，任何包含 `call`/`send`/`transfer` 的代码路径都需要审视。

### Q5: 工厂模式中 `new` 和 `create2` 的 Gas 差异？

**核心逻辑**：两者部署 Gas 相同（合约创建代码执行成本），但 CREATE2 有额外 SHA3 哈希成本。区别在于 Gas 之外：CREATE2 的地址可预测（可用于反事实地址、L2 的预部署），`new` 的地址依赖工厂的 nonce 不可预测。注意 CREATE2 的 initcode 不同则地址不同——包括构造函数参数。

## 参考资料

- [OpenZeppelin Proxy Patterns](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies) — OpenZeppelin 代理升级模式完整文档
- [EIP-1967: Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967) — 代理合约存储槽位标准，防 storage 冲突
- [EIP-1822: UUPS (Universal Upgradeable Proxy Standard)](https://eips.ethereum.org/EIPS/eip-1822) — UUPS 可升级代理标准
- [EIP-2535: Diamond Standard](https://eips.ethereum.org/EIPS/eip-2535) — 多面代理（Diamond）标准，解决合约大小限制
- [EIP-1014: Skinny CREATE2](https://eips.ethereum.org/EIPS/eip-1014) — CREATE2 操作码规范，确定性部署地址
- [Solidity Patterns (fravoll)](https://fravoll.github.io/solidity-patterns/) — Solidity 设计模式汇总（含 Access Restriction、Factory 等）
- [RareSkills Smart Contract Design Patterns](https://www.rareskills.io/post/solidity-design-patterns) — 常见智能合约设计模式的系统讲解
