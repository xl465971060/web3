# 合约升级机制深度详解：Transparent / UUPS / Beacon / CREATE2 / 多签时间锁

## 文章定位

本文是与 [合约设计模式](/02-smart-contracts/design-patterns) 配套的独立深度文章，专注于**合约可升级性**这一核心主题。如果你在阅读设计模式文章时对代理升级只是"知道个大概"，那么本文将带你深入 EVM 底层，逐一拆解每种升级机制的字节码级原理、完整部署流程、安全陷阱与工程实践。

> 🎯 **本文目标**：读完本文后，你应该能独立设计一个安全的可升级合约系统，并在面试中清晰解释任意两种代理模式在存储层、Gas 层和权限层的差异。

**前置阅读**：[Solidity 语言基础](/02-smart-contracts/solidity)（必须理解 `delegatecall`、storage slot 和 fallback 函数）

---

## 学习决策树：该选哪种升级方案？

在陷入技术细节之前，先用一个决策树帮你建立全局视野：

```mermaid
graph TD
    START["🤔 我的合约需要升级吗？"] --> Q1{"合约逻辑会变化吗？<br/>（bug 修复 / 新功能 / 参数调整）"}

    Q1 -->|"否"| IMMUTABLE["✅ 不可变合约<br/>（最优：无信任假设，Gas 最低）"]
    Q1 -->|"是"| Q2{"需要确定性部署地址吗？<br/>（L2 预部署 / 跨链同一地址 / Uniswap pair）"}

    IMMUTABLE --> NOTE1["💡 即使不可变，也建议<br/>预留紧急停止开关"]

    Q2 -->|"是"| CREATE2_PATH["🔧 CREATE2 确定性部署"]
    Q2 -->|"否"| Q3{"只有 1 个合约需要升级？<br/>还是一批同构合约？"}

    CREATE2_PATH --> Q3BIS["是否还需要代理升级？"]
    Q3BIS -->|"是"| Q3
    Q3BIS -->|"否"| CREATE2_ONLY["✅ CREATE2 工厂<br/>（配合 EIP-1167 克隆）"]

    Q3 -->|"单个合约"| Q4{"对 Gas 敏感吗？<br/>（高频调用的 DeFi 协议）"}
    Q3 -->|"一批同构合约"| BEACON["🔷 Beacon Proxy<br/>批量升级，统一管理"]

    Q4 -->|"是，每次调用都要省 Gas"| UUPS["⚡ UUPS Proxy<br/>Proxy 最小，无选择器判断"]
    Q4 -->|"不敏感，或兼容老代码"| TRANSPARENT["🪟 Transparent Proxy<br/>成熟稳定，社区使用最广"]

    BEACON --> Q5{"需要多签治理吗？"}
    UUPS --> Q5
    TRANSPARENT --> Q5
    CREATE2_ONLY --> Q5

    Q5 -->|"是"| MULTISIG["🔐 多签 + 时间锁<br/>Gnosis Safe + TimelockController"]
    Q5 -->|"否，单地址管理即可"| SINGLE["⚠️ 单 EOA 管理<br/>（仅测试网 / 早期阶段）"]

    MULTISIG --> FINAL["🎯 生产级可升级架构"]
    SINGLE --> FINAL

    style START fill:#10b981,color:#fff
    style IMMUTABLE fill:#6ee7b7,color:#000
    style CREATE2_ONLY fill:#93c5fd,color:#000
    style BEACON fill:#8b5cf6,color:#fff
    style UUPS fill:#f59e0b,color:#000
    style TRANSPARENT fill:#3b82f6,color:#fff
    style MULTISIG fill:#ef4444,color:#fff
    style SINGLE fill:#fca5a5,color:#000
    style FINAL fill:#10b981,color:#fff
    style NOTE1 fill:#e5e7eb,color:#374151
```

**决策树使用指南**：

| 场景 | 推荐方案 | 理由 |
|------|---------|------|
| 「我们是一个 DeFi 协议，有 1 个核心 Pool 合约，用户交互频繁」 | UUPS + 多签时间锁 | UUPS 每次调用省 Gas，多签防单点作恶 |
| 「我们是 NFT 项目，10000 个 token 各有独立合约」 | Beacon Proxy | 一次升级，所有 token 合约同步更新 |
| 「我们要跨 L1/L2 部署同一套合约，地址必须一致」 | CREATE2 + UUPS | CREATE2 保证地址一致，UUPS 保证可升级 |
| 「我们是早期项目，只想快速迭代」 | Transparent Proxy | 社区资料最多，出问题最容易找到答案 |
| 「合约逻辑极其简单，永不变化」 | 不可变合约（无代理） | 最大信任最小化，连升级权限都不需要信任 |

---

## 一、DELEGATECALL 深度原理

> 如果不理解 `DELEGATECALL` 在 EVM 层面到底做了什么，你就永远无法真正理解代理模式。这是所有升级机制的地基。

### 1.1 四种 EVM 调用操作码对比

EVM 定义了四种合约间调用方式，它们的区别在于**谁的状态被修改、谁的值被传递**：

| 操作码 | 十六进制 | 调用者看到的 `msg.sender` | `msg.value` 传递 | 修改谁的 storage？ | Gas 限制 | 典型用途 |
|--------|---------|--------------------------|-----------------|-------------------|---------|---------|
| **CALL** | `0xF1` | 调用合约地址 | ✅ 传递 | 被调用合约 | 可指定（默认全部） | 普通转账、合约交互 |
| **DELEGATECALL** | `0xF4` | 原始调用者（不变） | ❌ 不传递 | **调用合约本身** | 可指定（默认全部） | 代理模式、库合约 |
| **STATICCALL** | `0xFA` | 调用合约地址 | ❌ 不传递 | 不修改（只读） | 可指定（默认全部） | 只读查询（view 函数） |
| **CALLCODE** | `0xF2` | 调用合约地址 | ❌ 不传递 | **调用合约本身** | 可指定 | 已废弃（被 DELEGATECALL 替代） |

### 1.2 DELEGATECALL 的 EVM 执行上下文详解

当你执行 `DELEGATECALL` 时，EVM 做了以下三件"反直觉"的事：

```
┌─── 调用链上的真实情况 ─────────────────────────────────┐
│                                                         │
│  EOA (0xAlice)                                         │
│    │                                                    │
│    │ tx.origin = 0xAlice                               │
│    │ msg.sender = 0xAlice                              │
│    │ msg.value = 1 ETH                                 │
│    ▼                                                    │
│  Proxy (0xProxy)                                       │
│    │ 接收到 1 ETH                                       │
│    │ storage = Proxy 的 storage                         │
│    │                                                    │
│    │ DELEGATECALL ─────────────────────┐                │
│    │  msg.sender = 0xAlice (不变！)     │                │
│    │  msg.value = 1 ETH (不变！)        │                │
│    │                                   ▼                │
│    │         Implementation (0xImpl)                    │
│    │           • 代码执行环境在 0xImpl                   │
│    │           • 但读取/写入的是 Proxy 的 storage！       │
│    │           • msg.sender 仍然是 0xAlice              │
│    │           • address(this) = 0xProxy (不是 0xImpl！)│
│    │           • msg.value 仍然是 1 ETH                 │
│    │                                                    │
│    │ 返回结果 ◄────────────────────────                 │
│    ▼                                                    │
│  返回给 EOA                                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**关键记忆口诀**：
- **代码从 Impl 取，数据往 Proxy 写** — 这是 DELEGATECALL 的精髓
- `msg.sender` 和 `msg.value` **穿透** — 像一个透明管道
- `address(this)` = Proxy 地址 — Impl 里调用 `address(this).balance` 查的是 Proxy 的余额

### 1.3 DELEGATECALL 完整时序图

```mermaid
sequenceDiagram
    participant EOA as 👤 EOA (0xAlice)
    participant Proxy as 📦 Proxy Contract<br/>storage: [owner, impl, data...]
    participant Impl as 📜 Implementation V1<br/>code: [transfer, balanceOf...]
    participant EVM as ⛓️ EVM

    Note over EOA,EVM: 用户调用 Proxy 上的 transfer(0xBob, 100)

    EOA->>Proxy: transfer(0xBob, 100)<br/>msg.sender=0xAlice, msg.value=0

    Note over Proxy: fallback() 被触发<br/>（因为 transfer 不在 Proxy 自己的方法中）

    Proxy->>EVM: DELEGATECALL<br/>to=0xImpl<br/>gas=剩余全部<br/>calldata=transfer(0xBob,100)

    Note over EVM: ⚡ EVM 执行关键切换：
    EVM->>EVM: 1. 加载 Impl 的字节码到执行上下文
    EVM->>EVM: 2. 保持 msg.sender = 0xAlice（不变！）
    EVM->>EVM: 3. 保持 msg.value = 0（不变！）
    EVM->>EVM: 4. 设置 storage 指针 = Proxy 的 storage trie
    EVM->>EVM: 5. 设置 code 指针 = Impl 的 code

    EVM->>Impl: 在 Impl 的代码中执行 transfer(0xBob, 100)

    Note over Impl: Impl 内部逻辑：
    Impl->>Impl: require(balances[msg.sender] >= 100)
    Note over Impl: 读取 Proxy.storage[balances][0xAlice]

    Impl->>Impl: balances[0xAlice] -= 100
    Note over Impl: 写入 Proxy.storage[balances][0xAlice]

    Impl->>Impl: balances[0xBob] += 100
    Note over Impl: 写入 Proxy.storage[balances][0xBob]

    Impl->>Impl: emit Transfer(0xAlice, 0xBob, 100)
    Note over Impl: 事件从 Proxy 地址发出

    Impl-->>EVM: 返回执行结果（success + returndata）

    EVM-->>Proxy: 将 returndata 传回 Proxy

    Proxy-->>EOA: 返回结果给用户

    Note over EOA,EVM: ✅ 用户感知：调用了 Proxy，Proxy 执行了转账<br/>✅ 实际：Proxy 委托 Impl 的代码，修改 Proxy 的存储
```

### 1.4 Storage 布局契约：为什么 Proxy 和 Impl 的 Slot 顺序必须一致

这是代理模式最容易出 Bug 的地方。EVM 的 storage 是一个 key-value 数据库，Solidity 编译器**按变量声明顺序**将状态变量映射到连续的槽位（slot）。

```solidity
// 假设 Proxy 和 Impl 都从 slot 0 开始分配

// Proxy 合约
contract Proxy {
    address public owner;        // slot 0
    address public implementation; // slot 1
    uint256 public upgradeDelay;   // slot 2
}

// Implementation V1
contract TokenV1 {
    string public name;          // slot 0 ← 与 owner 冲突！
    string public symbol;        // slot 1 ← 与 implementation 冲突！
    uint8 public decimals;       // slot 2 ← 与 upgradeDelay 冲突！
    mapping(address => uint256) public balances; // slot 3
}
```

当 Proxy 通过 DELEGATECALL 执行 TokenV1 的代码时：

```mermaid
graph TD
    subgraph "Proxy Storage (真实数据位置)"
        P0["slot 0: owner = 0xAdmin"]
        P1["slot 1: implementation = 0xImplV1"]
        P2["slot 2: upgradeDelay = 7 days"]
        P3["slot 3: (unused)"]
    end

    subgraph "TokenV1 编译器视角 (假想数据位置)"
        I0["slot 0: name"]
        I1["slot 1: symbol"]
        I2["slot 2: decimals"]
        I3["slot 3: balances"]
    end

    P0 <-.->|"⚠️ 写入 name 会覆盖 owner"| I0
    P1 <-.->|"💥 写入 symbol 会覆盖 implementation<br/>→ 合约永久不可用！"| I1
    P2 <-.->|"⚠️ 写入 decimals 会覆盖 upgradeDelay"| I2

    style P1 fill:#ef4444,color:#fff
    style I1 fill:#ef4444,color:#fff
```

**这就是为什么代理合约不能像普通合约那样声明状态变量。** 解决方案有三个：

#### 方案 1：EIP-1967 Unstructured Storage（最常用）

将 Proxy 的关键变量存储到编译器永远分配不到的伪随机槽位：

```solidity
// EIP-1967: 用 keccak256 哈希值作为存储槽位
// 这些槽位与编译器分配的 slot 0, 1, 2... 碰撞概率 = 1/2^256 ≈ 0

// 实现地址存储槽位
bytes32 private constant _IMPLEMENTATION_SLOT =
    keccak256("eip1967.proxy.implementation") - 1;  // 减 1 仅为"心理安全感"

// Admin 地址存储槽位
bytes32 private constant _ADMIN_SLOT =
    keccak256("eip1967.proxy.admin") - 1;

// 写入实现地址（不会与任何编译器分配的 slot 冲突）
function _setImplementation(address newImpl) internal {
    assembly {
        sstore(_IMPLEMENTATION_SLOT, newImpl)
    }
}

// 读取实现地址
function _getImplementation() internal view returns (address impl) {
    assembly {
        impl := sload(_IMPLEMENTATION_SLOT)
    }
}
```

**为什么是 `keccak256("string") - 1`？**

```
slot 0          ← 编译器从这开始分配变量
slot 1
slot 2
...
slot N          ← 编译器最多分配几十到几百个 slot

                          ...巨大的空间...
                          
slot keccak256("eip1967.proxy.implementation") - 1  ≈ 2^256 - 1 附近
                                                      ↑ 和编译器分配的 slot 差了几个宇宙
```

减去 1 纯粹是审美选择——OpenZeppelin 团队想让槽位落在 `2^256 - 1` 附近而非正中间，没有安全上的区别。

#### 方案 2：继承存储合约（Inherited Storage）

让 Proxy **继承** Impl 的存储布局：

```solidity
// ❌ 不推荐但可行：代理继承存储合约
contract StorageLayout {
    uint256 public value;           // slot 0
    address public owner;           // slot 1
    mapping(address => uint) balances; // slot 2
}

contract ImplV1 is StorageLayout {
    function setValue(uint256 v) external { value = v; }
}

contract Proxy is StorageLayout {
    address public implementation;  // slot 3 — 在 StorageLayout 变量之后
    // ... delegatecall logic
}
```

**问题**：每次升级时，新 Impl 必须继承完全相同的 StorageLayout；如果顺序变了，数据就乱了。

#### 方案 3：Append-Only Storage（仅追加）

新版本 Impl 只能在旧版本变量**之后**添加新变量，永远不修改、删除、重排已有变量：

```solidity
contract TokenV1 {
    string public name;          // slot 0
    string public symbol;        // slot 1
    uint8 public decimals;       // slot 2
    mapping(address => uint256) public balances; // slot 3
}

contract TokenV2 {
    // ⚠️ 以下变量顺序、类型、位置必须完全不变
    string public name;          // slot 0 ← 与 V1 完全一致
    string public symbol;        // slot 1 ← 与 V1 完全一致
    uint8 public decimals;       // slot 2 ← 与 V1 完全一致
    mapping(address => uint256) public balances; // slot 3 ← 与 V1 完全一致

    // ✅ 仅在末尾追加新变量
    uint256 public maxSupply;    // slot 4 ← 新增
    bool public paused;          // slot 5 ← 新增
}
```

**陷阱**：如果 V2 在中间插入了变量，或者把 `decimals` 从 `uint8` 改成 `uint256`，存储布局就会破坏。使用 `@custom:storage-location` 注解或 `hardhat-storage-layout` 插件检查。

### 1.5 Storage 布局的 GAP 预留技术

OpenZeppelin 的合约使用了 `__gap` 数组来预留未来的存储空间：

```solidity
contract ERC20Upgradeable is Initializable {
    mapping(address => uint256) private _balances;    // slot 0
    mapping(address => mapping(address => uint256)) private _allowances; // slot 1
    uint256 private _totalSupply;                     // slot 2
    string private _name;                             // slot 3
    string private _symbol;                           // slot 4

    // 🛡️ 预留 50 个 slot 给未来版本使用
    uint256[50] private __gap;
    // V2 可以从中"扣除"变量：
    // uint256 private _newFeature;  // 占用 __gap 的第一个 slot
    // uint256[49] private __gap;    // 剩余 gap 缩小
}
```

---

## 二、Transparent Proxy（透明代理）详解

### 2.1 为什么叫"透明"代理？

"透明"的含义不是"你能看到它在做代理"，而是：**对 admin（管理员）来说，Proxy 是透明的一层薄纸——管理员看到的是 Proxy 自身的管理功能；对普通用户来说，代理的存在是透明的——用户感知不到代理的存在，就像在直接调用 Impl。**

Transparent Proxy 是 OpenZeppelin 最早推出的代理实现，目前社区使用最广泛。

### 2.2 完整架构图

```mermaid
graph TD
    subgraph "链上合约"
        PROXY["🪟 TransparentUpgradeableProxy<br/>═══════════════════════<br/>• storage: 所有业务数据<br/>• EIP-1967 slot: implementation<br/>• EIP-1967 slot: admin<br/>═══════════════════════<br/>fallback():"]
        IMPL_V1["📜 Implementation V1<br/>• transfer()<br/>• balanceOf()<br/>• upgradeTo() —— 不存在！<br/>  （升级逻辑在 ProxyAdmin）"]
        IMPL_V2["📜 Implementation V2<br/>• transfer()<br/>• balanceOf()<br/>• newFeature()"]
        PROXY_ADMIN["🔑 ProxyAdmin<br/>═══════════════════════<br/>• upgrade(proxy, newImpl)<br/>• changeProxyAdmin(proxy, newAdmin)<br/>• getProxyAdmin(proxy)<br/>• getProxyImplementation(proxy)"]
    end

    subgraph "角色"
        USER["👤 普通用户"]
        ADMIN["👑 Admin (多签/EOA)"]
    end

    USER -->|"transfer(to, amount)"| PROXY
    PROXY -.->|"msg.sender ≠ admin<br/>→ 无条件 DELEGATECALL"| IMPL_V1

    ADMIN -->|"upgrade(proxy, V2)"| PROXY_ADMIN
    PROXY_ADMIN -->|"调用 Proxy 的升级函数<br/>（只有 ProxyAdmin 能调）"| PROXY
    PROXY -->|"更新 EIP-1967 slot"| IMPL_V2

    PROXY -.->|"升级后"| IMPL_V2

    style PROXY fill:#3b82f6,color:#fff
    style IMPL_V1 fill:#60a5fa,color:#fff
    style IMPL_V2 fill:#10b981,color:#fff
    style PROXY_ADMIN fill:#f59e0b,color:#000
    style USER fill:#e5e7eb,color:#000
    style ADMIN fill:#ef4444,color:#fff
```

### 2.3 调用路由流程图：Admin 路径 vs User 路径

```mermaid
flowchart TD
    START["📨 收到调用"] --> FB["进入 fallback()"]

    FB --> CHECK{"msg.sender == admin?"}

    CHECK -->|"✅ 是 Admin"| ADMIN_PATH["🔑 Admin 调用路径"]
    CHECK -->|"❌ 不是 Admin"| USER_PATH["👤 用户调用路径"]

    subgraph ADMIN_PATH_DETAIL["Admin 路径详解"]
        A1["不执行 DELEGATECALL"] --> A2["检查选择器：是升级函数？"]
        A2 -->|"是（如 upgradeTo）"| A3["执行 Proxy 自身逻辑<br/>修改 EIP-1967 slot"]
        A2 -->|"否"| A4["revert: 透明代理管理员不能调用 Impl 函数"]
    end

    subgraph USER_PATH_DETAIL["用户路径详解"]
        U1["无条件 DELEGATECALL 到 Impl"] --> U2["Impl 代码在 Proxy 的 storage 上执行"]
        U2 --> U3["返回结果给用户"]
    end

    ADMIN_PATH --> ADMIN_PATH_DETAIL
    USER_PATH --> USER_PATH_DETAIL

    A3 --> DONE["✅ 升级完成"]
    U3 --> DONE2["✅ 调用完成"]

    style ADMIN_PATH fill:#f59e0b,color:#000
    style USER_PATH fill:#3b82f6,color:#fff
    style DONE fill:#10b981,color:#fff
    style DONE2 fill:#10b981,color:#fff
```

### 2.4 完整代码实现

#### ProxyAdmin 合约

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/proxy/transparent/TransparentUpgradeableProxy.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title ProxyAdmin
 * @dev 管理 TransparentUpgradeableProxy 的升级操作。
 *      将"管理权限"与"代理合约"分离，避免 admin 直接操作 Proxy。
 */
contract ProxyAdmin is Ownable {
    /// @notice 返回某个代理的当前实现地址
    function getProxyImplementation(
        TransparentUpgradeableProxy proxy
    ) public view returns (address) {
        // 通过 EIP-1967 标准槽位读取
        bytes32 slot = keccak256("eip1967.proxy.implementation") - 1;
        bytes32 impl;
        assembly {
            impl := sload(slot)
        }
        return address(uint160(uint256(impl)));
    }

    /// @notice 返回某个代理的 admin 地址
    function getProxyAdmin(
        TransparentUpgradeableProxy proxy
    ) public view returns (address) {
        bytes32 slot = keccak256("eip1967.proxy.admin") - 1;
        bytes32 admin;
        assembly {
            admin := sload(slot)
        }
        return address(uint160(uint256(admin)));
    }

    /// @notice 升级代理的实现合约
    function upgrade(
        TransparentUpgradeableProxy proxy,
        address newImplementation
    ) public onlyOwner {
        // 调用 proxy 的升级函数（proxy 验证 msg.sender 是否是 admin）
        proxy.upgradeTo(newImplementation);
    }

    /// @notice 升级代理的实现合约并附带调用数据（用于初始化新版本）
    function upgradeAndCall(
        TransparentUpgradeableProxy proxy,
        address newImplementation,
        bytes calldata data
    ) external payable onlyOwner {
        proxy.upgradeToAndCall{value: msg.value}(newImplementation, data);
    }

    /// @notice 转移代理的 admin 权限
    function changeProxyAdmin(
        TransparentUpgradeableProxy proxy,
        address newAdmin
    ) public onlyOwner {
        proxy.changeAdmin(newAdmin);
    }
}
```

#### TransparentUpgradeableProxy 合约（核心逻辑）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title TransparentUpgradeableProxy
 * @dev 透明代理的核心实现。
 *      • Admin 调用 → 执行 Proxy 自带的升级/管理逻辑
 *      • 非 Admin 调用 → 无条件 DELEGATECALL 到 Implementation
 */
contract TransparentUpgradeableProxy {
    // EIP-1967 标准存储槽位
    bytes32 private constant _IMPLEMENTATION_SLOT =
        keccak256("eip1967.proxy.implementation") - 1;
    bytes32 private constant _ADMIN_SLOT =
        keccak256("eip1967.proxy.admin") - 1;

    /// @notice 构造函数：设置 Implementation 和 Admin
    /// @param _logic 初始实现合约地址
    /// @param admin_ 管理员地址
    /// @param _data 初始化数据（用于调用 Impl 的 initializer）
    constructor(address _logic, address admin_, bytes memory _data) payable {
        // 将 admin 写入 EIP-1967 槽位
        assembly {
            sstore(_ADMIN_SLOT, admin_)
        }
        // 将 implementation 写入 EIP-1967 槽位
        assembly {
            sstore(_IMPLEMENTATION_SLOT, _logic)
        }
        // 如果提供了初始化数据，则 DELEGATECALL 到 Impl
        if (_data.length > 0) {
            (bool success, ) = _logic.delegatecall(_data);
            require(success, "TransparentUpgradeableProxy: init failed");
        }
    }

    /// @dev fallback: 所有未知调用都进入这里
    fallback() external payable {
        _fallback();
    }

    /// @dev 显式声明 receive 以接收 ETH
    receive() external payable {
        _fallback();
    }

    /// @dev 根据 msg.sender 判断走管理员路径还是用户路径
    function _fallback() internal {
        if (msg.sender == _admin()) {
            // 管理员 → 执行 Proxy 自身的升级/管理函数
            _fallbackForAdmin();
        } else {
            // 普通用户 → DELEGATECALL 到 Implementation
            _delegate(_implementation());
        }
    }

    /// @dev 管理员专用路径：解析 calldata 判断是否是管理函数
    function _fallbackForAdmin() internal {
        bytes4 selector = msg.sig;

        // 允许的管理函数选择器列表
        if (
            selector == this.upgradeTo.selector ||
            selector == this.upgradeToAndCall.selector ||
            selector == this.changeAdmin.selector
        ) {
            // 执行 Proxy 自身的函数
            _dispatchUpgradeCall(selector);
        } else {
            // 管理员不能调用 Impl 的函数！（透明性约束）
            revert("TransparentUpgradeableProxy: admin cannot call implementation");
        }
    }

    /// @dev 将 calldata 通过 DELEGATECALL 转发到 Implementation
    function _delegate(address implementation) internal {
        assembly {
            // 复制 calldata 到内存
            calldatacopy(0, 0, calldatasize())

            // 执行 DELEGATECALL
            let result := delegatecall(
                gas(),
                implementation,
                0,              // 输入数据在内存的偏移
                calldatasize(), // 输入数据大小
                0,              // 输出数据写入偏移
                0               // 输出数据大小（0 = 不限制）
            )

            // 复制返回数据到内存
            returndatacopy(0, 0, returndatasize())

            // 根据结果返回或 revert
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }

    /// @notice 升级到新的实现合约（仅 admin）
    function upgradeTo(address newImplementation) external {
        require(msg.sender == _admin(), "TransparentUpgradeableProxy: not admin");
        _setImplementation(newImplementation);
    }

    /// @notice 升级并调用新实现的函数（用于初始化）
    function upgradeToAndCall(
        address newImplementation,
        bytes calldata data
    ) external payable {
        require(msg.sender == _admin(), "TransparentUpgradeableProxy: not admin");
        _setImplementation(newImplementation);
        if (data.length > 0) {
            (bool success, ) = newImplementation.delegatecall(data);
            require(success, "TransparentUpgradeableProxy: call failed");
        }
    }

    /// @notice 更换 admin（只能由当前 admin 调用）
    function changeAdmin(address newAdmin) external {
        require(msg.sender == _admin(), "TransparentUpgradeableProxy: not admin");
        assembly {
            sstore(_ADMIN_SLOT, newAdmin)
        }
    }

    /// @dev 内部函数：更新 implementation 地址
    function _setImplementation(address newImplementation) internal {
        // 验证新地址是合约（不是 EOA）
        require(
            newImplementation.code.length > 0,
            "TransparentUpgradeableProxy: not a contract"
        );
        assembly {
            sstore(_IMPLEMENTATION_SLOT, newImplementation)
        }
    }

    /// @dev 内部函数：读取 admin 地址
    function _admin() internal view returns (address admin) {
        assembly {
            admin := sload(_ADMIN_SLOT)
        }
    }

    /// @dev 内部函数：读取 implementation 地址
    function _implementation() internal view returns (address impl) {
        assembly {
            impl := sload(_IMPLEMENTATION_SLOT)
        }
    }

    /// @dev 根据函数选择器分发管理调用
    function _dispatchUpgradeCall(bytes4 selector) internal {
        // 内联汇编手动解码 calldata 以避免代理模式下的函数选择器冲突
        if (selector == this.upgradeTo.selector) {
            address newImpl = abi.decode(msg.data[4:], (address));
            upgradeTo(newImpl);
        } else if (selector == this.upgradeToAndCall.selector) {
            (address newImpl, bytes memory data) = abi.decode(
                msg.data[4:],
                (address, bytes)
            );
            upgradeToAndCall(newImpl, data);
        } else if (selector == this.changeAdmin.selector) {
            address newAdmin = abi.decode(msg.data[4:], (address));
            changeAdmin(newAdmin);
        } else {
            revert("TransparentUpgradeableProxy: invalid selector");
        }
    }
}
```

### 2.5 Gas 开销分析

透明代理最大的缺陷是：**每次用户调用都要从 storage 读取 admin 地址**。

```solidity
// 每次 fallback() 都执行：
function _fallback() internal {
    if (msg.sender == _admin()) {   // ← SLOAD (~2100 gas)
        _fallbackForAdmin();
    } else {
        _delegate(_implementation());  // ← 又一次 SLOAD (~2100 gas)
    }
}
```

| 操作 | Gas 开销 | 说明 |
|------|---------|------|
| SLOAD `_admin()` | ~2100 gas | 每次调用必须读取（热存储槽位可降到 ~100 gas，但 admin 地址很少被访问） |
| SLOAD `_implementation()` | ~2100 gas（冷）/ ~100 gas（热） | 实现地址频繁访问，通常会变热 |
| DELEGATECALL 本身 | ~700 gas（基础） | 四种调用中最贵的一种 |
| **每笔调用额外开销** | **~2800-4900 gas** | 对比不可变合约多了这个固定开销 |

对于高频调用的 DeFi 协议（每天数十万笔交易），这笔开销累积很可观。这直接催生了 UUPS 的诞生。

### 2.6 优缺点总结

| 优点 | 缺点 |
|------|------|
| ✅ **选择器冲突自动规避**：Admin 调用特殊处理，不会与 Impl 函数冲突 | ❌ **Gas 高**：每次调用需 SLOAD admin 地址 |
| ✅ **成熟的社区生态**：OpenZeppelin 最早支持，文档和教程最多 | ❌ **Proxy 体积大**：包含完整的升级管理和路由逻辑 |
| ✅ **权限分离清晰**：ProxyAdmin 独立合约管理，可配置 Safe 多签 | ❌ **部署 Gas 高**：Proxy 合约比 UUPS 大约 30% |
| ✅ **升级函数永远可用**：升级逻辑在 Proxy 中，不受 Impl 影响 | ❌ **admin 无法调用 Impl 函数**：管理员实际上被"隔离"了 |
| ✅ **向后兼容好**：大部分老项目的首选 | ❌ **冗余的 ProxyAdmin**：多部署一个合约 |

---

## 三、UUPS Proxy（通用可升级代理标准，EIP-1822）详解

### 3.1 设计哲学：把升级逻辑移到 Impl 中

UUPS 的核心思想：**Proxy 只做一件事——无条件 DELEGATECALL。升级逻辑不是 Proxy 的责任，而是 Implementation 的责任。**

```
Transparent Proxy 的思路：                     UUPS Proxy 的思路：
                                                
  Proxy: "我先判断你是谁，再决定                  Proxy: "我什么都不判断，所有调用
          帮你转发还是自己处理"                    一律转发。升级？那也是 Impl 的事。"
         ┌──────────────────┐                           ┌──────────────┐
         │ Proxy             │                           │ Proxy         │
         │ • 判断 admin       │                           │ • 无判断       │
         │ • 升级逻辑         │                           │ • 纯转发       │
         │ • DELEGATECALL    │                           │ • DELEGATECALL│
         └──────────────────┘                           └──────┬───────┘
                                                               │
                                                    ┌──────────▼──────────┐
                                                    │ Implementation V1    │
                                                    │ • transfer()         │
                                                    │ • balanceOf()        │
                                                    │ • upgradeTo()  ← 在这│
                                                    └─────────────────────┘
```

### 3.2 完整架构图

```mermaid
graph TD
    subgraph "极简 Proxy"
        PROXY["⚡ UUPS Proxy (极简)<br/>═══════════════════════<br/>EIP-1967 slot: implementation<br/><br/>fallback():<br/>  无条件 DELEGATECALL<br/>  （零判断，零 SLOAD admin）"]
    end

    subgraph "Implementation V1"
        V1["📜 MyContract V1<br/> extends UUPSUpgradeable<br/>═══════════════════════<br/> • transfer()<br/> • balanceOf()<br/> • upgradeTo(newImpl) ← 继承自 UUPSUpgradeable<br/> • _authorizeUpgrade() ← 必须 override"]
    end

    subgraph "Implementation V2"
        V2["📜 MyContract V2<br/> extends UUPSUpgradeable<br/>═══════════════════════<br/> • transfer()<br/> • balanceOf()<br/> • newFeature()<br/> • upgradeTo(newImpl)<br/> • _authorizeUpgrade()"]

        V2_TRAP["💀 陷阱：如果 V2 忘了继承<br/>UUPSUpgradeable 或遗漏<br/>_authorizeUpgrade → 永久锁定！"]
    end

    USER["👤 用户 (0xAlice)"] -->|"transfer(to, amount)"| PROXY
    PROXY -->|"无条件 DELEGATECALL"| V1
    V1 -->|"在 Proxy storage 上执行 transfer"| RESULT["✅ 修改 Proxy storage"]

    OWNER["👑 Owner (多签)"] -->|"upgradeTo(V2)"| PROXY
    PROXY -->|"无条件 DELEGATECALL"| V1
    V1 -->|"_authorizeUpgrade 验证权限"| V1
    V1 -->|"sstore(IMPLEMENTATION_SLOT, V2)"| PROXY
    PROXY -->|"后续调用转发到 V2"| V2

    style PROXY fill:#f59e0b,color:#000
    style V1 fill:#3b82f6,color:#fff
    style V2 fill:#10b981,color:#fff
    style V2_TRAP fill:#ef4444,color:#fff
    style OWNER fill:#8b5cf6,color:#fff
```

### 3.3 升级流程时序图

```mermaid
sequenceDiagram
    participant Owner as 👑 Owner (Safe 多签)
    participant Proxy as ⚡ UUPS Proxy<br/>storage: [impl_slot=EIP-1967]
    participant ImplV1 as 📜 Impl V1 (UUPSUpgradeable)<br/>code: upgradeTo + 业务逻辑
    participant ImplV2 as 📜 Impl V2 (当前未激活)
    participant EVM as ⛓️ EVM

    Note over Owner,EVM: 🔄 升级流程：V1 → V2

    Owner->>Proxy: upgradeTo(0xImplV2)
    Note over Proxy: calldata = upgradeTo(address)

    Proxy->>ImplV1: DELEGATECALL<br/>（在 Proxy storage 上执行 upgradeTo）

    Note over ImplV1: UUPSUpgradeable.upgradeTo(newImpl):

    ImplV1->>ImplV1: _authorizeUpgrade(0xImplV2)
    Note over ImplV1: ownerOnly / 多签检查<br/>通过 → 继续；失败 → revert

    ImplV1->>ImplV1: require(0xImplV2.code.length > 0)
    Note over ImplV1: 验证新地址是合约

    ImplV1->>ImplV1: emit Upgraded(0xImplV2)

    ImplV1->>EVM: SSTORE(IMPLEMENTATION_SLOT, 0xImplV2)
    Note over EVM: 写入 Proxy 的 EIP-1967 槽位<br/>Proxy.storage[keccak256("eip1967...")]=0xImplV2

    EVM-->>ImplV1: 写入完成

    ImplV1-->>Proxy: 返回成功
    Proxy-->>Owner: ✅ upgradeTo 完成

    Note over Owner,EVM: 🔄 升级后，下一次用户调用：

    Owner->>Proxy: transfer(0xBob, 100)
    Proxy->>Proxy: SLOAD(IMPLEMENTATION_SLOT) = 0xImplV2
    Proxy->>ImplV2: DELEGATECALL transfer(0xBob, 100)
    ImplV2->>ImplV2: 执行 V2 的 transfer 逻辑
    ImplV2-->>Proxy: 返回成功
    Proxy-->>Owner: ✅ transfer 完成
```

### 3.4 完整代码实现

#### UUPS Proxy（极简版）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title UUPSProxy
 * @dev EIP-1822 通用可升级代理。
 *      极致精简：只存储实现地址，所有调用无条件转发。
 *      升级通过 Implementation 内的 upgradeTo 完成。
 */
contract UUPSProxy {
    // EIP-1967 标准存储槽位
    bytes32 private constant _IMPLEMENTATION_SLOT =
        keccak256("eip1967.proxy.implementation") - 1;

    /// @notice 构造函数：设置初始实现地址
    /// @param _implementation 初始实现合约地址
    constructor(address _implementation) {
        // 验证是合约地址
        require(
            _implementation.code.length > 0,
            "UUPSProxy: implementation is not a contract"
        );

        // 将实现地址写入 EIP-1967 槽位
        assembly {
            sstore(_IMPLEMENTATION_SLOT, _implementation)
        }
    }

    /// @dev fallback: 所有调用无条件转发到 Implementation
    ///      没有选择器判断！没有 admin 检查！
    ///      这是 UUPS 比 Transparent Proxy 更省 Gas 的根本原因
    fallback() external payable {
        _delegate(_implementation());
    }

    receive() external payable {
        _delegate(_implementation());
    }

    /// @dev DELEGATECALL 底层实现
    function _delegate(address implementation) internal {
        assembly {
            // 复制 calldata 到内存位置 0
            calldatacopy(0, 0, calldatasize())

            // 执行 DELEGATECALL
            let result := delegatecall(
                gas(),
                implementation,
                0,
                calldatasize(),
                0,
                0
            )

            // 复制返回数据
            returndatacopy(0, 0, returndatasize())

            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }

    /// @dev 从 EIP-1967 槽位读取实现地址
    function _implementation() internal view returns (address impl) {
        assembly {
            impl := sload(_IMPLEMENTATION_SLOT)
        }
    }
}
```

#### 业务合约（继承 UUPSUpgradeable）

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";

/**
 * @title MyUpgradeableToken
 * @dev 一个完整的 UUPS 可升级代币合约示例
 */
contract MyUpgradeableToken is
    Initializable,
    OwnableUpgradeable,
    UUPSUpgradeable
{
    string public name;
    string public symbol;
    uint8 public decimals;
    uint256 public totalSupply;
    mapping(address => uint256) public balanceOf;

    // 🛡️ OpenZeppelin v5: 构造函数中禁用实现合约的初始化
    /// @custom:oz-upgrades-unsafe-allow constructor
    constructor() {
        _disableInitializers();
    }

    /// @notice 初始化器（替代构造函数，因为代理模式下 constructor 不执行）
    function initialize(
        string memory _name,
        string memory _symbol,
        uint8 _decimals
    ) public initializer {
        __Ownable_init();
        __UUPSUpgradeable_init();

        name = _name;
        symbol = _symbol;
        decimals = _decimals;
    }

    /// @notice 铸造代币
    function mint(address to, uint256 amount) external onlyOwner {
        totalSupply += amount;
        balanceOf[to] += amount;
    }

    /// @notice 转账
    function transfer(address to, uint256 amount) external {
        require(balanceOf[msg.sender] >= amount, "insufficient balance");
        balanceOf[msg.sender] -= amount;
        balanceOf[to] += amount;
    }

    /// @dev ⚠️ 关键函数：授权升级操作
    ///      UUPSUpgradeable 要求子合约实现此函数
    ///      如果 V2 忘记实现 → 永久无法升级！
    function _authorizeUpgrade(
        address newImplementation
    ) internal override onlyOwner {
        // 可以在此添加额外检查，如：
        // - 多签验证
        // - 时间锁检查
        // - 新实现地址白名单
        // 但函数体不能为空，否则 upgradeTo 会也 revert
    }
}
```

### 3.5 ⚠️ 关键陷阱：V2 遗漏 _authorizeUpgrade 导致永久锁定

这是 UUPS 最臭名昭著的陷阱——**它不是理论上的，真实项目中发生过**。

#### 攻击场景（或事故场景）

```mermaid
flowchart TD
    V1["✅ V1 正常工作<br/>MyToken V1 extends UUPSUpgradeable<br/>✅ _authorizeUpgrade 已实现"]

    DEPLOY["🔧 开发者部署 V2"]
    MISTAKE["❌ 开发者在 V2 中忘记继承<br/>UUPSUpgradeable<br/>或忘记实现 _authorizeUpgrade"]

    UPGRADE["👑 管理员执行 upgradeTo(V2)"]
    SUCCESS["表面上：升级成功<br/>V2 被写入 EIP-1967 槽位"]

    PROBLEM["💀 问题：V2 中没有 upgradeTo 函数<br/>或 _authorizeUpgrade 为纯虚函数"]

    TRY_UPGRADE["管理员尝试 upgradeTo(V3)"]
    REVERT_PATH1["路径 1：V2 没有 upgradeTo<br/>→ 调用 fallback() → delegatecall<br/>到 V2 → 函数不存在 → revert"]
    REVERT_PATH2["路径 2：V2 有 upgradeTo 但<br/>_authorizeUpgrade 是空的<br/>→ 谁调用都 revert"]

    LOCKED["🔒 合约永久锁定！<br/>无法再升级<br/>无法修复 Bug<br/>无法添加功能<br/>= 不可变合约 + 代理的 Gas 开销"]

    V1 --> DEPLOY
    DEPLOY --> MISTAKE
    MISTAKE --> UPGRADE
    UPGRADE --> SUCCESS
    SUCCESS --> PROBLEM
    PROBLEM --> TRY_UPGRADE
    TRY_UPGRADE --> REVERT_PATH1
    TRY_UPGRADE --> REVERT_PATH2
    REVERT_PATH1 --> LOCKED
    REVERT_PATH2 --> LOCKED

    style V1 fill:#10b981,color:#fff
    style SUCCESS fill:#f59e0b,color:#000
    style PROBLEM fill:#ef4444,color:#fff
    style LOCKED fill:#dc2626,color:#fff
    style MISTAKE fill:#fca5a5,color:#000
```

#### 防御措施

```solidity
// ✅ 防御 1: 在 V2 编译时检查（Foundry 测试）
contract UUPSUpgradeSafetyTest is Test {
    function test_V2_has_upgradeTo() public {
        MyTokenV2 v2 = new MyTokenV2();
        // 检查 V2 是否有 upgradeTo 函数
        bytes4 selector = bytes4(keccak256("upgradeTo(address)"));
        // 如果函数不存在，这一行会在编译时无法通过，但运行时也可能检测
        // 更好的方式：直接调用并验证不 revert
    }

    function test_V2_authorizeUpgrade_works() public {
        MyTokenV2 v2 = new MyTokenV2();
        // 验证 _authorizeUpgrade 对于 owner 不 revert
        vm.prank(owner);
        v2.upgradeTo(address(new MyTokenV3()));
    }
}

// ✅ 防御 2: 使用 OpenZeppelin Upgrades Plugin 的验证
// npx hardhat run scripts/upgrade.ts
// @openzeppelin/hardhat-upgrades 会验证 V2 是否兼容 UUPS

// ✅ 防御 3: 在 V1 的 _authorizeUpgrade 中加入白名单检查
function _authorizeUpgrade(address newImpl) internal override onlyOwner {
    // 额外安全检查：验证新实现宣告了 UUPSUpgradeable 接口
    require(
        IERC1822Proxiable(newImpl).proxiableUUID() == _IMPLEMENTATION_SLOT,
        "New implementation must be UUPS compliant"
    );
}
```

### 3.6 Transparent Proxy vs UUPS Proxy 完整对比

| 维度 | Transparent Proxy | UUPS Proxy |
|------|-------------------|------------|
| **升级逻辑位置** | Proxy 合约自身 + ProxyAdmin | Implementation 合约内（`UUPSUpgradeable`） |
| **Proxy 合约大小** | ~1500 字节（含路由 + 升级管理） | ~200 字节（纯转发） |
| **部署 Gas（Proxy）** | ~350,000 | ~50,000（节省约 85%） |
| **每次调用额外 Gas** | ~2800-4900（需 SLOAD admin + 判断） | ~2200（仅需 SLOAD impl） |
| **选择器冲突风险** | 存在（Proxy 和 Impl 函数选择器可能相同），由 admin 路径隔离 | **不存在**（所有调用包括 upgradeTo 都走 DELEGATECALL） |
| **升级固化风险** | ✅ 极低（升级逻辑在 Proxy 中，不受 Impl 版本影响） | ❌ **高**：V2 忘了 upgradeTo = 永久锁定 |
| **升级 Gas** | ~35,000（修改 ProxyAdmin + Proxy storage） | ~30,000（直接通过 Impl 修改 Proxy storage） |
| **部署复杂度** | 中（需部署 Proxy + ProxyAdmin + Impl） | 低（只需 Proxy + Impl） |
| **OpenZeppelin 推荐** | 旧标准（仍支持） | **新项目推荐** |
| **适合场景** | 老项目、兼容性要求高的场景 | 新项目、Gas 敏感型 DeFi 协议 |

**选型建议**：
- 如果是 2024+ 年的新项目，默认选 **UUPS**
- 如果合约对 Gas 不敏感（如治理合约），可选 Transparent（更保守）
- 如果团队对 UUPS 的陷阱没有充分理解，先选 Transparent 再迁移

---

## 四、Beacon Proxy（信标代理）详解

### 4.1 适用场景：同构合约的王国

Beacon Proxy 解决的是一个特定场景：**你需要部署大量功能完全相同、只是实例不同的合约，且这些合约需要同步升级。**

典型例子：
- 一个 NFT 市场，每创建一个藏品系列就部署一个独立合约，所有系列共享相同的铸造/交易逻辑
- 一个 DAO 工厂，每个 DAO 有独立金库合约，但所有金库的操作逻辑完全一致
- 一个借贷协议，每个资产池有独立合约，但利率计算逻辑需要统一升级

### 4.2 完整架构图

```mermaid
graph TD
    subgraph "升级管理层"
        BEACON["🔷 UpgradeableBeacon<br/>═══════════════════════<br/>EIP-1967 slot: implementation<br/><br/>owner → 可升级 Beacon"]
        BEACON_OWNER["👑 Beacon Owner<br/>（多签 / EOA）"]
    end

    subgraph "代理层（多个同构实例）"
        PROXY_A["📦 BeaconProxy A<br/>（Collection A）<br/>storage: [name, tokens...]"]
        PROXY_B["📦 BeaconProxy B<br/>（Collection B）<br/>storage: [name, tokens...]"]
        PROXY_C["📦 BeaconProxy C<br/>（Collection C）<br/>storage: [name, tokens...]"]
        PROXY_N["📦 BeaconProxy N<br/>..."]
    end

    subgraph "实现层"
        IMPL_V1["📜 Impl V1<br/>mint / transfer / setURI"]
        IMPL_V2["📜 Impl V2<br/>mint / transfer / setURI<br/>+ batchMint / royalty"]
    end

    BEACON_OWNER -->|"upgradeTo(V2)"| BEACON
    BEACON -->|"指向"| IMPL_V1
    BEACON -.->|"升级后指向"| IMPL_V2

    PROXY_A -->|"读取 beacon"| BEACON
    PROXY_B -->|"读取 beacon"| BEACON
    PROXY_C -->|"读取 beacon"| BEACON
    PROXY_N -->|"读取 beacon"| BEACON

    PROXY_A -.->|"DELEGATECALL"| IMPL_V1
    PROXY_B -.->|"DELEGATECALL"| IMPL_V1
    PROXY_C -.->|"DELEGATECALL"| IMPL_V1
    PROXY_N -.->|"DELEGATECALL"| IMPL_V1

    BEACON -.->|"升级后"| IMPL_V2
    PROXY_A -.->|"DELEGATECALL"| IMPL_V2

    style BEACON fill:#8b5cf6,color:#fff
    style PROXY_A fill:#3b82f6,color:#fff
    style PROXY_B fill:#3b82f6,color:#fff
    style PROXY_C fill:#3b82f6,color:#fff
    style PROXY_N fill:#3b82f6,color:#fff
    style IMPL_V1 fill:#60a5fa,color:#fff
    style IMPL_V2 fill:#10b981,color:#fff
    style BEACON_OWNER fill:#ef4444,color:#fff
```

### 4.3 批量升级流程

```mermaid
sequenceDiagram
    participant Owner as 👑 Beacon Owner (多签)
    participant Beacon as 🔷 UpgradeableBeacon
    participant ProxyA as 📦 BeaconProxy A
    participant ProxyB as 📦 BeaconProxy B
    participant ImplV1 as 📜 Impl V1 (当前)
    participant ImplV2 as 📜 Impl V2 (新版本)

    Note over Owner,ImplV2: 初始状态：Beacon → Impl V1，所有 Proxy → Beacon

    rect rgb(240, 249, 255)
        Note over Owner,ImplV2: 📌 阶段 1：部署新实现合约
        Owner->>ImplV2: 部署 V2 合约
        Note over ImplV2: V2 地址：0xV2
    end

    rect rgb(255, 247, 237)
        Note over Owner,ImplV2: 📌 阶段 2：升级 Beacon（关键步骤）
        Owner->>Beacon: upgradeTo(0xV2)
        Beacon->>Beacon: SSTORE(IMPLEMENTATION_SLOT, 0xV2)
        Beacon->>Beacon: emit Upgraded(0xV2)
        Note over Beacon: ⚡ 仅此一步！所有 Proxy 自动切换
    end

    rect rgb(240, 253, 244)
        Note over Owner,ImplV2: 📌 阶段 3：验证（Proxy A 测试）
        User->>ProxyA: mint(tokenId)
        ProxyA->>Beacon: SLOAD → implementation = 0xV2
        Note over ProxyA: 已经自动指向 V2 了！
        ProxyA->>ImplV2: DELEGATECALL mint(tokenId)
        ImplV2-->>ProxyA: ✅ V2 的 mint 完成
        ProxyA-->>User: ✅ 成功
    end

    Note over Owner,ImplV2: 🎉 所有 N 个 Proxy 一次性升级完成！
```

### 4.4 核心代码实现

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/**
 * @title UpgradeableBeacon
 * @dev 存储当前 implementation 地址的信标合约。
 *      所有 BeaconProxy 都从此合约读取"该用哪个实现"。
 */
contract UpgradeableBeacon {
    bytes32 private constant _IMPLEMENTATION_SLOT =
        keccak256("eip1967.proxy.implementation") - 1;

    address private _owner;

    event Upgraded(address indexed implementation);
    event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

    modifier onlyOwner() {
        require(msg.sender == _owner, "Ownable: caller is not the owner");
        _;
    }

    constructor(address implementation_) {
        _owner = msg.sender;
        require(implementation_.code.length > 0, "Beacon: not a contract");
        assembly {
            sstore(_IMPLEMENTATION_SLOT, implementation_)
        }
        emit Upgraded(implementation_);
    }

    /// @notice 读取当前实现地址
    function implementation() public view returns (address impl) {
        assembly {
            impl := sload(_IMPLEMENTATION_SLOT)
        }
    }

    /// @notice 升级到新实现（仅 owner）
    function upgradeTo(address newImplementation) external onlyOwner {
        require(newImplementation.code.length > 0, "Beacon: not a contract");
        assembly {
            sstore(_IMPLEMENTATION_SLOT, newImplementation)
        }
        emit Upgraded(newImplementation);
    }

    function owner() public view returns (address) { return _owner; }

    function transferOwnership(address newOwner) external onlyOwner {
        require(newOwner != address(0), "Ownable: zero address");
        emit OwnershipTransferred(_owner, newOwner);
        _owner = newOwner;
    }
}

/**
 * @title BeaconProxy
 * @dev 读取 Beacon 获取实现地址，然后 DELEGATECALL。
 */
contract BeaconProxy {
    address private immutable _beacon;

    constructor(address beacon, bytes memory _data) {
        require(beacon.code.length > 0, "BeaconProxy: beacon is not a contract");
        _beacon = beacon;

        // 初始化调用
        address impl = UpgradeableBeacon(beacon).implementation();
        if (_data.length > 0) {
            (bool success, ) = impl.delegatecall(_data);
            require(success, "BeaconProxy: init failed");
        }
    }

    /// @dev 所有调用转发到 Beacon 指向的 implementation
    fallback() external payable {
        _delegate(_implementation());
    }

    receive() external payable {
        _delegate(_implementation());
    }

    function _implementation() internal view returns (address) {
        return UpgradeableBeacon(_beacon).implementation();
    }

    function _delegate(address implementation) internal {
        assembly {
            calldatacopy(0, 0, calldatasize())
            let result := delegatecall(gas(), implementation, 0, calldatasize(), 0, 0)
            returndatacopy(0, 0, returndatasize())
            switch result
            case 0 { revert(0, returndatasize()) }
            default { return(0, returndatasize()) }
        }
    }
}
```

### 4.5 Beacon 工厂：一键创建同构合约

```solidity
/**
 * @title CollectionFactory
 * @dev 使用 Beacon Proxy 批量创建 NFT 系列合约
 */
contract CollectionFactory {
    UpgradeableBeacon public beacon;

    event CollectionCreated(address indexed proxy, string name);

    constructor(UpgradeableBeacon _beacon) {
        beacon = _beacon;
    }

    function createCollection(
        string memory name,
        string memory symbol
    ) external returns (address) {
        // 准备初始化数据
        bytes memory initData = abi.encodeWithSignature(
            "initialize(string,string)",
            name,
            symbol
        );

        // 部署 BeaconProxy
        BeaconProxy proxy = new BeaconProxy(address(beacon), initData);

        emit CollectionCreated(address(proxy), name);
        return address(proxy);
    }

    // 一次升级，所有 series 合约同步更新
    function upgradeAllCollections(address newImpl) external {
        // 仅需要升级 Beacon → 所有已部署的 Proxy 自动指向新实现
        beacon.upgradeTo(newImpl);
    }
}
```

### 4.6 优缺点与风险

| 优点 | 缺点 & 风险 |
|------|------------|
| ✅ **批量升级效率极高**：O(1) 复杂度，一次升级 Beacon，N 个 Proxy 全更新 | ❌ **Beacon 单点故障**：Beacon 被攻击 = 所有 Proxy 沦陷 |
| ✅ **单个 Proxy 极简**：部署 Gas 低，维护成本低 | ❌ **无法独立升级**：任何一个 Proxy 都不能单独升级到不同实现 |
| ✅ **统一管理**：所有同构合约共享同一个信任锚点 | ❌ **升级可能破坏个别 Proxy**：如果某些 Proxy 在 V1 下有特殊状态，V2 可能不兼容 |
| ✅ **Gas 优化**：Beacon 地址用 immutable 存储，读取几乎零成本 | ❌ **多一层跳转**：Proxy → Beacon → Impl（比 UUPS 多一次读取） |

---

## 五、CREATE2 深度详解

### 5.1 为什么需要 CREATE2？

在 CREATE2 出现之前（EIP-1014，Constantinople 升级，2019 年 2 月），合约地址由创建者地址 + nonce 决定：

```
CREATE 地址 = keccak256(rlp([sender, nonce]))[12:]

问题：
1. nonce 不可控 — 受其他交易影响（在你之前有一笔交易 → nonce + 1 → 地址变了）
2. 无法预计算 — 部署前不能确定最终地址
3. 跨链地址不同 — L1 和 L2 上同一个工厂的 nonce 不同 → 地址不同
```

CREATE2 解决了这些问题：

```
CREATE2 地址 = keccak256(0xFF ‖ sender ‖ salt ‖ keccak256(init_code))[12:]

优势：
1. salt 完全可控 — 开发者选定
2. 地址完全可预测 — 部署前即可计算
3. 跨链同地址 — 只要 sender + salt + init_code 相同，地址就相同
```

### 5.2 EVM Opcode 级别对比

```mermaid
graph LR
    subgraph "CREATE (0xF0)"
        C1["📥 Input Stack:<br/>value, offset, size"]
        C2["⚙️ 计算地址:<br/>keccak256(rlp(sender, nonce))"]
        C3["📤 Output Stack:<br/>new_address"]
        C4["🔢 nonce 自动递增"]

        C1 --> C2 --> C3
        C2 -.-> C4
    end

    subgraph "CREATE2 (0xF5)"
        D1["📥 Input Stack:<br/>value, offset, size, salt"]
        D2["⚙️ 计算地址:<br/>keccak256(0xFF ‖ sender ‖ salt ‖ init_code_hash)"]
        D3["📤 Output Stack:<br/>new_address"]
        D4["🔢 salt 由调用者指定<br/>（任意 32 字节值）"]

        D1 --> D2 --> D3
        D2 -.-> D4
    end

    style C1 fill:#93c5fd,color:#000
    style C2 fill:#60a5fa,color:#fff
    style C3 fill:#3b82f6,color:#fff
    style D1 fill:#fde68a,color:#000
    style D2 fill:#fbbf24,color:#000
    style D3 fill:#f59e0b,color:#000
```

**操作码执行步骤：**

```
CREATE (0xF0):
  GAS: G_create (32000) + G_sha3word × (init_code_size / 32)
  栈输入: [value, offset, size]  ← 3 个参数
  行为: 用 sender.nonce 计算地址，递增 sender.nonce，执行 init_code

CREATE2 (0xF5):
  GAS: G_create (32000) + G_sha3word × (init_code_size / 32) + G_sha3 (30 + 6/word)
  栈输入: [value, offset, size, salt]  ← 4 个参数（多一个 salt）
  行为: 用 sender + salt + init_code_hash 计算地址，不修改 sender.nonce
        ⚠️ 如果地址上有代码或 nonce > 0 → 静默失败，返回 address(0)
```

### 5.3 地址公式逐字节解析

```
┌──────────────────────────────────────────────────────────────────────┐
│            CREATE2 地址 = keccak256(...)[12:]  (取后 20 字节)          │
├──────┬─────────────┬──────────────────┬──────────────────────────────┤
│ 0xFF │   sender    │      salt        │  keccak256(init_code)        │
│ 1 字节│   20 字节    │    32 字节       │        32 字节                │
├──────┼─────────────┼──────────────────┼──────────────────────────────┤
│ 魔数  │  部署者地址   │  盐值（任意 32B）  │  初始化代码哈希                │
└──────┴─────────────┴──────────────────┴──────────────────────────────┘

总计: 1 + 20 + 32 + 32 = 85 字节 → keccak256 → 32 字节 → 取后 20 字节 = 地址
```

**每个参数的深层安全含义：**

#### ① `0xFF` — 防 CREATE 碰撞的魔数
```
如果 EVM 不区分 CREATE 和 CREATE2 的地址计算哈希输入：
  CREATE:   keccak256(sender || nonce)
  CREATE2:  keccak256(sender || salt || keccak256(init_code))
  
有可能存在 (nonce) == (salt || keccak256(init_code)) 的碰撞。
加上 0xFF 前缀后，CREATE 和 CREATE2 的哈希输入永远不同：
  CREATE:   keccak256(sender || nonce)
  CREATE2:  keccak256(0xFF || sender || ...)
→ 即使 nonce 恰好等于 salt || keccak256(init_code) 的某部分，也不碰撞
```

#### ② `sender` — 防跨工厂伪造
```
不同工厂用同样的 (salt, init_code) 部署 → 地址不同（因为 sender 不同）
→ 一个工厂无法伪造另一个工厂的合约地址
```

#### ③ `salt` — 确定性锚点
```
Uniswap V2 的用法:  salt = keccak256(abi.encodePacked(token0, token1))
→ 相同的 token pair 永远部署到同一个地址
→ 前端在合约部署前就能知道 pair 地址

L2 预部署的用法:    salt = L1 合约地址的低 32 字节（或其他确定性映射）
→ L1 和 L2 上的合约地址一一对应
```

#### ④ `keccak256(init_code)` — 防代码篡改
```
init_code = 构造函数字节码 + 构造参数

如果攻击者修改了构造参数（比如把 admin 改成自己的地址）：
→ keccak256(init_code) 不同
→ 地址不同
→ 无法替换已有合约

⚠️ 安全含义：验证地址时，必须同时验证 init_code！
```

### 5.4 完整部署流程图

```mermaid
sequenceDiagram
    participant Dev as 👤 开发者
    participant Factory as 🏭 Factory 合约
    participant Chain as ⛓️ 区块链
    participant User as 👤 前端用户

    Note over Dev,User: 🔮 阶段 0：预计算地址（链下）

    Dev->>Dev: 1. 准备 init_code = creationCode + constructorArgs
    Dev->>Dev: 2. 计算 initCodeHash = keccak256(init_code)
    Dev->>Dev: 3. 选定 salt（如 keccak256("myPair")）
    Dev->>Dev: 4. 计算地址 = keccak256(0xFF, factory, salt, initCodeHash)[12:]
    Dev->>Dev: 5. 将预计算地址告诉前端

    Note over Dev,User: 📌 阶段 1：预存资金到预计算地址

    User->>Chain: send ETH to 预计算地址
    Note over Chain: 地址还不存在，但 EVM 接受转账<br/>（地址上有 ETH 但没有代码）

    Note over Dev,User: 🚀 阶段 2：部署合约

    Dev->>Factory: deploy(salt, init_code)
    Factory->>Factory: 计算实际地址
    Factory->>Factory: 检查地址上是否已有代码？

    alt 地址无代码（预期情况）
        Factory->>Chain: CREATE2(salt, init_code)
        Chain->>Chain: 执行 init_code（构造函数）
        Chain->>Chain: 将 runtime code 存入该地址
        Chain-->>Factory: ✅ 返回预计算地址
    else 地址已有代码
        Factory-->>Dev: ⚠️ 静默失败，返回 address(0)<br/>（EIP-1014 安全设计：不覆盖）
    end

    Note over Dev,User: ✅ 验证：预计算地址 == 实际部署地址

    Factory->>Factory: assert(预计算地址 == 实际地址)
    Factory-->>Dev: emit Deployed(salt, 实际地址)

    Note over Dev,User: 🎉 用户之前转入的 ETH 现在在合约中<br/>合约可以正常使用！
```

### 5.5 反事实地址（Counterfactual Address）的四类代表性应用

#### 应用 1：Uniswap V2 Pair 地址预测

```solidity
// UniswapV2Library.sol — 前端在 pair 部署前就能算出地址
library UniswapV2Library {
    function pairFor(
        address factory,
        address tokenA,
        address tokenB
    ) internal pure returns (address pair) {
        (address token0, address token1) = sortTokens(tokenA, tokenB);

        pair = address(uint160(uint256(keccak256(abi.encodePacked(
            hex"ff",                          // CREATE2 魔数
            factory,                          // UniswapV2Factory 地址
            keccak256(abi.encodePacked(token0, token1)), // salt
            keccak256(type(UniswapV2Pair).creationCode)  // init_code hash
        )))));
    }
}

// 这个函数被：
// 1. 前端调用 → 在 pair 部署前显示交易页面
// 2. Router 调用 → 判断 pair 是否已存在
// 3. 分析工具调用 → 追踪所有可能的 pair
```

#### 应用 2：L2 预部署（Predeploy）

```
Optimism / Arbitrum / zkSync 等 L2 解决方案使用 CREATE2 在 L2 上预部署合约：

L1 上的合约地址                  L2 上的合约地址
══════════════════              ══════════════════
0xL1_UniswapFactory     ──→     0xL2_UniswapFactory

原理：
1. L2 启动时，在创世块中执行一系列 CREATE2 部署
2. sender = 0x4200000000000000000000000000000000000000 (L2 专用预部署地址)
3. salt = L1 合约地址的低 32 字节或其他确定性映射
4. init_code = L1 合约的字节码
5. 结果：L1 和 L2 上相同功能的合约地址一一对应

好处：
- 开发者写一份前端代码，切换 RPC 即可在 L1/L2 上使用
- 跨链消息传递时，可以直接用地址作为标识
```

#### 应用 3：Gnosis Safe 确定性地创建

```solidity
// Gnosis Safe 使用 CREATE2 确保：
// 相同的 owner 集合 + 相同的 threshold → 相同的 Safe 地址
contract GnosisSafeProxyFactory {
    function createProxyWithNonce(
        address _singleton,    // Safe 实现合约
        bytes memory initializer,
        uint256 saltNonce
    ) public returns (GnosisSafeProxy proxy) {
        // 如果这批 owner + threshold 已经创建过 Safe
        // → 地址相同 → 跳过部署直接返回
        // 确保同一组 signer 只有一个 Safe 地址
    }
}
```

#### 应用 4：确定性质押（Deterministic Staking）

```solidity
// 场景：用户想参与质押，但在部署质押合约前就能开始累积奖励

// 步骤 1：链下预计算质押合约地址
address precomputed = computeCreate2Address(
    factory,
    keccak256(abi.encode(msg.sender)),
    keccak256(stakingContractCreationCode)
);

// 步骤 2：用户先转账到预计算地址（"提前报到"）
payable(precomputed).transfer(1 ether);

// 步骤 3：部署合约（合约中的 1 ETH 自动成为初始质押）
factory.deployStakingContract(msg.sender);

// 步骤 4：合约构造函数读取 address(this).balance → 1 ETH
// 用户立马开始赚取奖励，没有空窗期
```

### 5.6 CREATE2 的安全陷阱

#### 陷阱 1：地址碰撞攻击（Address Collision Attack）— 已修复

```
⚠️ 经典攻击（已被 EIP-3607 修复）：

攻击者：
1. 预计算目标地址 A
2. 反复尝试不同的 salt，生成大量地址
3. 找到一个能部署恶意合约的 (sender, salt, init_code_hash)
4. 如果能找到 init_code 使得 CREATE2 地址 = A
5. 在受害者部署之前抢先部署恶意合约

🔒 EIP-3607（2021）：EVM 规则修改——
如果一个地址的 nonce 为 0 但有代码，视为已部署；
CREATE2 不再覆盖已有代码的地址。
→ 即使攻击者"碰巧"算出相同地址，也无法覆盖。

但注意：攻击者可以先部署恶意合约到目标地址，
然后受害者用 CREATE2 部署时会"静默失败" → 受害者以为自己部署成功了，实际上没有。
```

#### 陷阱 2：selfdestruct 后重新部署

```
🔴 危险场景：

1. 合约通过 CREATE2 部署到地址 A
2. 合约包含 selfdestruct → 清除地址 A 的代码和 nonce
3. 地址 A 现在又"空"了
4. 如果再次用相同的 (sender, salt, init_code) 调用 CREATE2
   → EVM 会认为地址 A 是空的 → 重新部署！💥
   → 新合约与旧合约的 storage 完全不同
   → 但用户可能认为地址恢复了一致性

🛡️ 防御：
- 永远不要在可升级合约中包含 selfdestruct
- 如果必须使用，在合约中记录一个"部署版本号"或 nonce
```

#### 陷阱 3：跨链重放攻击

```
🔴 危险场景：

Ethereum L1:   Factory 地址 = 0x1111
Optimism L2:   Factory 地址 = 0x1111  (相同的地址）

开发者想部署到 L1 → 调用 Factory.deploy(salt, init_code)
但交易在 L1 上 pending，被 MEV 搜索者捕获

攻击者：
1. 在 Optimism L2 上中继这笔交易
2. L2 上部署成功 → 地址 A
3. 用户以为 A 在 L1 上，向 A（L2 上）转入资金 → 锁死

🛡️ 防御：
- 在 init_code 中包含 chainId
- 或者在 salt 中包含 chainId
- keccak256(abi.encodePacked(block.chainid, userSalt))
```

### 5.7 CREATE2 + EIP-1167 Minimal Proxy：终极组合

结合 CREATE2 的确定性地址和 EIP-1167 的极简克隆，可以实现**低成本 + 可预测地址 + 可升级**的架构：

```solidity
/**
 * @title CloneFactory
 * @dev 使用 CREATE2 + EIP-1167 创建确定性的极简代理
 */
contract CloneFactory {
    event CloneDeployed(address indexed clone, bytes32 indexed salt);

    /// @notice 部署 EIP-1167 极简代理（克隆）
    /// @param implementation 实现合约地址
    /// @param salt 确定性盐值
    /// @return clone 克隆合约地址
    function clone(
        address implementation,
        bytes32 salt
    ) external returns (address clone) {
        // EIP-1167 极简代理字节码（45 字节）
        bytes20 targetBytes = bytes20(implementation);

        // 构造 EIP-1167 字节码
        bytes memory bytecode = abi.encodePacked(
            hex"3d602d80600a3d3981f3",  // 构造函数（复制 runtime code）
            hex"363d3d373d3d3d363d73",  // runtime: delegatecall 序言
            targetBytes,                 // implementation 地址
            hex"5af43d82803e903d91602b57fd5bf3" // runtime: delegatecall + 返回
        );

        assembly {
            clone := create2(
                0,                   // value: 不发送 ETH
                add(bytecode, 0x20), // bytecode 起始位置（跳过 length）
                mload(bytecode),     // bytecode 长度
                salt                 // 确定性盐值
            )
        }

        require(clone != address(0), "CloneFactory: create2 failed");
        emit CloneDeployed(clone, salt);
    }

    /// @notice 预计算克隆地址（链下/前端使用）
    function predictCloneAddress(
        address implementation,
        bytes32 salt
    ) external view returns (address) {
        bytes20 targetBytes = bytes20(implementation);
        bytes memory bytecode = abi.encodePacked(
            hex"3d602d80600a3d3981f3",
            hex"363d3d373d3d3d363d73",
            targetBytes,
            hex"5af43d82803e903d91602b57fd5bf3"
        );

        return address(uint160(uint256(keccak256(abi.encodePacked(
            bytes1(0xff),
            address(this),       // sender = 此工厂
            salt,
            keccak256(bytecode)  // init_code hash
        )))));
    }
}

// 使用示例：确定性部署 1000 个用户钱包
contract WalletFactory is CloneFactory {
    address public walletImplementation;

    constructor(address _impl) { walletImplementation = _impl; }

    function createWallet(address user) external returns (address wallet) {
        // 每个用户的钱包地址是确定性的
        bytes32 salt = keccak256(abi.encodePacked(user));
        wallet = clone(walletImplementation, salt);
    }

    // 如果需要升级所有钱包：
    function upgradeAllWallets(address newImpl) external onlyOwner {
        walletImplementation = newImpl;
        // 所有已部署的钱包（EIP-1167 代理）会自动指向新实现
        // 因为它们读取的 implementation 地址来自不可变的字节码...等等，EIP-1167 的实现地址是硬编码的！
        // ⚠️ EIP-1167 代理本身不支持升级（实现地址写死在字节码中）
        // 需要结合 Beacon 模式或使用可升级的代理
    }
}
```

**注意**：纯粹的 EIP-1167 代理**不可升级**（实现地址硬编码在字节码中）。如果需要可升级的克隆工厂，应该使用 BeaconProxy 代替 EIP-1167。

---

## 六、多签 + 时间锁升级实战

### 6.1 为什么需要多签 + 时间锁？

单 EOA 控制的升级存在致命缺陷：

```
攻击场景：
  1. 管理员私钥泄露
  2. 攻击者调用 upgradeTo(恶意合约)
  3. 恶意合约 drain() 转走所有资金
  4. 用户资产瞬间归零

时间差：从私钥泄露到资金被盗 → 0 秒。用户没有任何反应时间。
```

多签 + 时间锁的解决方案：

```
多签（Gnosis Safe）： N/M 签名才能执行 → 不能单点控制
  + 
时间锁（Timelock）：执行前等待 T 时间 → 用户有 T 时间可以 exit

攻击场景变为：
  1. N 个签名者中 M 个私钥同时泄露
  2. 攻击者提议升级到恶意合约
  3. 时间锁开始倒计时（如 48 小时）
  4. 社区/监控机器人发现异常
  5. 剩余安全签名者取消提案
  6. 或用户在 48 小时内 withdraw 走全部资金
```

### 6.2 完整架构

```mermaid
graph TD
    subgraph "治理层"
        SAFE["🔐 Gnosis Safe 多签<br/>（3/5 或 5/9）<br/><br/>signer1: 0xAlice<br/>signer2: 0xBob<br/>signer3: 0xCarol<br/>signer4: 0xDave<br/>signer5: 0xEve<br/><br/>threshold: 3"]
    end

    subgraph "时间锁层"
        TL["⏳ TimelockController<br/>═══════════════════════<br/>minDelay: 48 hours<br/>proposer: Safe<br/>executor: 任何人（或 Safe）"]
    end

    subgraph "合约层"
        PROXY["⚡ UUPS Proxy"]
        IMPL["📜 Implementation"]
    end

    subgraph "监控层"
        MONITOR["🤖 监控机器人<br/>（可选但强烈建议）"]
    end

    SAFE -->|"schedule(upgradeTo, delay)"| TL
    TL -->|"等待 minDelay 后<br/>execute(upgradeTo)"| PROXY
    PROXY -->|"DELEGATECALL"| IMPL
    MONITOR -.->|"监听 Timelock 事件<br/>发现恶意提案 → 报警"| TL

    style SAFE fill:#8b5cf6,color:#fff
    style TL fill:#f59e0b,color:#000
    style PROXY fill:#3b82f6,color:#fff
    style IMPL fill:#60a5fa,color:#fff
    style MONITOR fill:#10b981,color:#fff
```

### 6.3 完整升级流程时序图

```mermaid
sequenceDiagram
    participant Dev as 🔧 开发团队
    participant Safe as 🔐 Gnosis Safe (3/5)
    participant TL as ⏳ TimelockController
    participant Proxy as ⚡ UUPS Proxy
    participant ImplV1 as 📜 Impl V1
    participant ImplV2 as 📜 Impl V2
    participant Monitor as 🤖 监控机器人
    participant Users as 👥 用户

    Note over Dev,Users: ═════════ 阶段 1：准备与提议 ═════════

    Dev->>ImplV2: 部署 V2 合约
    Dev->>Dev: 构造 upgradeTo(0xImplV2) 的 calldata

    Note over Dev: 将升级交易提交给 Safe

    Dev->>Safe: proposeTransaction:<br/>Timelock.schedule(<br/>  target: Proxy,<br/>  value: 0,<br/>  data: upgradeTo(0xImplV2),<br/>  delay: 48 hours<br/>)

    Note over Safe: 收集多签（需 ≥3/5）

    Safe->>Safe: signer1 签名
    Safe->>Safe: signer2 签名
    Safe->>Safe: signer3 签名 ✅ 达到阈值

    Note over Dev,Users: ═════════ 阶段 2：排队与等待 ═════════

    Safe->>TL: schedule(upgradeTo(V2), 48h)

    TL->>TL: 计算执行时间 = now + 48h
    TL->>TL: 存入队列：id = keccak256(target, value, data, salt, delay)
    TL->>TL: emit CallScheduled(id, target, value, data, delay)

    Monitor->>TL: 监听到 CallScheduled 事件
    Monitor->>Monitor: 验证 target 和 data 是否合法
    Note over Monitor: 如果发现异常 → 告警 / 自动通知社区

    Note over Users: ⏰ 用户有 48 小时的时间窗口<br/>可以做：<br/>• 审查升级内容<br/>• 如果不认可 → withdraw 资金<br/>• 或通过治理否决提案

    Note over Dev,Users: ═════════ 阶段 3：执行 ═════════

    Note over TL: 48 小时后...

    Safe->>TL: execute(upgradeTo(V2))

    TL->>TL: require(block.timestamp >= executionTime)
    TL->>TL: require(isOperation(id))
    TL->>TL: 从队列中移除 id

    TL->>Proxy: CALL upgradeTo(0xImplV2)
    Note over Proxy: msg.sender = Timelock

    Proxy->>ImplV1: DELEGATECALL upgradeTo(0xImplV2)

    ImplV1->>ImplV1: _authorizeUpgrade(0xImplV2)
    Note over ImplV1: 检查：msg.sender == Timelock?<br/>（需在 V1 中配置 Timelock 为有权升级者）

    ImplV1->>Proxy: SSTORE(IMPLEMENTATION_SLOT, 0xImplV2)
    ImplV1->>Proxy: emit Upgraded(0xImplV2)

    TL-->>Safe: ✅ execute 成功

    Note over Dev,Users: ═════════ 阶段 4：验证 ═════════

    Dev->>Proxy: transfer(to, amount) 测试调用
    Proxy->>ImplV2: DELEGATECALL
    ImplV2-->>Proxy: ✅ V2 逻辑执行成功

    Note over Users: 🎉 升级完成！用户经历了完整的时间锁流程
```

### 6.4 时间锁参数配置指南

#### OpenZeppelin TimelockController 配置

```solidity
// 部署 TimelockController
contract DeployTimelock is Script {
    function run() external {
        // 参数配置
        uint256 minDelay = 2 days;  // ⏰ 最小延迟：48 小时

        // proposers: 谁可以提议（通常是 Safe 多签地址）
        address[] memory proposers = new address[](1);
        proposers[0] = 0xSafeAddress;  // Gnosis Safe

        // executors: 谁可以执行（通常设为 address(0) 表示任何人都可以执行）
        // 设任何人都可以执行 = 去中心化：有人付 Gas 就能执行
        // 设只允许 Safe = 中心化：只有多签能执行
        address[] memory executors = new address[](1);
        executors[0] = address(0);  // 任何人都可以执行

        // admin: 可以修改 minDelay 和 proposers/executors
        // 建议也设成 Safe，或设成 address(0) 永久锁定配置
        address admin = 0xSafeAddress;

        TimelockController timelock = new TimelockController(
            minDelay,
            proposers,
            executors,
            admin
        );

        console.log("Timelock deployed at:", address(timelock));
    }
}
```

#### 参数配置参考表

| 参数 | 推荐值 | 说明 | 风险 |
|------|-------|------|------|
| **minDelay** | 2 days (172800 秒) | 给用户足够的反应时间 | 太长：紧急修复被延误；太短：用户来不及 exit |
| **minDelay（紧急）** | 6 hours | 关键基础设施（DEX/借贷） | 用户反应时间缩短，需配合自动化监控 |
| **minDelay（治理）** | 7 days | DAO 治理提案 | 给社区充分的讨论和投票时间 |
| **proposers** | Safe 多签地址 | 谁可以发起提案 | 太宽：任何人都能发起垃圾提案 |
| **executors** | `address(0)`（任何人） | 谁可以执行已排队的提案 | 设限：提案到期无人执行 = 升级卡死 |
| **admin** | Safe 多签地址 或 `address(0)` | 谁可以修改 Timelock 配置 | 设为 `address(0)` = 配置永久锁定（最大安全性） |

#### 高级配置：分层时间锁

```solidity
// 高级模式：不同操作类型使用不同的时间锁

// 普通操作：2 days
TimelockController normalTimelock = new TimelockController(
    2 days,
    proposers,
    executors,
    admin
);

// 紧急操作：6 hours（如暂停合约）
TimelockController emergencyTimelock = new TimelockController(
    6 hours,
    proposers,
    executors,
    admin
);

// 在代理的 _authorizeUpgrade 中：
function _authorizeUpgrade(address newImpl) internal override {
    // 正常升级 → 必须通过 2-day 时间锁
    require(
        msg.sender == address(normalTimelock),
        "Upgrade must go through normal timelock"
    );
}
```

### 6.5 配置 Gnosis Safe + Timelock 的完整流程

```solidity
// 步骤 1: 使用 Safe 作为合约的 owner
contract MyContractV1 is UUPSUpgradeable, OwnableUpgradeable {
    function initialize(address _owner) public initializer {
        // _owner = TimelockController 地址
        __Ownable_init();
        _transferOwnership(_owner);
        __UUPSUpgradeable_init();
    }

    function _authorizeUpgrade(address) internal override onlyOwner {}
}

// 步骤 2: 部署顺序
// 1. 部署 MyContractV1（Implementation）
// 2. 部署 UUPS Proxy，指向 V1
// 3. 部署 TimelockController（minDelay=48h, proposer=Safe）
// 4. 部署 Gnosis Safe（3/5 signers）
// 5. 调用 Proxy.initialize(timelockAddress)
//     → Proxy 的 owner = Timelock
//     → Timelock 的 proposer = Safe
//     → 升级流程：Safe 提议 → Timelock 排队 → 等待 → 执行升级

// 步骤 3: 验证权限链
// 检查 1: Proxy 的 owner 应该是 Timelock
// 检查 2: Timelock 的 proposer 应该是 Safe
// 检查 3: Safe 的 threshold 应该是 ≥ 3
// 检查 4: Timelock 的 minDelay 应该是 48h
```

### 6.6 紧急响应预案

即使有多签和时间锁，也需要紧急响应能力：

```solidity
// 方案 1: 紧急暂停（Pausable + 多签）
contract EmergencyGuard {
    // 紧急暂停不需要经过时间锁（立即生效）
    // 但需要多签（≥3/5）
    function emergencyPause() external {
        require(msg.sender == safeAddress, "Only Safe");
        // 多签达成 → 立即暂停
        pausableContract.pause();
    }

    // 紧急升级仍需时间锁（防止滥用）
    function emergencyUpgrade(address newImpl) external {
        require(msg.sender == safeAddress, "Only Safe");
        // 仍然走时间锁，但延迟较短（6 小时）
        timelock.schedule(proxy, 0, upgradeData, 6 hours);
    }
}
```

| 操作类型 | 多签要求 | 时间锁 | 生效时间 |
|---------|---------|--------|---------|
| 普通升级 | 3/5 | 48h | 48 小时后 |
| 紧急升级 | 5/5（全体一致） | 6h | 6 小时后 |
| 暂停合约 | 3/5 | 无（立即） | 即时 |
| 恢复合约 | 3/5 | 6h | 6 小时后 |
| 提取费用 | 3/5 | 24h | 24 小时后 |

---

## 七、面试题：检验你的升级机制理解

### Q1: Transparent Proxy、UUPS Proxy、Beacon Proxy 分别适合什么场景？请画出决策树。

**参考答案**：

决策树（口头描述版）：
```
需要升级吗？
├─ 否 → 不可变合约（Gas 最低，信任最小化）
└─ 是 → 单个合约还是多个同构合约？
    ├─ 单个 → 对 Gas 敏感吗？
    │   ├─ 是 → UUPS Proxy（每次调用省 ~700 gas）
    │   └─ 否 / 老项目 → Transparent Proxy（社区最成熟）
    └─ 多个同构 → Beacon Proxy（O(1) 批量升级）

所有方案都应配合：多签（Gnosis Safe）+ 时间锁（TimelockController）
```

加分回答：
- Beacon Proxy 的 Proxy 指向一个 Beacon 合约，Beacon 存储 implementation 地址。升级 Beacon 即可同步升级所有 Proxy。
- UUPS 的升级逻辑在 Implementation 中，V2 如果遗漏 `_authorizeUpgrade` 或 `UUPSUpgradeable`，合约永久锁定。
- Transparent 的 admin 永远无法调用 Implementation 的函数 —— 这是"透明"的含义。

---

### Q2: UUPS 和 Transparent Proxy 在 Storage 层面有什么区别？为什么 UUPS 不会有选择器冲突？

**参考答案**：

**Storage 层面**：两者都使用 EIP-1967 非结构化存储，核心变量的槽位相同：
- `keccak256("eip1967.proxy.implementation") - 1` 存实现地址
- Transparent 额外在 `keccak256("eip1967.proxy.admin") - 1` 存 admin 地址

两者的业务数据都存储在 Proxy 的 storage 中，通过 DELEGATECALL 让 Impl 的代码修改 Proxy 的存储。这个机制是一样的。

**选择器冲突**：
- Transparent Proxy 的 Proxy 合约有自己定义的函数（`upgradeTo`, `upgradeToAndCall`, `changeAdmin`）。如果 Impl 也有同名函数，它们的 4 字节选择器会冲突。Transparent 的解决方案是用 `msg.sender == admin` 分流：admin 调用的走 Proxy 自身逻辑，用户调用的走 DELEGATECALL。
- UUPS Proxy **不定义任何函数**，它只有一个 `fallback()`。所有调用（包括 `upgradeTo`）都无条件 DELEGATECALL 到 Impl。`upgradeTo` 的逻辑在 Impl 中，所以"调用 upgradeTo"和"调用 transfer"对 Proxy 来说完全一样——都是无条件转发。不存在选择器冲突。

---

### Q3: CREATE2 的地址碰撞攻击是什么？EIP-3607 如何缓解？

**参考答案**：

CREATE2 地址碰撞攻击的原理：
```
攻击者可以构造不同的 init_code（初始化代码 + 构造函数参数），
使得 keccak256(0xFF, factory, salt, keccak256(init_code)) 碰撞到目标地址。
→ 如果碰撞成功，攻击者可以先于受害者部署恶意合约到目标地址。
```

**EIP-3607（2021 年 5 月）的解决方案**：
- 规则修改：如果一个地址的 nonce 为 0 但有代码 → 视为已部署
- CREATE2 遇到已有代码/非零 nonce 的地址 → 静默失败（返回 address(0)）
- 攻击者即使"碰巧"算出相同地址，也无法在已有合约的地址上覆盖部署

**残余风险**：
- 攻击者可以**先**部署恶意合约到目标地址
- 受害者后续用 CREATE2 部署时会失败（但不会 revert，只是返回 address(0)）
- 受害者需要检查部署返回值，否则可能误以为部署成功

**完整防御**：
1. 部署后验证 `deployedAddress != address(0)` 且 `deployedAddress == predictedAddress`
2. 对于有构造函数参数的，验证合约状态（如 `owner() == expectedOwner`）
3. 不要在 init_code 中硬编码可变的构造函数参数——使用工厂传递

---

### Q4: 为什么单独的多签不够，必须加上时间锁？

**参考答案**：

多签和时间锁解决的是不同层面的问题：

**多签解决的问题：单点作恶**
- 单 EOA 管理员：私钥泄露 → 合约被劫持
- 多签：需要 M/N 个签名者同时被攻破才可能作恶

**时间锁解决的问题：用户权益保障**
```
场景：3/5 多签中，3 个签名者串谋（或被同时胁迫）
→ 提议升级到恶意合约
→ 如果只有多签：3/5 签名 → 立即执行 → 所有用户资金被盗
→ 如果有时间锁：3/5 签名 → 48 小时等待 → 用户可以：
    1. 通过监控机器人发现异常
    2. 在 48 小时内 withdraw 资金
    3. 剩余的签名者撤销提案
    4. 社区舆论施压
```

**时间锁不是防作恶的，而是给用户"逃命"的时间窗口。**

类比：多签 = 保险柜需要 3 把钥匙；时间锁 = 即使 3 把钥匙齐了，保险柜也要等 48 小时才打开。

---

### Q5: 描述 DELEGATECALL 的上下文继承关系（msg.sender / msg.value / address(this) / storage）。

**参考答案**：

DELEGATECALL 的核心规则：**调用者的上下文全部传递给被调用者，但代码来自被调用者。**

| 上下文 | DELEGATECALL 中的值 | 与 CALL 的区别 |
|--------|-------------------|---------------|
| `msg.sender` | **原始调用者（不变）** | CALL 中变为中间合约地址 |
| `msg.value` | **原始 value（不变）** | CALL 中可传递 value |
| `address(this)` | **调用合约地址（Proxy）** | CALL 中是被调用合约地址 |
| `storage` | **调用合约的 storage（Proxy）** | CALL 中是被调用合约的 storage |
| `code` | **被调用合约的 code（Impl）** | CALL 中也是被调用合约的 code |
| `tx.origin` | **原始 EOA（不变）** | 不变（tx.origin 永远不变） |

**记忆口诀**：
- 代码看 Impl，数据看 Proxy
- msg.sender 穿透（谁最初调用就是谁）
- address(this) = Proxy（Impl 的代码认为自己"就是"Proxy）
- msg.value 穿透（ETH 留在 Proxy，但 Impl 的代码能看到这个 value）

**常见陷阱面试追问**：
- Q: 在 Impl 中用 `address(this).balance` 查的是谁的余额？
- A: Proxy 的余额。因为 `address(this)` 在 DELEGATECALL 中是 Proxy 地址。

- Q: 在 Impl 的 constructor 中初始化 storage 可以吗？
- A: 不可以。Proxy 的 constructor 在 Proxy 部署时执行，Impl 的 constructor 在 Impl 部署时执行——两者的 storage 是分离的。必须用 `initialize()` 函数代替 constructor，通过 Proxy 的 fallback → DELEGATECALL 执行初始化。

- Q: UUPS 的 Proxy 升级后，旧 Impl 还在链上吗？
- A: 在。旧 Impl 合约代码永久存在于那个地址上，但 Proxy 不再指向它。除非旧 Impl 包含 `selfdestruct`，否则代码永远不会被删除。

---

## 八、总结与最佳实践

### 架构推荐（按项目阶段）

```
🚀 项目早期（测试网 / 快速迭代）:
  Transparent Proxy + 1 EOA 管理
  → 原因：最成熟、调试资料最多、犯错后最容易找到解决方案

🏗️ 主网启动前:
  迁移到 UUPS Proxy + 2/3 多签
  → 原因：Gas 更优、更现代化、多签防单点

🔒 主网 TVL > $1M:
  UUPS Proxy + 3/5 Safe + 48h Timelock
  → 原因：资金量大了必须有时间锁，给用户逃命机会

🏦 协议成熟 / TVL > $100M:
  UUPS Proxy + 5/9 Safe + 7d Timelock + 监控机器人 + 紧急暂停
  → 原因：像银行金库一样管理，多层防护
```

### 部署检查清单

在部署可升级合约前，确认以下项目：

- [ ] **Storage 布局**：V2 的变量顺序、类型与 V1 完全一致，仅在末尾追加新变量（或用 `__gap` 预留）
- [ ] **initializer vs constructor**：Impl 使用 `initialize()` 且加 `initializer` modifier，constructor 中调用 `_disableInitializers()`
- [ ] **UUPS 升级路径**：V2 继承了 `UUPSUpgradeable`，实现了 `_authorizeUpgrade`
- [ ] **权限配置**：`_authorizeUpgrade` 中验证了正确的权限（Timelock / Safe / Owner）
- [ ] **CREATE2 验证**：部署后检查 `deployedAddress != address(0)` 且 `deployedAddress == predictedAddress`
- [ ] **时间锁延迟**：`minDelay` 设置合理（≥ 48h 用于生产环境）
- [ ] **监控部署**：事件监听覆盖 `Upgraded`、`CallScheduled`、`CallExecuted`
- [ ] **紧急响应**：有 Pausable 能力（配合多签，不受时间锁约束）

---

## 参考资料

- [EIP-1967: Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967) — 代理合约存储槽位标准，定义 `keccak256("eip1967.proxy.implementation") - 1` 伪随机槽位
- [EIP-1822: UUPS (Universal Upgradeable Proxy Standard)](https://eips.ethereum.org/EIPS/eip-1822) — UUPS 可升级代理标准
- [EIP-1014: Skinny CREATE2](https://eips.ethereum.org/EIPS/eip-1014) — CREATE2 操作码规范
- [EIP-1167: Minimal Proxy Contract](https://eips.ethereum.org/EIPS/eip-1167) — 极简代理合约（克隆工厂，45 字节）
- [EIP-3607](https://eips.ethereum.org/EIPS/eip-3607) — 禁止 CREATE/CREATE2 覆盖已有代码的地址（防碰撞攻击）
- [EIP-2535: Diamond Standard](https://eips.ethereum.org/EIPS/eip-2535) — 多面代理标准（升级机制的高级形式）
- [OpenZeppelin Upgrades Plugins](https://docs.openzeppelin.com/upgrades-plugins) — OpenZeppelin 可升级合约官方文档
- [OpenZeppelin TimelockController](https://docs.openzeppelin.com/contracts/5.x/api/governance#TimelockController) — 时间锁控制器
- [Gnosis Safe](https://safe.global/) — 多签钱包（现更名为 Safe）
- [OpenZeppelin Proxy Patterns](https://blog.openzeppelin.com/proxy-patterns) — OpenZeppelin 博客：代理模式深度解析
- [EVM Codes: CREATE2](https://www.evm.codes/#f5) — CREATE2 操作码的 EVM 层面解释
- [Trail of Bits: Slither Upgradability Checks](https://github.com/crytic/slither/wiki/Upgradeability-Checks) — Slither 静态分析的升级安全检查清单

---

> 📖 **关联阅读**：
> - [合约设计模式](/02-smart-contracts/design-patterns) — 代理模式概述及更多模式（工厂、钻石、提款、CEI）
> - [OpenZeppelin 合约库](/02-smart-contracts/openzeppelin) — OZ 合约库中代理模式的工程实现
> - [ERC 标准大全](/02-smart-contracts/erc-standards) — ERC-4337（账户抽象）和 ERC-6551（TBA）等与代理相关的标准
