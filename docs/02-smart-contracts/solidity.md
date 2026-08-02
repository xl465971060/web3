# Solidity 语言全解：类型系统、继承、ABI、事件、汇编

## 背景与痛点

2014 年，以太坊团队面临一个抉择：用什么语言编写智能合约？Bitcoin Script 图灵不完备（故意为之，出于安全考虑），Serpent 类似 Python 但在 DAO 事件中暴露出严重安全问题，LLL 过于底层开发效率极低。最终 Gavin Wood 设计了 Solidity —— 语法类似 JavaScript/C++，面向合约编程，静态类型，编译到 EVM 字节码。截至 2025 年，Solidity 已迭代到 0.8.28，是以太坊生态中占比超过 94% 的智能合约语言。

Solidity 开发者的核心痛点：

- **隐式行为的陷阱**：整数溢出（0.7 及之前）不报错直接回绕、未初始化的 storage 指针指向 slot 0、`delegatecall` 不改变 `msg.sender` 但改变代码上下文。这些"静默失败"是历史上重大安全漏洞的根源。
- **版本碎片化**：0.8.x 引入默认溢出检查后 Gas 成本增加，遗留项目在 0.6/0.7/0.8 之间横跳。不同版本的编译产物（字节码）不兼容，Etherscan 验证常因编译器版本不匹配而失败。
- **安全性 vs 灵活性**：`tx.origin` 的滥用、`transfer()` 的 2300 gas 限制（EIP-1884 之后 SLOAD 成本增加，transfer 在很多场景已不工作）、`ecrecover` 的签名可锻性——每个都是历史漏洞的温床。
- **Yul 汇编的陡峭学习曲线**：优化 Gas 必须写汇编，但手写 opcode 容易出错且缺乏编译器保护。Solidity 的类型安全在此完全消失，错误不会在编译期暴露。
- **ABI 编解码的理解不足**：很多开发者只使用 `abi.encode` 而不理解其底层规则，导致跨合约调用时参数解析失败或选择器碰撞。

## 学习流程图

以下是 Solidity 的推荐学习路径，从基础类型出发，逐步深入到底层机制：

```mermaid
graph TD
    VT["1. Value Types<br/>bool / uint / int / address / bytesN / enum"] --> FR["2. Functions & Modifiers<br/>visibility / mutability / custom modifiers"]
    VT --> RT["3. Reference Types<br/>array / mapping / struct / storage-memory-calldata"]

    FR --> IH["4. Inheritance & Interfaces<br/>single / multiple / C3 linearization / virtual-override"]
    RT --> IH

    IH --> LB["5. Libraries<br/>using-for / internal vs external / embedded vs linked"]
    LB --> EE["6. Events & Errors<br/>emit / indexed / LOG opcodes / custom errors"]

    EE --> ASM["7. Assembly & Yul<br/>inline assembly / gas optimization / memory layout"]
    ASM --> ADV["8. Advanced Patterns<br/>proxy / delegatecall / create2 / transient storage"]

    style VT fill:#4ade80,color:#000
    style ASM fill:#f87171,color:#000
    style ADV fill:#fbbf24,color:#000
```

> 学习建议：绿色节点是必须精通的基础；红色节点是进阶优化技能，建议掌握前六项后再深入；黄色节点是实战中高频出现的模式。箭头表示依赖关系——后面的模块通常需要前面模块的知识。函数修饰器和继承体系是 Solidity 区别于传统语言的核心特征，应投入最多时间。

## 核心模块

### 1. 值类型与引用类型

Solidity 的类型系统分为两大类：**值类型**（Value Types）和**引用类型**（Reference Types）。理解它们的区别——尤其在赋值和函数传参时的行为——是写出安全合约的基础。

#### 1.1 值类型详解

值类型在赋值或传参时总是**按值拷贝**，即创建一份全新的独立副本。修改副本不影响原始变量。

| 类型 | 位宽 | 默认值 | 用途与说明 |
|------|------|--------|-----------|
| `bool` | 1 byte（实际占用） | `false` | 条件判断。不能用非布尔值隐式转换（与 C 不同），`if(1)` 编译报错 |
| `uint8` ~ `uint256` | 8~256 bits，步进 8 | `0` | 无符号整数。`uint` 是 `uint256` 的别名。0.8+ 默认溢出 revert |
| `int8` ~ `int256` | 8~256 bits，步进 8 | `0` | 有符号整数。`int` 是 `int256` 的别名。范围：`-2^(n-1)` 到 `2^(n-1)-1` |
| `address` | 160 bits（20 bytes） | `0x0000...0000` | 以太坊地址。有 `address payable` 子类型，支持 `.transfer()` 和 `.send()` |
| `bytes1` ~ `bytes32` | 8~256 bits，步进 8 | `0x00...00` | 固定长度字节数组。`bytes32` 常用于存储哈希值 |
| `enum` | 最小容纳所有成员的 uint8+ | 第一个成员（值为 0） | 枚举类型。最多 256 个成员。可显式与整数互转 |

**`address` 类型的重要成员**：

```solidity
address addr = 0xAb8483F64d9C6d1EcF9b849Ae677dD3315835cb2;

// 余额查询（单位：wei）
uint256 balance = addr.balance;  // 等同于 balanceOf(addr)

// 0.8+ 推荐：使用 call 发送 ETH
(bool success, ) = payable(addr).call{value: 1 ether}("");
require(success, "Transfer failed");

// address 类型的成员方法（0.6+）
address payable wallet = payable(addr);
wallet.transfer(1 ether);  // 固定 2300 gas，失败自动 revert（不推荐）
wallet.send(1 ether);      // 固定 2300 gas，返回 bool（不推荐）
```

**`bytes32` vs `bytes` vs `string`**：

- `bytes32` 是值类型（固定 32 字节），适合存储哈希、merkle root 等定长数据。
- `bytes` 是引用类型（动态字节数组），存储变长二进制数据。
- `string` 是 `bytes` 的 UTF-8 包装，按字符处理但底层也是字节数组。

#### 1.2 引用类型详解

引用类型在赋值或传参时不拷贝数据，而是传递**指向存储位置的引用**（底层是一个指针）。修改引用即修改原始数据。

**数组（array）**：

```solidity
// 动态数组：长度可变，存储在 storage/memory 均可
uint256[] public dynamicArray;            // storage 中的动态数组

function pushDemo() public {
    dynamicArray.push(42);                // 追加元素
    dynamicArray.push(100);
    dynamicArray.pop();                   // 移除最后一个元素
    delete dynamicArray[0];               // 将索引 0 重置为默认值 0（不改变长度）
    uint256 len = dynamicArray.length;    // 获取长度：1（pop 后变为 1）
}

// 定长数组：长度不可变
uint256[5] public fixedArray;             // 长度固定为 5
// fixedArray.push(1);  // ❌ 编译错误：定长数组没有 push/pop

// memory 中的数组必须用 new 创建并指定大小
function memoryArray() public pure returns (uint256[] memory) {
    uint256[] memory arr = new uint256[](3);
    arr[0] = 10;
    arr[1] = 20;
    arr[2] = 30;
    return arr;
}
```

**映射（mapping）**：

```solidity
// mapping 的本质是一个哈希表：mapping(KeyType => ValueType)
mapping(address => uint256) public balances;
mapping(address => mapping(address => bool)) public allowances; // 嵌套 mapping

function mappingDemo() public {
    balances[msg.sender] = 100;           // 写入
    uint256 bal = balances[msg.sender];   // 读取（不存在时返回默认值 0）
    delete balances[msg.sender];          // 删除（重置为默认值）

    // mapping 的 Key 限制：
    // ✅ 允许：uint、int、address、bool、bytesN、enum、合约类型
    // ❌ 不允许：动态数组、mapping、struct、string、bytes（动态类型不可哈希）
}
```

> **为什么 mapping 不能遍历？** mapping 在 EVM 的存储层不是一个完整的"哈希表结构"——它只是一个键值对的存储槽映射。每个 `mapping[key]` 的存储位置由 `keccak256(abi.encode(key, mappingSlot))` 计算得到，所有值分散在 2^256 的巨大存储空间中。EVM 不维护"已使用槽位列表"，因此无法枚举。如需遍历，必须自己维护一个键的数组（如 `address[] public userList`），Gas 成本由你承担。

**结构体（struct）**：

```solidity
struct Proposal {
    string title;
    uint256 voteCount;
    address proposer;
    bool executed;
}

Proposal[] public proposals; // struct 组成的动态数组

function createProposal(string memory _title) public {
    // 显式初始化每个字段
    proposals.push(Proposal({
        title: _title,
        voteCount: 0,
        proposer: msg.sender,
        executed: false
    }));
}
```

#### 1.3 storage / memory / calldata — 三者的本质区别

这是 Solidity 中最重要的概念之一，也是面试和审计的高频点。三者不是"速度"的区别，而是**数据存储位置**的区别——决定了数据生命周期、Gas 成本和修改语义。

| 维度 | `storage` | `memory` | `calldata` |
|------|-----------|----------|------------|
| **存储位置** | 链上持久存储（对应 EVM 的 Storage Trie） | 函数调用期间的临时内存（EVM Memory） | 交易 calldata（只读，链上永久可见但不可修改） |
| **生命周期** | 永久（直到被显式删除） | 函数调用结束后释放 | 函数调用期间（交易提交后永久存在于链历史但不能被合约修改） |
| **修改权限** | 可读写 | 可读写 | **只读**（任何修改编译报错） |
| **Gas 成本** | SSTORE（写）极贵：20k gas（非零→零，有退款）、5k（非零值变更）、2.9k（零→非零）。SLOAD（读）较贵：2100 gas（warm）、2600（cold） | 相对便宜：MSTORE/MLOAD = 3 gas | 极便宜：CALLDATALOAD = 3 gas |
| **适用场景** | 状态变量（合约级数据） | 临时计算、函数内创建的数组 | 外部函数的输入参数（external 函数默认且推荐） |
| **指针语义** | 赋值是引用（别名），修改反映到原变量 | 赋值是引用（底层指针），但跨函数传递时拷贝 | N/A |

**关键陷阱：storage 指针的未初始化问题**：

```solidity
contract StorageTrap {
    uint256[] public data;

    // ❌ 未初始化的 storage 指针默认指向 slot 0
    function bad() public {
        uint256[] storage arr;  // 指向 slot 0 → 即 data 变量所在位置
        arr.push(1);            // 意外修改了 data！
    }

    // ✅ 显式赋值
    function good() public {
        uint256[] storage arr = data;  // 明确指向 data
        arr.push(1);                   // 符合预期
    }

    // ✅ 使用 memory 避免 storage 指针问题
    function safe() public view returns (uint256[] memory) {
        uint256[] memory arr = new uint256[](data.length);
        for (uint256 i = 0; i < data.length; i++) {
            arr[i] = data[i];          // 完全拷贝，不影响 storage
        }
        return arr;
    }
}
```

**引用类型赋值行为总结**：

| 场景 | 行为 | 示例 |
|------|------|------|
| `storage = storage` | 引用（别名），修改一方影响另一方 | `uint256[] storage x = data; x.push(1);` 修改了 data |
| `memory = storage` | **完全拷贝**（昂贵），修改 safe | `uint256[] memory x = data; x[0] = 5;` 不影响 data |
| `memory = memory` | 引用（底层指针相同内存区域），修改互相影响 | 同一函数内多个 memory 变量指向同一块 |
| `storage = memory` | **完全拷贝**到 storage（昂贵） | `data = arr;` 将 memory 数组写入 storage |

#### 1.4 混合类型的类型检查

```solidity
// ✅ 同类型赋值
uint256 a = 100;
uint256 b = a;              // OK

// ❌ 不同类型不可隐式转换
uint8 c = 255;
// uint256 d = c;           // 这个实际是 OK 的（小→大隐式安全）
// uint8 e = a;             // ❌ 编译错误：大→小不安全，需显式转换
uint8 e = uint8(a);         // ✅ 显式转换

// ❌ 有符号←→无符号不可隐式
int256 f = -1;
// uint256 g = f;           // ❌ 编译错误
uint256 g = uint256(f);     // ✅ 显式（但结果是 2^256 - 1，非常危险！）

// address payable 转换
address normal = 0x1234...;
address payable ap = payable(normal); // 0.6+ 显式转换
```

### 2. 函数修饰器与可见性

Solidity 的函数有三种关键属性：**可见性**（谁可以调用）、**可变性**（是否修改状态）和**自定义修饰器**（复用前置条件）。

#### 2.1 可见性与可变性

```solidity
contract VisibilityDemo {
    // === 可见性（visibility） ===
    function publicFn() public pure returns (string memory) {
        return "任何人都可以调用：外部账户 + 合约内部 + 子合约";
    }

    function externalFn() external pure returns (string memory) {
        return "只能外部调用（EOA 或其它合约）；内部调用需用 this.fn()";
    }

    function internalFn() internal pure returns (string memory) {
        return "本合约 + 子合约可调用；外部不可";
    }

    function privateFn() private pure returns (string memory) {
        return "仅本合约内可调用（子合约也不行）";
    }

    // === 可变性（mutability） ===
    uint256 public count;

    function read() public view returns (uint256) {
        return count;                 // view: 承诺不修改状态
    }

    function compute() public pure returns (uint256) {
        return 2 + 2;                 // pure: 承诺不读也不写状态
    }

    function increment() public {
        count += 1;                   // 默认：可修改状态（payable 或非 payable）
    }

    function receiveEth() public payable {
        // payable: 可以接收 ETH
    }
}
```

> **何时用 `external` vs `public`？** 如果函数只被外部调用（EOA 或其它合约），始终使用 `external`——它的 calldata 参数比 `public` 的 memory 参数便宜得多。`public` 会生成两套入口（外部 + 内部），增加字节码大小。

#### 2.2 自定义修饰器（modifier）：why & when

修饰器的本质是**可复用的前置条件检查**，类似于面向切面编程（AOP）中的 before advice。它们解决了三个问题：

**Why —— 为什么需要 modifier？**

1. **消除重复代码**：多个函数需要相同的前置检查（如 `onlyOwner`），不必在每个函数内部重复 `require`。
2. **提高可读性**：函数签名上的修饰器一目了然，不需要进入函数体才能看到访问控制。
3. **防止遗漏**：将访问控制提升到函数签名级别，降低"忘了写 require"的风险。

**When —— 何时使用 modifier？**

```solidity
contract AccessControl {
    address public owner;
    bool public paused;

    constructor() { owner = msg.sender; }

    // 场景 1：所有受限操作的访问控制
    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;   // 占位符：函数体在此处执行
    }

    // 场景 2：紧急暂停机制
    modifier whenNotPaused() {
        require(!paused, "Contract paused");
        _;
    }

    // 场景 3：带参数的修饰器
    modifier onlyAfter(uint256 _timestamp) {
        require(block.timestamp >= _timestamp, "Too early");
        _;
    }

    // 场景 4：组合修饰器（从最左到最右顺序执行）
    function withdraw()
        external
        onlyOwner
        whenNotPaused
        onlyAfter(1735689600)
    {
        // 三个检查全部通过后才执行此代码
        payable(owner).transfer(address(this).balance);
    }

    function pause() external onlyOwner { paused = true; }
    function unpause() external onlyOwner { paused = false; }
}
```

> **修饰器的执行顺序**：`_` 之前的代码在函数体之前执行，`_` 之后的代码在函数体之后执行。多个修饰器按书写顺序从左到右执行。

### 3. 继承体系与接口

继承是 Solidity 实现代码复用和标准化的核心机制。Solidity 支持**多重继承**并使用 **C3 线性化**解决菱形继承问题。

#### 3.1 单继承与多继承

```solidity
// 基础合约
contract Ownable {
    address public owner;

    constructor() { owner = msg.sender; }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    function transferOwnership(address newOwner) public onlyOwner {
        require(newOwner != address(0), "Zero address");
        owner = newOwner;
    }
}

// 单继承
contract SingleChild is Ownable {
    // 直接使用 owner 状态变量和 onlyOwner 修饰器
    function guardedAction() public onlyOwner {
        // ...
    }
}

// 多重继承：声明顺序决定 C3 线性化
contract Pausable {
    bool public paused;
    modifier whenNotPaused() { require(!paused, "Paused"); _; }
}

contract MultiChild is Ownable, Pausable {
    constructor() Ownable() {} // 显式调用直接父合约的构造函数

    function guardedPausableAction() external onlyOwner whenNotPaused {
        // 两个 modifier 都通过才执行
    }
}
```

> **继承的实际场景**：OpenZeppelin 的 ERC20 就是从 `Context → ERC20 → ERC20Burnable → ERC20Permit` 层层继承。每一层添加一个维度的功能——上下文、通证核心、销毁、许可——组合出功能丰富的代币合约，同时保持每个合约文件职责单一。

#### 3.2 virtual / override：菱形继承的解决方案

```solidity
contract Base {
    // virtual: 声明此函数可被子合约重写
    function greet() public pure virtual returns (string memory) {
        return "Base";
    }
}

contract A is Base {
    function greet() public pure virtual override returns (string memory) {
        return "A";
    }
}

contract B is Base {
    function greet() public pure virtual override returns (string memory) {
        return "B";
    }
}

// 菱形继承：D → A, B → Base
contract D is A, B {
    // 必须显式 override 所有冲突的父合约
    function greet() public pure override(A, B) returns (string memory) {
        // 可以调用特定父合约的实现
        return super.greet();  // 按 C3 线性化顺序调用：B.greet() → 返回 "B"
    }
}
```

#### 3.3 接口与抽象合约

接口是 Solidity 实现**合约间互操作性**的基石。任何遵循 IERC20 接口的合约都能被 Uniswap 等协议调用——这就是可组合性（composability）。

```solidity
// 接口：完全抽象的契约。不能有实现、状态变量、构造函数
interface IERC20 {
    // 接口中的函数自动是 external
    function transfer(address to, uint256 amount) external returns (bool);
    function balanceOf(address account) external view returns (uint256);
    function totalSupply() external view returns (uint256);

    // 接口可以声明事件
    event Transfer(address indexed from, address indexed to, uint256 amount);
}

// 抽象合约：可以有部分实现、状态变量、构造函数
abstract contract RewardsVault {
    uint256 public rewardRate;
    mapping(address => uint256) public rewards;

    constructor(uint256 _rate) { rewardRate = _rate; }

    // 声明未实现的虚函数——子合约必须实现
    function calculateReward(address user)
        public view virtual returns (uint256);

    // 有实现的方法——使用到未实现的方法
    function claimReward() external {
        uint256 amount = calculateReward(msg.sender);
        require(amount > 0, "No rewards");
        rewards[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
}
```

> **接口 vs 抽象合约的选择**：接口用于定义跨项目的标准（ERC20、ERC721），抽象合约用于同一项目内共享代码。接口不能有任何实现，因此更安全（无实现即无可利用的漏洞），但灵活性低。

### 4. 库（Library）

Library 是 Solidity 中**无状态、不可销毁**的可复用代码单元。与合约不同，Library 不能有 storage 变量、不能接收 ETH、不能继承或被继承。

```solidity
library MathLib {
    // internal: 代码被嵌入调用合约（不产生外部调用，省 Gas）
    function max(uint256 a, uint256 b) internal pure returns (uint256) {
        return a > b ? a : b;
    }

    function min(uint256 a, uint256 b) internal pure returns (uint256) {
        return a < b ? a : b;
    }

    // public: 可以被外部调用（会部署为独立合约，需 link）
    function sqrt(uint256 y) public pure returns (uint256 z) {
        if (y > 3) {
            z = y;
            uint256 x = y / 2 + 1;
            while (x < z) {
                z = x;
                x = (y / x + x) / 2;
            }
        } else if (y != 0) {
            z = 1;
        }
    }
}

// using-for 语法糖：将 library 函数作为类型的方法
contract Calculator {
    using MathLib for uint256;
    // 现在 uint256 类型有了 max/min/sqrt 方法

    function compare(uint256 x, uint256 y) public pure returns (uint256) {
        return x.max(y);  // 等价于 MathLib.max(x, y)
    }

    function calcSqrt(uint256 n) public pure returns (uint256) {
        return n.sqrt();  // 等价于 MathLib.sqrt(n)
    }
}
```

> **internal vs public library 的关键区别**：`internal` 函数在编译时嵌入到调用合约的字节码中（类似 C 的 `static inline`），不产生 DELEGATECALL。`public` 函数则需要 Library 被独立部署到链上，调用合约通过 DELEGATECALL 使用 Library 代码。一般优先使用 internal。

> **常见库实战**：OpenZeppelin 的 `Address` 库（安全的 address 操作）、`SafeERC20`（安全的 ERC20 调用，处理不返回 bool 的代币）、`Math`（溢出安全的数学计算）。在项目中优先使用审计过的库，不要重复造轮子。

### 5. Yul 内联汇编

Yul 是 Solidity 的中间语言，可以直接在合约中以 `assembly { ... }` 块的形式嵌入。它提供对 EVM opcode 的近乎直接访问，绕过了编译器的安全检查。

#### 5.1 基础用法

```solidity
contract AssemblyDemo {
    // 例 1：绕过数组边界检查的求和
    function sum(uint256[] memory arr) public pure returns (uint256 result) {
        assembly {
            let len := mload(arr)           // memory 布局：前 32 字节 = 数组长度
            let data := add(arr, 0x20)      // 跳过长度字段，数据从 +0x20 开始
            result := 0
            for { let i := 0 } lt(i, len) { i := add(i, 1) } {
                // 每个 uint256 占 32 字节
                result := add(result, mload(add(data, mul(i, 0x20))))
            }
        }
    }

    // 例 2：直接读写 storage slot
    function readSlot(uint256 slot) public view returns (bytes32 value) {
        assembly { value := sload(slot) }
    }

    function writeSlot(uint256 slot, bytes32 value) public {
        assembly { sstore(slot, value) }
    }

    // 例 3：获取 msg.sender（更便宜的实现）
    function cheapSender() public view returns (address sender) {
        assembly { sender := caller() }
    }
}
```

#### 5.2 何时需要汇编？—— 决策树

```mermaid
graph TD
    START["Need Optimization?"] --> Q1["Can Solidity Compiler<br/>Handle It Optimally?"]
    Q1 -->|"Yes"| NO["❌ No Assembly Needed<br/>Write clean Solidity"]
    Q1 -->|"No / Unknown"| Q2["Is the Bottleneck<br/>Gas or Precision?"]

    Q2 -->|"Gas"| Q3["Need to Bypass<br/>Bounds Checks?"]
    Q3 -->|"Yes"| ASM1["✅ Use assembly<br/>e.g. unchecked loop"]
    Q3 -->|"No"| Q4["Need Raw Memory<br/>Operations?"]
    Q4 -->|"Yes"| ASM2["✅ Use assembly<br/>e.g. string concat"]
    Q4 -->|"No"| Q5["Need Storage Slot<br/>Direct Access?"]
    Q5 -->|"Yes"| ASM3["✅ Use assembly<br/>e.g. proxy patterns"]

    Q2 -->|"Precision"| Q6["Need Fixed-Point<br/>or Overflow Aware?"]
    Q6 -->|"Yes"| ASM4["✅ Use assembly<br/>e.g. muldiv rounding"]

    Q5 -->|"No"| NO
    Q6 -->|"No"| NO

    style ASM1 fill:#f87171,color:#000
    style ASM2 fill:#f87171,color:#000
    style ASM3 fill:#f87171,color:#000
    style ASM4 fill:#f87171,color:#000
    style NO fill:#4ade80,color:#000
```

> 汇编不是银弹。大多数情况下 Solidity 编译器的优化已经足够好（尤其是开启 viaIR 时）。只有在确认为性能瓶颈且 Solidity 无法表达所需操作时，才引入汇编。并且——**汇编代码必须有充足的注释和 fuzzing 测试覆盖**。

### 6. Solidity 0.8 关键新特性

从 0.7 到 0.8 是一次破坏性更新，核心变化是引入默认溢出检查，替代了此前依赖 SafeMath 库的模式。

```solidity
contract V8Features {
    // 0.8.0: 默认溢出检查（SafeMath 内置化）
    function add(uint256 a, uint256 b) public pure returns (uint256) {
        return a + b; // 溢出 → revert with Panic(0x11)
    }

    // 需要回绕行为？用 unchecked 显式声明
    function uncheckedAdd(uint256 a, uint256 b) public pure returns (uint256) {
        unchecked { return a + b; }
    }
}

// 0.8.4: 自定义错误（Custom Errors）
// 比 require("message") 更省 Gas，因为错误签名是 4 字节选择器而非完整字符串
error InsufficientBalance(uint256 available, uint256 required);
error Unauthorized(address caller);

contract CustomErrors {
    mapping(address => uint256) public balances;

    function withdraw(uint256 amount) external {
        if (balances[msg.sender] < amount) {
            revert InsufficientBalance({
                available: balances[msg.sender],
                required: amount
            });
        }
        balances[msg.sender] -= amount;
        payable(msg.sender).transfer(amount);
    }
}

// 0.8.18: block.prevrandao（替代 block.difficulty，PoS 时代）
// 0.8.19: transient storage opcodes（TLOAD/TSTORE，EIP-1153）
// 0.8.20: PUSH0 opcode 支持（节省 calldata 编码 Gas）
// 0.8.24: MCOPY opcode（EIP-5656），高效 memory 拷贝
```

> **自定义错误 vs require 的 Gas 差异**：`require(cond, "long error message")` 将完整的错误字符串编码到 revert data 中，字符串越长 Gas 越高。自定义错误只编码 4 字节选择器 + ABI 编码的参数，在参数复杂时可能节省数千 Gas。

## 核心原理

### 6.1 Solidity 的编译管线

Solidity 源代码不是一步到位变成字节码的——它经过多阶段编译管线：

```mermaid
graph TD
    SOL[".sol Source"] --> PARSER["Parser"]
    PARSER --> AST["AST<br/>Abstract Syntax Tree"]
    AST --> TC["Type Checker"]
    TC --> TAST["Typed AST + Symbol Table"]
    TAST --> IR["IR Generator"]
    IR --> YUL["Yul IR<br/>viaIR=true path"]
    YUL --> OPT["Yul Optimizer<br/>expression simplification / constant propagation / dead code elimination"]
    OPT --> OPTYUL["Optimized Yul IR"]
    OPTYUL --> CODE["EVM Code Generator"]
    TAST --> CODE
    CODE --> BYTE["EVM Bytecode<br/>init code + deployed code"]

    style SOL fill:#4ade80,color:#000
    style BYTE fill:#fbbf24,color:#000
```

> 编译管线分为两条路径：传统路径从 AST 直接生成 EVM 字节码；viaIR 路径先将 AST 降级为 Yul IR，经过优化器后再生成字节码。viaIR 的优化更激进（跨越表达式边界，编译器无法在传统路径上做到），通常可节省 5-15% Gas。

### 6.2 函数选择器（Function Selector）

函数选择器是 EVM 路由调用到具体函数的唯一依据，也是 proxy 模式、fallback 机制的基础。

**计算规则**：

```
selector = bytes4(keccak256("functionName(paramType1,paramType2,...)"))
```

**关键细节**：

1. **函数签名使用规范类型名**（canonical type）：`uint256` 而非 `uint`，`int256` 而非 `int`，`address` 而非 `address payable`
2. **参数类型用逗号分隔，无空格**：`"transfer(address,uint256)"` 而非 `"transfer(address, uint256)"`
3. **只取 keccak256 的前 4 字节**：碰撞空间为 2^32（约 43 亿），生日悖论下 ~2^16 个函数就有 50% 碰撞概率
4. **Solidity 编译器拒绝编译有碰撞的合约**

```solidity
contract SelectorDemo {
    // 函数选择器 = bytes4(keccak256("transfer(address,uint256)"))
    // = 0xa9059cbb
    function transfer(address to, uint256 amount) external returns (bool) {
        // ...
    }

    // 手动验证选择器
    function getSelector() public pure returns (bytes4) {
        return bytes4(keccak256("transfer(address,uint256)"));
        // 返回: 0xa9059cbb
    }

    // 使用选择器进行低级调用
    function lowLevelCall(address target, address to, uint256 amount)
        public returns (bool)
    {
        (bool success, ) = target.call(
            abi.encodeWithSignature("transfer(address,uint256)", to, amount)
        );
        return success;
    }

    // 等价写法（使用 abi.encodeWithSelector）
    function lowLevelCallAlt(address target, address to, uint256 amount)
        public returns (bool)
    {
        (bool success, ) = target.call(
            abi.encodeWithSelector(0xa9059cbb, to, amount)
        );
        return success;
    }
}
```

```mermaid
sequenceDiagram
    participant TX as Transaction calldata
    participant EVM as EVM Dispatcher
    participant Jump as Jump Table
    participant Fn as Target Function

    TX->>EVM: calldata[0:4] = 0xa9059cbb
    EVM->>Jump: Look up selector
    Jump->>Jump: Match keccak256("transfer(address,uint256)")[0:4]
    Jump->>Fn: JUMP to transfer function
    Fn->>Fn: Decode calldata[4:] —— to (address), amount (uint256)
```

> 选择器碰撞是钻石代理（Diamond Proxy）和透明代理（Transparent Proxy）的核心设计挑战，将在代理模式篇详述。

### 6.3 ABI 编码规则

ABI（Application Binary Interface）定义了 Solidity 如何将函数参数编码为 calldata 字节序列。理解编码规则对调试低级调用和识别 calldata 攻击至关重要。

#### 静态类型 vs 动态类型

| 分类 | 类型 | 编码方式 |
|------|------|---------|
| **静态** | `uint<N>`, `int<N>`, `bool`, `address`, `bytes<N>`, `enum`, `tuple`（成员均为静态） | 值直接编码在 32 字节槽中 |
| **动态** | `bytes`, `string`, `uint[]`, `T[]`（T 任意）, `mapping` | 先在静态区放一个偏移量（offset），实际数据在尾部 |

#### 编码实例

以函数 `foo(uint256, bytes, address)` 为例，调用 `foo(42, "hello", 0xAb...cb2)`：

```
静态区：
  [0x00] 000000000000000000000000000000000000000000000000000000000000002a  (42)
  [0x20] 0000000000000000000000000000000000000000000000000000000000000060  (→ 指向 bytes 数据的位置)
  [0x40] 000000000000000000000000ab8483f64d9c6d1ecf9b849ae677dd3315835cb2  (address)

动态区（从 offset 0x60 开始，即第 96 字节）：
  [0x60] 0000000000000000000000000000000000000000000000000000000000000005  (bytes 长度 = 5)
  [0x80] 68656c6c6f000000000000000000000000000000000000000000000000000000  ("hello" 右填充到 32 字节)
```

> **编码规则总结**：静态参数直接占一个 32 字节槽；动态参数在静态区只占一个槽（存放数据起始位置的偏移量），实际数据放在所有静态参数之后。对于嵌套动态类型（如 `uint[][]`），每一层都遵循此规则递归。

#### `abi.encode` 系列对比

```solidity
contract EncodeDemo {
    function encodeVariants() public pure returns (bytes memory, bytes memory, bytes memory) {
        // abi.encode: 完整 ABI 编码（32 字节对齐填充，不压缩）
        bytes memory encoded = abi.encode(uint8(1), uint8(2));
        // 输出：两个 uint256（各 32 字节，右填充 0），共 64 字节

        // abi.encodePacked: 紧凑编码（不做填充，节省空间）
        bytes memory packed = abi.encodePacked(uint8(1), uint8(2));
        // 输出：0x0102（每个 uint8 仅占 1 字节），共 2 字节

        // abi.encodeWithSelector: 编码函数调用（选择器 + 参数）
        bytes memory withSel = abi.encodeWithSelector(
            bytes4(keccak256("transfer(address,uint256)")),
            0xAb84...cb2,
            100
        );
        // 输出：0xa9059cbb + address(32 字节) + 100(32 字节)，共 68 字节

        return (encoded, packed, withSel);
    }
}
```

> ⚠️ **`abi.encodePacked` 的碰撞风险**：紧凑编码时 `abi.encodePacked("ab", "c")` 和 `abi.encodePacked("a", "bc")` 输出相同。不要用 `abi.encodePacked` 做哈希的前镜像——始终用 `abi.encode`。

### 6.4 C3 线性化与继承链中的构造函数

Solidity 使用 **C3 线性化算法**（与 Python 相同）确定继承链中的方法解析顺序（MRO）和 storage slot 分配顺序。

**C3 线性化规则**：

1. 子类在父类之前
2. 声明顺序保持（`contract D is B, C` 中 B 在 C 之前）
3. 每个基类只出现一次

**菱形继承示例**：

```mermaid
graph TD
    A["Base<br/>slot 0"] --> B["Contract B<br/>slot 1"]
    A --> C["Contract C<br/>slot 1"]
    B --> D["Contract D<br/>slot 2"]
    C --> D

    D -->|"C3 Linearization"| Order["D → B → C → A<br/>Most-derived → Most-base"]

    style A fill:#f87171,color:#000
    style D fill:#4ade80,color:#000
```

> 上图中，B 和 C 都尝试占据 slot 1。如果 B 在 slot 1 存了 `uint256`，C 在 slot 1 存了 `address`，那么 D 的 storage 布局就会发生槽位碰撞——这是代理升级中的经典漏洞。

**构造函数的执行顺序**：

```solidity
contract A { constructor() { /* 1. 先执行 */ } }
contract B is A { constructor() { /* 2. 然后执行 */ } }
contract C is A { constructor() { /* 2. 与 B 同层级 */ } }
contract D is B, C {
    constructor() B() C() {
        // 执行顺序: A → B → C → D
        // C3 线性化: D → B → C → A
        // 构造：从最基类到最派生（C3 的逆序）
    }
}
```

> **记忆口诀**：构造函数从基类到派生类（A → B → C → D），C3 线性化从派生类到基类（D → B → C → A）。两者互为逆序。

### 6.5 事件日志的底层原理

事件（Event）是 Solidity 向链下世界传递信息的唯一原生机制。它在 EVM 层面通过 `LOG0` ~ `LOG4` 系列 opcode 实现。

#### LOG opcode 与 Topic/Data 结构

| Opcode | Topic 数量 | 用途 |
|--------|-----------|------|
| `LOG0` | 0 | 纯 data，无 topic |
| `LOG1` | 1 | 1 个 topic（通常是事件签名哈希） |
| `LOG2` | 2 | 2 个 topic（事件签名 + 1 个 indexed 参数） |
| `LOG3` | 3 | 3 个 topic（事件签名 + 2 个 indexed 参数） |
| `LOG4` | 4 | 最多 4 个 topic（事件签名 + 3 个 indexed 参数） |

每条日志记录包含：

- **最多 4 个 topic**（每个 32 字节）：`topic[0]` 固定为 `keccak256(eventSignature)`。`topic[1..3]` 存储 `indexed` 修饰的参数。
- **data**（变长字节）：存储所有**非 indexed** 参数的 ABI 编码。

```solidity
contract EventDemo {
    // 事件声明
    event Transfer(
        address indexed from,    // indexed → 存入 topic[1]
        address indexed to,      // indexed → 存入 topic[2]
        uint256 amount           // 非 indexed → 存入 data
    );

    event ComplexLog(
        address indexed user,    // topic[1]
        uint256 indexed id,      // topic[2]
        uint256 indexed timestamp, // topic[3]
        string description,      // data
        uint256[] values         // data
    );

    function emitExample() public {
        emit Transfer(msg.sender, address(0xdead), 100 ether);
        // LOG3:
        //   topic[0] = keccak256("Transfer(address,address,uint256)")
        //   topic[1] = msg.sender (left-padded to 32 bytes)
        //   topic[2] = 0xdead (left-padded to 32 bytes)
        //   data     = abi.encode(100 ether)
    }
}
```

#### indexed 参数的限制与权衡

```solidity
// ✅ 可以 indexed 的类型（值类型）
event Good(
    address indexed addr,       // 左填充到 32 字节
    uint256 indexed value,      // 直接使用
    bool indexed flag,          // 左填充到 32 字节
    bytes32 indexed hash        // 直接使用
);

// ❌ 不可以 indexed 的类型（引用类型/动态类型）
// event Bad(string indexed str);        // ❌ 编译错误
// event Bad(bytes indexed dynamic);     // ❌ 编译错误
// event Bad(uint[] indexed arr);        // ❌ 编译错误

// ✅ 哈希后再 indexed 的变通方案
event StringIndexed(bytes32 indexed strHash, string str);

function emitString(string memory s) public {
    emit StringIndexed(keccak256(bytes(s)), s);
}
```

> **indexed 的限制原因**：topic 是固定 32 字节的哈希表键，动态类型无法被哈希索引。`string`、`bytes` 和数组都超过 32 字节且长度不固定，因此不能直接放在 topic 中。变通方案是将 keccak256 哈希放入 indexed，原始数据放入 data。

> **事件 vs storage 的成本**：写一个 storage 变量（SSTORE）至少 5000 gas；emit 一个事件（LOG）约 375（基础） + 375/topic + 8/byte data。事件比 storage 便宜约一个数量级。这也是为什么"事件溯源"（event sourcing）在某些架构中被用作低成本审计方案。

### 6.6 错误处理：require、revert、assert

Solidity 有三种错误处理机制，它们的底层行为、Gas 消耗和适用场景各不相同。

| 机制 | 触发条件 | Revert Data | Gas 消耗 | 剩余 Gas | 使用场景 |
|------|---------|-------------|---------|----------|---------|
| `require(cond, msg)` | 条件为 false | 返回错误消息 | 消耗已使用的 Gas，剩余 Gas 退还 | ✅ 退还 | **输入验证**、**访问控制**、外部条件检查 |
| `revert CustomError()` | 显式调用 | ABI 编码的错误 | 同上 | ✅ 退还 | 复杂的条件分支错误（0.8.4+ 推荐） |
| `revert("msg")` | 显式调用 | 错误字符串 | 同上 | ✅ 退还 | 旧式自定义错误（不推荐，Gas 高于 custom error） |
| `assert(cond)` | 条件为 false | Panic(uint256)（无消息） | **消耗所有剩余 Gas** | ❌ 不退还 | **内部不变式检查**（永远不应当失败） |

#### 实战对比

```solidity
contract ErrorHandling {
    mapping(address => uint256) public balances;

    // ❌ 错误 1：将输入验证用 assert
    function badTransfer(address to, uint256 amount) public {
        // assert 用于输入验证是错误的——失败时烧掉所有剩余 Gas！
        // assert(balances[msg.sender] >= amount);
        // 正确做法：
        require(balances[msg.sender] >= amount, "Insufficient balance");
        balances[msg.sender] -= amount;
        balances[to] += amount;
    }

    // ✅ require: 输入验证和访问控制
    function withdraw(uint256 amount) public {
        require(amount > 0, "Amount must be positive");
        require(balances[msg.sender] >= amount, "Insufficient balance");
        balances[msg.sender] -= amount;
        payable(msg.sender).transfer(amount);
    }

    // ✅ revert + 自定义错误：复杂分支（0.8.4+）
    error Unauthorized(address caller);
    error InsufficientBalance(uint256 available, uint256 required);

    function withdrawV2(uint256 amount) public {
        if (msg.sender != owner) revert Unauthorized(msg.sender);
        if (balances[msg.sender] < amount) {
            revert InsufficientBalance(balances[msg.sender], amount);
        }
        balances[msg.sender] -= amount;
        payable(msg.sender).transfer(amount);
    }

    // ✅ assert: 内部不变式检查（永远不应该失败）
    function _addToBalance(address user, uint256 amount) internal {
        uint256 oldBalance = balances[user];
        balances[user] += amount;
        // 数学上 amount >= 0，所以新余额一定 >= 旧余额
        assert(balances[user] >= oldBalance);
    }
}
```

#### Gas 消耗深度解析

```solidity
// 自定义错误比 require string 省 Gas 的原因：
//
// require("Transfer failed"):
//   revert data = 0x08c379a0 (Error(string) selector)
//               + abi.encode("Transfer failed")
//               = 4 + 32 + 32 + 15 字节的 "Transfer failed" 数据
//               ≈ 83 字节
//
// revert InsufficientBalance(100, 200):
//   revert data = 0x8aed3f12 (InsufficientBalance selector, 4 bytes)
//               + abi.encode(100, 200)
//               = 4 + 32 + 32
//               = 68 字节
//
// 差异：15 字节 vs 0 字节的额外字符串开销
// 当错误消息为长字符串时差距更大
```

```mermaid
graph TD
    START["Error Detected"] --> Q1["Is this an Input Validation<br/>or Access Control?"]
    Q1 -->|"Yes"| RQ["require or revert CustomError"]
    Q1 -->|"No"| Q2["Is this an Internal Invariant<br/>that MUST Always Hold?"]
    Q2 -->|"Yes"| AS["assert"]
    Q2 -->|"No"| Q3["Complex Branching Logic?"]
    Q3 -->|"Yes"| RV["revert CustomError"]
    Q3 -->|"No"| RQ2["require"]

    style RQ fill:#4ade80,color:#000
    style RV fill:#4ade80,color:#000
    style AS fill:#fbbf24,color:#000
    style RQ2 fill:#4ade80,color:#000
```

> **实用建议**：在 0.8.4+ 项目中，优先使用 `revert CustomError()` 替代 `require("message")`。仅当需要简单的单行输入验证时用 `require`。`assert` 仅用于数学不变式和内部一致性保证——这些条件失败意味着合约有 bug，消耗所有 Gas 是合理的（你应该在测试中捕获这些问题，而非主网）。

## 面试痛点与核心逻辑

### Q1: `memory` 和 `storage` 的本质区别？（Gas 视角）

**核心逻辑**：memory 按字节分配且函数结束后释放，MSTORE/MLOAD 仅 3 gas，但内存扩展成本（超过 724 字节后）二次方增长。storage 是持久化键值对，SSTORE 写入成本极高（零→非零 = 20k gas，非零→非零 = 5k gas，非零→零 = 5k gas + 15k 退款上限）。函数参数默认 memory（external 优先 calldata），状态变量默认 storage。关键点是引用类型赋值时：`storage ref = stateVar` 是别名（修改 ref 即修改原变量），`memory copy = stateVar` 是完全拷贝（成本高但安全）。

### Q2: `delegatecall` 的安全约束有哪些？

**核心逻辑**：(1) Storage 布局必须完全一致——两个合约的 slot 0/1/2 对应的变量类型必须相同，否则发生槽位碰撞（这是升级代理最常见的安全问题）；(2) `delegatecall` 不改变 `msg.sender` 和 `msg.value`，这是特性也是钓鱼攻击的入口；(3) 被调合约可以 `selfdestruct` 导致调用合约被销毁；(4) 每次 `delegatecall` 有 63/64 的嵌套 gas 限制——被调合约最多使用 63/64 的剩余 gas。

### Q3: Solidity 的函数选择器碰撞风险？

**核心逻辑**：函数选择器是 `bytes4(keccak256("transfer(address,uint256)"))`，仅 4 字节。2^32 的空间看似大，但生日悖论下约 2^16 个函数就有 50% 碰撞概率。OpenZeppelin 的 transparent proxy 通过 admin 合约隔离选择器空间；UUPS 将升级函数放在 implementation 中需更谨慎；Diamond 标准通过显式管理选择器映射解决。

### Q4: `transfer()` vs `send()` vs `call{value:}()`？

**核心逻辑**：`transfer()` 固定转发 2300 gas（仅够发一个 event），失败时 revert。`send()` 同样 2300 gas 但返回 bool 不 revert。`call{value:}()` 无 gas 限制且最灵活，是 0.8+ 唯二推荐的方式。2300 gas 的历史原因：防止重入攻击——攻击者的 fallback 函数需要足够 gas 执行恶意逻辑。但 EIP-1884 增加 SLOAD 成本后，2300 gas 在很多场景已不工作。当前最佳实践：使用 `call{value:}` + 重入锁（nonReentrant 修饰器）。

### Q5: `immutable` vs `constant` 的区别？

**核心逻辑**：`constant` 在编译期替换为字面量（不占 storage slot），值必须是编译时可计算的常量表达式。`immutable` 在构造阶段写入合约的部署字节码（也不占 storage slot），可以接受构造函数参数，读取成本与 constant 相同（直接从代码区读取而非 SLOAD）。适合部署时才能确定的配置值（如 factory 地址）。

### Q6: 为什么 mapping 不能遍历，内部如何存储？

**核心逻辑**：mapping 在 EVM 存储层并非独立的数据结构，而是一个键值对的地址计算规则：`keccak256(abi.encode(key, mappingSlot))`。所有值散列在 2^256 的存储空间中，EVM 不追踪"哪些槽已被使用"。需要遍历则自行维护键数组（`address[] public users`，在 push/pop 时同步维护），Gas 成本由开发者承担。

### Q7: `view` 函数真的一分 Gas 都不花吗？

**核心逻辑**：`view` 函数在 `eth_call`（不生成交易的只读调用）中确实不消耗 Gas——节点本地执行不产生链上交易。但如果在交易中通过 `call` 或 `staticcall` 调用（即使是 view），会产生 Gas 消耗（主要是 CALL 的固定开销 + SLOAD 开销）。此外，view 函数在 `eth_estimateGas` 时也会被计入 Gas 估算——如果 view 函数逻辑复杂可能影响 Gas 估算准确性。

## 参考资料

- [Solidity Documentation](https://docs.soliditylang.org/) — Solidity 官方文档，语言完整参考，所有特性的权威描述
- [Solidity by Example](https://solidity-by-example.org/) — 通过实例学习 Solidity，涵盖常用模式与陷阱
- [Ethereum Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/) — Consensys 智能合约安全最佳实践
- [EIP-1967: Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967) — 代理合约标准存储槽位规范
- [SWC Registry](https://swcregistry.io/) — 智能合约弱点分类与案例库
- [Solidity 0.8 Breaking Changes](https://docs.soliditylang.org/en/v0.8.28/080-breaking-changes.html) — Solidity 0.8 破坏性变更（默认 checked 算术）
- [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) — 最广泛使用的 Solidity 合约库，标准实现参考
- [EIP-1153: Transient Storage](https://eips.ethereum.org/EIPS/eip-1153) — 瞬态存储 opcode（TLOAD/TSTORE），单次交易内的临时存储
- [EVM Opcodes Reference](https://www.evm.codes/) — EVM 所有 opcode 的 Gas 消耗、栈行为、交互式参考
