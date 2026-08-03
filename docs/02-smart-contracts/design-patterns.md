# 合约设计模式：代理升级、工厂、钻石标准、提款模式、检查-效果-交互

## 学习路线图

```mermaid
graph TD
    START["🚀 开始学习"] --> PROXY["1. 代理升级模式<br/>Transparent / UUPS / Beacon"]
    PROXY --> FACTORY["2. 工厂模式<br/>CREATE vs CREATE2"]
    FACTORY --> DIAMOND["3. 钻石标准<br/>EIP-2535 多面代理"]
    DIAMOND --> PULL["4. 提款模式<br/>Pull over Push"]
    PULL --> CEI["5. 检查-效果-交互<br/>CEI 模式"]
    CEI --> OTHERS["6. 其他补充模式<br/>重入锁 / 紧急停止 / 承诺-揭示"]

    PROXY --> |"核心基础"| DELEGATECALL["DELEGATECALL 机制<br/>Storage 布局约束"]
    FACTORY --> |"地址预测"| CREATE2_ADDR["CREATE2 地址公式<br/>反事实地址"]
    PULL --> |"安全哲学"| REENTRANCY["重入攻击防御体系"]
    CEI --> |"执行顺序"| REENTRANCY

    style START fill:#10b981,color:#000
    style PROXY fill:#3b82f6,color:#fff
    style FACTORY fill:#3b82f6,color:#fff
    style DIAMOND fill:#8b5cf6,color:#fff
    style PULL fill:#ef4444,color:#fff
    style CEI fill:#ef4444,color:#fff
    style OTHERS fill:#6b7280,color:#fff
    style DELEGATECALL fill:#f59e0b,color:#000
    style CREATE2_ADDR fill:#f59e0b,color:#000
    style REENTRANCY fill:#dc2626,color:#fff
```

## 背景与痛点

智能合约一旦部署就不可修改——这是区块链的核心价值，也是开发者最大的噩梦。代码中有 bug 怎么办？业务逻辑需要升级怎么办？传统 Web2 只需一次热更新，但在链上你需要提前设计升级路径。

常见的模式痛点：

- **可升级性悖论**：用户既想要"代码即法律"的确定性，又要求项目能修 bug。透明的代理模式解决了升级问题，但引入了 storage 碰撞、选择器冲突和中心化风险。
- **合约大小限制**：EIP-170 规定合约字节码不能超过 24,576 字节（约 24KB）。复杂协议（如 Uniswap V3、Aave V3）轻松突破此限制，需要架构上的"分而治之"。
- **资金安全**：提款模式（Pull over Push）和检查-效果-交互模式不是可选的"最佳实践"，而是防止重入攻击的底线要求。
- **Gas 优化**：工厂模式批量部署合约、钻石标准的"功能面"切分——这些不是过度设计，是链上经济模型下的必然需求。

---

## 一、代理升级模式（Proxy Upgrade Pattern）

> 📖 **详细内容见：[合约升级机制深度详解](/02-smart-contracts/upgrades)**——包含 Transparent/UUPS/Beacon 的完整流程图、CREATE2 深度解析、多签+时间锁升级实战。
> 本文仅提供概述，建议先阅读独立文章获取完整理解。

### 1.1 为什么需要代理模式？——不可变性的代价

智能合约的不可变性是一把双刃剑：

```
传统 Web2 应用：        智能合约（无代理）：
  ┌─────────┐             ┌─────────┐
  │  v1.0   │             │  v1.0   │  ← 部署后永久固定
  │  Bug!   │──热更新──▶  │  Bug!   │  ← 无法修改！
  └─────────┘             └─────────┘
                                │
                    只能重新部署新合约
                    但：新地址 ≠ 旧地址
                    • 用户需要迁移到新地址
                    • 所有 approvals 失效
                    • 流动性割裂
                    • 前端 / SDK 全部要改
```

代理模式的核心思想是**分离逻辑与数据**：Proxy 持有 storage（数据），Implementation 持有 logic（代码），用户始终与 Proxy 交互，Proxy 通过 `DELEGATECALL` 将调用转发到 Implementation。

```
用户 ──调用──▶  Proxy 合约           Implementation V1
                ├─ storage（数据）     ├─ 业务逻辑 v1
                └─ fallback()          └─ upgradeTo(v2)
                     │                      │
                     └── DELEGATECALL ──────┘
                     （用 Proxy 的 storage 执行 Impl 的代码）
```

### 1.2 三种代理模式对比

| 维度 | Transparent Proxy | UUPS Proxy | Beacon Proxy |
|------|-------------------|------------|--------------|
| **升级逻辑位置** | Proxy 合约中 | Implementation 合约中 | Beacon 合约中 |
| **Proxy 大小** | 大（包含 admin + 升级逻辑） | 小（纯转发） | 最小（只查 Beacon 地址） |
| **Gas 开销（每次调用）** | 高（需判断 `msg.sender == admin`，额外 SLOAD） | 低（直接 delegatecall） | 低（但多一次 Beacon 查询） |
| **选择器冲突** | 由 Proxy 判断规避 | 不存在（所有调用都转发） | 不存在 |
| **部署 Gas** | 最高 | 中 | 低（一个 Beacon 服务多个 Proxy） |
| **升级风险** | 管理员私钥泄露 = 合约被劫持 | V2 忘记 upgradeTo = 永久锁定 | Beacon 被攻击 = 所有 Proxy 沦陷 |
| **适用场景** | 老项目兼容 | **新项目首选** | 大量同构合约批量升级 |
| **复杂度** | 中 | 低 | 中 |
| **OpenZeppelin 支持** | `TransparentUpgradeableProxy` | `UUPSUpgradeable` | `BeaconProxy` + `UpgradeableBeacon` |

### 1.3 各代理模式工作原理详解

#### Transparent Proxy（透明代理）

**工作原理**：admin 和普通用户调用同一条路径进入 Proxy。Proxy 在 fallback 中检查 `msg.sender`：

- 如果 `msg.sender == admin` → 执行 Proxy 自身的升级/管理逻辑（不 delegatecall）
- 如果 `msg.sender != admin` → 无条件 delegatecall 到 Implementation

这意味着 admin 无法调用 Implementation 中的同名函数——这就是"透明"的含义：admin 看 Proxy 是管理界面，用户看 Proxy 是业务界面，互相透明。

```solidity
// Transparent Proxy 的 fallback 简化逻辑
fallback() external payable {
    if (msg.sender == _admin()) {
        // admin 调用 → 执行 Proxy 自身的升级逻辑
        _fallbackForAdmin();
    } else {
        // 普通用户 → delegatecall 到 implementation
        _delegate(_implementation());
    }
}
```

**Gas 开销来源**：每次非 admin 调用都需要从 storage 读取 `_admin()`（~2100 gas），这是透明代理的固有成本。

#### UUPS Proxy（通用可升级代理标准，EIP-1822）

**工作原理**：Proxy 极简——只存储 implementation 地址，fallback 无条件 delegatecall。升级函数 `upgradeTo(address)` 定义在 Implementation 中：

```solidity
// UUPS Proxy（极简）
contract UUPSProxy {
    address private immutable _IMPLEMENTATION_SLOT =
        uint160(0);  // 实际使用 EIP-1967 槽位

    fallback() external payable {
        assembly {
            // 无条件 delegatecall，无选择器判断
            calldatacopy(0, 0, calldatasize())
            let result := delegatecall(gas(), sload(_IMPLEMENTATION_SLOT), 0, calldatasize(), 0, 0)
            returndatacopy(0, 0, returndatasize())
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }
}

// Implementation 中包含 upgradeTo
contract MyContractV1 is UUPSUpgradeable {
    function _authorizeUpgrade(address newImpl) internal override onlyOwner {}
    // upgradeTo 由 UUPSUpgradeable 提供，写入 Proxy 的 storage slot
}
```

**关键风险**：如果 V2 的 Implementation 遗漏了 `_authorizeUpgrade` 函数或 `UUPSUpgradeable` 继承，合约将**永久无法升级**。这是 UUPS 最著名的陷阱。

#### Beacon Proxy（信标代理）

**工作原理**：引入一个中间层 Beacon 合约，存储"当前 implementation 地址"。所有 Proxy 都指向同一个 Beacon，升级时只需更新 Beacon 中的地址：

```
          Beacon 合约
         ┌──────────────┐
         │ impl = V2    │ ← 一次升级，所有 Proxy 自动指向 V2
         └──────┬───────┘
       ┌────────┼────────┐
       ▼        ▼        ▼
   Proxy A   Proxy B   Proxy C    ← 全部 delegatecall 到同一个 V2
```

**适用场景**：当你有大量同构合约需要统一升级时（如一个 NFT 系列的每个 token 合约），Beacon 是最优解。但代价是：Beacon 成为单点故障——攻击 Beacon 即可劫持所有 Proxy。

### 1.4 Storage 碰撞原理与 Unstructured Storage 解决方案

**什么是 Storage 碰撞？**

EVM 的 storage 是一个巨大的 key-value 存储，Solidity 编译器按声明顺序将变量映射到槽位（slot 0, 1, 2...）。问题在于：

```
如果 Proxy 和 Implementation 都从 slot 0 开始分配变量：

Proxy:                    Implementation:
  slot 0: owner             slot 0: totalSupply
  slot 1: implementation    slot 1: name

当 delegatecall 执行 Implementation 的逻辑时，
Implementation 写入 slot 0 → 实际上覆盖了 Proxy 的 owner！
Implementation 写入 slot 1 → 实际上覆盖了 Proxy 的 implementation！
→ 💥 灾难性后果：合约地址被覆盖，永久不可用
```

**OpenZeppelin 的解决方案：Unstructured Storage（EIP-1967）**

不使用编译器分配的固定槽位，而是用**伪随机槽位**存储 Proxy 的关键变量：

```
传统分配（冲突）:
  slot 0: owner
  slot 1: implementation  ← 与 Impl 的 slot 1 冲突！

EIP-1967 无结构存储（安全）:
  slot[keccak256("eip1967.proxy.implementation") - 1]: implementation  ← 伪随机位置
  slot[keccak256("eip1967.proxy.admin") - 1]:           admin
  slot 0: owner                    ← Impl 可以安全使用
  slot 1: totalSupply              ← Impl 可以安全使用
```

**为什么是 `keccak256(...) - 1` 而不是 `keccak256(...)`？**

理论上两个都安全。减去 1 是为了让槽位不落在 `0` 附近（编译器分配的槽位从 0 开始连续增长），进一步降低心理上的"可能冲突"感。概率上，与编译器分配的任何槽位碰撞的概率是 `1/2²⁵⁶`，实际为 0。

```mermaid
graph LR
    subgraph "编译器分配空间"
        S0["slot 0"]
        S1["slot 1"]
        S2["slot 2"]
        S3["..."]
    end
    subgraph "EIP-1967 伪随机空间"
        R1["slot keccak256(...) - 1<br/>≈ 2²⁵⁶ - 1"]
    end
    S3 -.->|"碰撞概率 1/2²⁵⁶ ≈ 0"| R1
    style R1 fill:#4ade80,color:#000
```

---

## 二、工厂模式（Factory Pattern）

### 2.1 基本概念

工厂模式用于**批量部署同构合约**。真实世界的典型场景：

- **Uniswap V2**：`UniswapV2Factory` 为每个交易对部署一个 `UniswapV2Pair`
- **ERC-4337**：`EntryPoint` 工厂模式部署智能账户
- **EIP-1167 Minimal Proxy**：工厂部署极简代理（克隆工厂），为每个用户创建独立钱包

### 2.2 CREATE vs CREATE2 完整对比

| 维度 | CREATE | CREATE2 |
|------|--------|---------|
| **操作码** | `0xF0` | `0xF5` |
| **引入** | 以太坊创世 | EIP-1014（Constantinople 升级） |
| **地址决定因素** | `keccak256(sender, nonce)` | `keccak256(0xFF, sender, salt, keccak256(init_code))` |
| **地址可预测性** | ❌ 不可预测（依赖 nonce，受其他交易影响） | ✅ 完全可预测（不依赖 nonce） |
| **地址稳定性** | 地址随 nonce 变化 | 只要 (sender, salt, init_code) 不变，地址固定 |
| **Gas 成本** | 基准 | 基准 + SHA3 哈希的额外成本（~30 gas + 6 gas/word） |
| **覆盖行为** | 天然不可能（nonce 单调递增） | 地址已有代码时**静默失败**，返回 `address(0)` |

### 2.3 CREATE2 的地址公式与反事实地址

```
address = keccak256(0xFF ‖ sender ‖ salt ‖ keccak256(init_code))[12:]

┌─────┬──────────┬──────────────────────┬──────────────────────────┐
│ 0xFF│  sender  │        salt          │  keccak256(init_code)    │
│ 1B  │   20B    │        32B           │          32B             │
│ 魔数 │  部署者  │    确定性参数         │    初始化代码哈希          │
└─────┴──────────┴──────────────────────┴──────────────────────────┘
```

**四个参数的安全意义**：

1. **`0xFF`**（1 字节）：防与 CREATE 地址碰撞的魔数
2. **`sender`**（20 字节）：部署者地址——防跨工厂伪造地址
3. **`salt`**（32 字节）：用户可控的确定性参数——Uniswap 用 `keccak256(tokenA, tokenB)` 确保同一 pair 始终部署到同一地址
4. **`keccak256(init_code)`**（32 字节）：初始化代码哈希——`init_code` 不同（含不同构造参数），地址不同

**反事实地址（Counterfactual Address）**的应用：

- **L2 预部署**：Optimism/Arbitrum 在 L2 上使用 CREATE2 将 L1 合约"映射"到相同的 L2 地址
- **确定性质押**：用户可以先计算质押合约地址再向其转账，再部署合约
- **Uniswap V2 pair 地址预测**：前端在 pair 部署前即可显示交易页面

```mermaid
sequenceDiagram
    participant User as 用户
    participant Factory as 工厂合约
    participant Chain as 区块链

    Note over User,Chain: CREATE2 确定性部署流程
    User->>User: 计算 salt = keccak256(tokenA, tokenB)
    User->>User: 预测 pair 地址 = keccak256(0xFF, factory, salt, keccak256(init_code))[12:]
    
    User->>Factory: createPair(tokenA, tokenB)
    Factory->>Factory: 检查地址上是否已有代码
    alt 地址为空
        Factory->>Chain: create2(0, init_code, salt)
        Chain-->>Factory: 部署成功，返回预测地址
    else 地址已有代码
        Factory-->>User: 跳过部署，直接返回已有地址
    end
```

### 2.4 EIP-1167 Minimal Proxy（克隆工厂）

当需要部署大量功能相同的合约时（如每个用户一个独立钱包），完整部署每个合约的 Gas 成本不可接受。EIP-1167 定义了一个极简代理合约：

```
EIP-1167 代理合约字节码（仅 45 字节）：
  3d602d80600a3d3981f3...
  
工作原理：
  - 构造函数中写入 implementation 地址到 bytecode
  - 运行时直接 delegatecall 到该地址
  - 每个克隆只需要 ~55,000 gas（vs 完整部署 ERC20 需要 ~1,200,000 gas）
  
节省比例：~95%
```

---

## 三、钻石标准（EIP-2535 Diamonds）

### 3.1 为什么需要钻石标准？

EIP-170 规定合约最大字节码为 24,576 字节。单个合约的完整实现经常突破这个限制：

```
Uniswap V3 合约估算：        Aave V3 合约估算：
├─ Pool 逻辑: ~15KB          ├─ LendingPool: ~12KB
├─ Position 管理: ~10KB      ├─ 闪电贷: ~8KB
├─ Oracle: ~8KB              ├─ 利率模型: ~6KB
├─ Swap 路由: ~12KB          ├─ 清算逻辑: ~10KB
└─ 总计: ~45KB ❌            └─ 总计: ~36KB ❌
```

传统方案"一个 Proxy + 多个 Implementation"的局限：每个 Implementation 有独立的 24KB 限制和独立的 storage，跨合约调用需要 CALL（Gas 贵）。钻石标准让**所有 facet 共享一个 storage**，通过 delegatecall 实现零额外成本调用。

### 3.2 钻石切割（Diamond Cut）

"钻石切割"（diamond cut）是添加/替换/删除 facet 上的函数选择器的操作。一次 `diamondCut` 调用可包含多个 `FacetCut` 对象，每个 `FacetCut` 描述对一个 facet 的修改。

```mermaid
graph TD
    subgraph "钻石合约（Diamond）"
        MAP["mapping(bytes4 => FacetCut) selector 映射"]
    end

    subgraph "功能面（Facets）"
        F1["Facet A: ERC20 逻辑<br/>transfer / approve / balanceOf"]
        F2["Facet B: 治理逻辑<br/>propose / vote / execute"]
        F3["Facet C: 质押逻辑<br/>stake / unstake / claimRewards"]
        F4["Facet D: 升级管理<br/>diamondCut"]
    end

    MAP --> F1
    MAP --> F2
    MAP --> F3
    MAP --> F4

    style MAP fill:#8b5cf6,color:#fff
    style F1 fill:#3b82f6,color:#fff
    style F2 fill:#3b82f6,color:#fff
    style F3 fill:#3b82f6,color:#fff
    style F4 fill:#10b981,color:#000
```

### 3.3 Diamond Cut 的三种操作类型

```mermaid
flowchart TD
    START["diamondCut(FacetCut[] cuts)"] --> LOOP{"遍历每个 FacetCut"}

    LOOP -->|"action = Add"| ADD["添加新选择器"]
    ADD --> CHECK_ADD{"选择器已存在?"}
    CHECK_ADD -->|"是"| REVERT_ADD["❌ revert"]
    CHECK_ADD -->|"否"| REGISTER_ADD["✅ selector → facet 注册"]

    LOOP -->|"action = Replace"| REPLACE["替换已有选择器"]
    REPLACE --> CHECK_REPLACE{"选择器存在?"}
    CHECK_REPLACE -->|"否"| REVERT_REPLACE["❌ revert"]
    CHECK_REPLACE -->|"是"| UPDATE["✅ 更新 selector → 新 facet"]

    LOOP -->|"action = Remove"| REMOVE["删除选择器"]
    REMOVE --> CHECK_REMOVE{"选择器存在?"}
    CHECK_REMOVE -->|"否"| REVERT_REMOVE["❌ revert"]
    CHECK_REMOVE -->|"是"| DELETE["✅ 删除 selector 映射"]
    DELETE --> EMIT["emit DiamondCut"]

    REGISTER_ADD --> EMIT
    UPDATE --> EMIT
    EMIT --> NEXT{"还有更多 cut?"}
    NEXT -->|"是"| LOOP
    NEXT -->|"否"| DONE["✅ diamondCut 完成"]

    style START fill:#8b5cf6,color:#fff
    style DONE fill:#10b981,color:#000
    style REVERT_ADD fill:#ef4444,color:#fff
    style REVERT_REPLACE fill:#ef4444,color:#fff
    style REVERT_REMOVE fill:#ef4444,color:#fff
```

**三种操作的约束**：

| 操作 | 前置条件 | 效果 | 典型场景 |
|------|---------|------|---------|
| **Add** | 选择器不能已存在 | 新增函数选择器 → facet 映射 | 添加新功能模块 |
| **Replace** | 选择器必须已存在 | 更新选择器 → 新 facet 映射 | 升级某个功能面 |
| **Remove** | 选择器必须已存在 | 删除选择器映射 | 废弃旧功能，但**注意 storage 不能删除** |

### 3.4 Diamond Storage 模式

由于所有 facet 共享 storage 空间，不同 facet 的变量必须隔离。Diamond Storage 模式将每个 facet 的数据锚定到唯一槽位：

```solidity
// Facet A 的 storage
library LibA {
    bytes32 constant STORAGE_POSITION = keccak256("diamond.facet.a.storage");
    struct Storage { uint256 value; string name; }
    function get() internal pure returns (Storage storage s) {
        bytes32 pos = STORAGE_POSITION;
        assembly { s.slot := pos }
    }
}

// Facet B 的 storage（槽位完全不同，永无冲突）
library LibB {
    bytes32 constant STORAGE_POSITION = keccak256("diamond.facet.b.storage");
    struct Storage { mapping(address => uint) balances; }
    function get() internal pure returns (Storage storage s) {
        bytes32 pos = STORAGE_POSITION;
        assembly { s.slot := pos }
    }
}
```

---

## 四、提款模式（Pull over Push）

### 4.1 推送模式 vs 提款模式

```mermaid
flowchart LR
    subgraph PUSH["❌ 推送模式（Push）"]
        direction TB
        P1["合约主动向用户转账"]
        P2["遍历所有收款人"]
        P3["依次 transfer()"]
        P4["⚠️ 单点失败 = 全部阻塞"]

        P1 --> P2 --> P3 --> P4
    end

    subgraph PULL["✅ 提款模式（Pull）"]
        direction TB
        Q1["合约记账（pendingReturns）"]
        Q2["用户主动调用 claim()"]
        Q3["单笔转账"]
        Q4["✅ 隔离失败，互不影响"]

        Q1 --> Q2 --> Q3 --> Q4
    end

    style PUSH fill:#fca5a5,color:#000
    style PULL fill:#86efac,color:#000
```

### 4.2 详细对比

| 维度 | 推送模式（Push） | 提款模式（Pull） |
|------|-----------------|-----------------|
| **发起方** | 合约（主动转账） | 用户（主动提取） |
| **Gas 成本** | 由合约/最后一个用户承担 | 由提取者自行承担 |
| **失败影响** | 一个人失败 → 所有人收不到 | 单人失败不影响他人 |
| **安全风险** | 高（重入攻击面大，Gas 限制 DDOS） | 低（用户自己控制调用时机） |
| **用户体验** | 好（自动到账） | 差（需手动提取） |
| **典型场景** | 不推荐 | 拍卖退款、空投领取、质押奖励 |

### 4.3 安全分析：为什么推送模式危险？

**场景：拍卖退款**

```solidity
// ❌ 推送模式：灾难性
contract BadAuction {
    address[] public bidders;
    mapping(address => uint) public refunds;

    function refundAll() external {
        for (uint i = 0; i < bidders.length; i++) {
            address bidder = bidders[i];
            uint amount = refunds[bidder];
            if (amount > 0) {
                refunds[bidder] = 0;
                // ⚠️ 如果 bidder 是恶意合约，在 receive() 中 revert
                // 整笔交易失败，所有后续用户无法退款
                payable(bidder).transfer(amount);
            }
        }
    }
}
```

**攻击向量**：
1. 攻击者部署恶意合约，`receive()` 中 `revert()`
2. 攻击者参与拍卖并出价
3. `refundAll()` 被调用
4. 循环到攻击者时，`transfer()` 触发 `receive()` → revert
5. **整个 refundAll() 回滚，所有人无法退款**
6. 更恶劣：攻击者在 refundAll 之前用另一个 EOA 大量出价，然后在 refundAll 执行时用恶意合约阻塞——永久 DoS

```solidity
// ✅ 提款模式：安全
contract GoodAuction {
    mapping(address => uint256) public pendingReturns;

    function claimRefund() external {
        uint256 amount = pendingReturns[msg.sender];
        require(amount > 0, "No refund");
        pendingReturns[msg.sender] = 0;  // CEI: 先更新状态
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok, "Transfer failed");   // 仅影响该用户
    }
    // 即使攻击者的 claim 失败，不影响其他用户
}
```

---

## 五、检查-效果-交互（Checks-Effects-Interactions, CEI）

### 5.1 为什么顺序至关重要？

CEI 是防御**重入攻击**的最基础防线。它的核心原则是：**在与外部合约交互之前，先完成所有状态更新**。

```mermaid
flowchart TD
    subgraph BAD["❌ 错误顺序：交互在前"]
        B1["1. 检查余额<br/>require(balance >= amount)"] --> B2["2. 交互（转账）<br/>call{value: amount}"]
        B2 --> B3["3. 效果（扣减）<br/>balance -= amount"]
        B2 -.->|"⚠️ receive() 中重入 withdraw()"| B1
        B3_BUG["💥 余额未扣减，重入成功！"]
    end

    subgraph GOOD["✅ 正确顺序：CEI"]
        G1["1. Checks（检查）<br/>require(balance >= amount)"] --> G2["2. Effects（效果）<br/>balance -= amount"]
        G2 --> G3["3. Interactions（交互）<br/>call{value: amount}"]
        G3 -.->|"⚠️ receive() 中重入 withdraw()"| G1
        G4["🛡️ 余额已扣减，require 失败！"]
    end

    style BAD fill:#fca5a5,color:#000
    style GOOD fill:#86efac,color:#000
    style B3_BUG fill:#ef4444,color:#fff
    style G4 fill:#10b981,color:#fff
```

### 5.2 经典重入攻击示例

**攻击合约**：

```solidity
contract ReentrancyAttack {
    VulnerableVault public vault;

    constructor(VulnerableVault _vault) payable {
        vault = _vault;
    }

    // 发起攻击
    function attack() external {
        vault.deposit{value: 1 ether}();
        vault.withdraw(1 ether);
    }

    // ⚠️ 当 vault 向本合约转账时自动触发
    receive() external payable {
        if (address(vault).balance >= 1 ether) {
            vault.withdraw(1 ether);  // 重入！
        }
    }
}

// ❌ 有漏洞的 Vault（交互在效果之前）
contract VulnerableVault {
    mapping(address => uint) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw(uint amount) external {
        require(balances[msg.sender] >= amount, "Insufficient");  // Checks

        // ❌ Interactions 在 Effects 之前！
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok);

        // 永远执行不到这里（在第一次 call 时就被重入了）
        balances[msg.sender] -= amount;  // Effects — 太晚了！
    }
}
```

**攻击流程**：

```
1. 攻击者 deposit(1 ETH)     → balances[attacker] = 1 ETH
2. 攻击者 withdraw(1 ETH)
   ├─ require(1 <= 1)       → ✅ 通过
   ├─ call{1 ETH}            → 触发 attacker.receive()
   │   ├─ vault 余额: 1 ETH
   │   ├─ withdraw(1 ETH)    → 重入！
   │   │   ├─ require(1 <= 1) → ✅ 余额还没扣！
   │   │   ├─ call{1 ETH}    → 再次触发 receive()
   │   │   │   ├─ vault 余额: 0 ETH → 无法继续
   │   │   │   └─ 返回
   │   │   └─ balances -= 1  → balances[attacker] = 0 (第一次)
   │   └─ 返回
   └─ balances -= 1          → balances[attacker] = 0 (第二次，但已经是 0)

结果：攻击者存入 1 ETH，提出 2 ETH → 净赚 1 ETH
```

**修复后的安心代码**：

```solidity
contract SecureVault {
    mapping(address => uint256) public balances;

    function withdraw(uint256 amount) external {
        // 1. Checks
        require(balances[msg.sender] >= amount, "Insufficient");

        // 2. Effects — 先扣减！
        balances[msg.sender] -= amount;

        // 3. Interactions — 最后转账
        (bool ok, ) = msg.sender.call{value: amount}("");
        require(ok, "Transfer failed");
    }
    // 即使重入，balances 已经扣减，require 会失败
}
```

### 5.3 CEI 的补充防御

CEI 是基础，不是万能药。完整的重入防御体系：

| 防御手段 | 原理 | 优点 | 缺点 |
|---------|------|------|------|
| **CEI 模式** | 先更新状态再交互 | 零额外 Gas | 不能防跨函数重入 |
| **ReentrancyGuard** | `_status` 锁（0=未锁定, 1=锁定, 2=非重入） | 覆盖所有函数 | 每次调用 ~20,000 gas |
| **提款模式** | 不让合约主动转账 | 结构上杜绝重入面 | 用户体验下降 |
| **gas 限制** | `.transfer()` 仅 2300 gas | 简单 | 不可靠（EIP-1884 后 gas 成本可能变化） |

---

## 六、其他补充模式

### 6.1 紧急停止（Circuit Breaker / Pausable）

当发现漏洞或异常时，暂停合约关键功能：

```solidity
contract PausableToken is ERC20, Pausable {
    function transfer(address to, uint256 amount)
        public override whenNotPaused returns (bool)
    {
        return super.transfer(to, amount);
    }
}
```

**风险**：Pausable 引入了中心化风险——管理员可以随时冻结所有用户的资产。需要明确暂停条件和去中心化的触发机制。

### 6.2 承诺-揭示（Commit-Reveal）

防止链上信息被抢跑（front-running）：

```mermaid
sequenceDiagram
    participant A as Alice
    participant C as 合约
    participant B as Bob（MEV 搜索者）

    Note over A,B: Phase 1: Commit（提交阶段）
    A->>C: commit(keccak256(answer, salt))<br/>只有哈希，看不到答案
    B-->>C: Bob 无法从哈希推导答案
    Note over A,B: ... 等待 commit 阶段结束 ...

    Note over A,B: Phase 2: Reveal（揭示阶段）
    A->>C: reveal(answer, salt)<br/>合约验证 keccak256(answer, salt) == commitment
    C->>C: 验证通过，记录 answer
```

---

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

---

## 参考资料

- [OpenZeppelin Proxy Patterns](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies) — OpenZeppelin 代理升级模式完整文档
- [EIP-1967: Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967) — 代理合约存储槽位标准，防 storage 冲突
- [EIP-1822: UUPS (Universal Upgradeable Proxy Standard)](https://eips.ethereum.org/EIPS/eip-1822) — UUPS 可升级代理标准
- [EIP-2535: Diamond Standard](https://eips.ethereum.org/EIPS/eip-2535) — 多面代理（Diamond）标准，解决合约大小限制
- [EIP-1014: Skinny CREATE2](https://eips.ethereum.org/EIPS/eip-1014) — CREATE2 操作码规范，确定性部署地址
- [EIP-1167: Minimal Proxy Contract](https://eips.ethereum.org/EIPS/eip-1167) — 极简代理合约标准（克隆工厂）
- [Solidity Patterns (fravoll)](https://fravoll.github.io/solidity-patterns/) — Solidity 设计模式汇总（含 Access Restriction、Factory 等）
- [RareSkills Smart Contract Design Patterns](https://www.rareskills.io/post/solidity-design-patterns) — 常见智能合约设计模式的系统讲解
