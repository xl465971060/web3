# 常见漏洞全解

## 技术背景

智能合约安全是整个 Web3 行业最关键的课题。与传统软件不同，智能合约漏洞的后果是**直接的金钱损失**——不是数据泄露，不是服务中断，而是资金被直接转走且无法追回。

从 2016 年 The DAO（$60M）到 2022 年 Ronin Bridge（$624M），再到 2025 年 Bybit（$1.4B），安全漏洞造成的总损失已超过 $100B。理解这些漏洞的根因和防御方式，是每个 Solidity 开发者的必修课。

本文覆盖六大类最常见漏洞：重入攻击、整数溢出、闪电贷攻击、MEV、前端攻击、访问控制缺陷。

## 解决的痛点

| 痛点 | 后果 | 防御 |
|------|------|------|
| 状态更新顺序错误 | 重入攻击导致资金被盗 | CEI 模式 + ReentrancyGuard |
| 算术溢出/下溢 | 余额计算错误 | Solidity 0.8+ 内置检查 |
| 价格预言机可操控 | 闪电贷价格操纵 | TWAP 价格 + 多重预言机 |
| 交易排序可预测 | MEV 夹子攻击 | 滑点保护 + 私有 mempool |
| 前端注入 | 用户签名恶意交易 | 域名安全 + 内容完整性 |

## 漏洞详解与 Demo

### 1. 重入攻击（Reentrancy）

**原理**：攻击合约在 `receive()` 中回调目标合约，在状态更新前重复取款。

```solidity
// ❌ 有漏洞的合约
contract VulnerableVault {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() external {
        uint256 balance = balances[msg.sender];
        require(balance > 0, "No balance");

        // ❌ 先转账，后更新状态
        (bool success, ) = msg.sender.call{value: balance}("");
        require(success, "Transfer failed");

        balances[msg.sender] = 0; // 晚于外部调用
    }
}

// 🎯 攻击合约
contract Attacker {
    VulnerableVault public vault;

    constructor(VulnerableVault _vault) {
        vault = _vault;
    }

    function attack() external payable {
        vault.deposit{value: 1 ether}();
        vault.withdraw();
    }

    receive() external payable {
        if (address(vault).balance >= 1 ether) {
            vault.withdraw(); // 重入！
        }
    }
}
```

```solidity
// ✅ 安全的合约 — 方案 1: CEI (Checks-Effects-Interactions)
contract SecureVault {
    mapping(address => uint256) public balances;

    function deposit() external payable {
        balances[msg.sender] += msg.value;
    }

    function withdraw() external {
        // 1. Checks
        uint256 balance = balances[msg.sender];
        require(balance > 0, "No balance");

        // 2. Effects（先更新状态）
        balances[msg.sender] = 0;

        // 3. Interactions（再调用外部合约）
        (bool success, ) = msg.sender.call{value: balance}("");
        require(success, "Transfer failed");
    }
}

// ✅ 方案 2: ReentrancyGuard
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract SecureVaultV2 is ReentrancyGuard {
    mapping(address => uint256) public balances;

    function withdraw() external nonReentrant {
        uint256 balance = balances[msg.sender];
        require(balance > 0);
        balances[msg.sender] = 0;
        (bool success, ) = msg.sender.call{value: balance}("");
        require(success);
    }
}
```

### 2. 整数溢出 / 下溢

```solidity
// Solidity < 0.8 需要 SafeMath
// Solidity >= 0.8 内置溢出检查

contract OverflowDemo {
    // ✅ Solidity 0.8+ 自动检查，溢出会 revert
    function safeAdd(uint256 a, uint256 b) public pure returns (uint256) {
        return a + b; // 溢出自动 revert（Panic 0x11）
    }

    // ⚠️ 如果必须允许溢出（如 tick 计算），用 unchecked
    function uncheckedAdd(uint256 a, uint256 b) public pure returns (uint256) {
        unchecked { return a + b; } // 溢出不回退，结果环绕
    }

    // ❌ 常见陷阱：铸造时的溢出
    function batchMint(address[] calldata recipients, uint256 amount) external {
        // ❌ amount * recipients.length 可能溢出
        for (uint256 i = 0; i < recipients.length; i++) {
            _mint(recipients[i], amount);
        }
        // ✅ 应先检查 totalAmount = amount * recipients.length 是否溢出
    }
}
```

### 3. 闪电贷攻击

闪电贷本身中性，但攻击者可借巨量资金操纵价格预言机。

```solidity
// ❌ 有漏洞的 AMM（用即时现货价）
contract VulnerableAMM {
    IERC20 public token0;
    IERC20 public token1;
    uint256 public reserve0;
    uint256 public reserve1;

    function getPrice() public view returns (uint256) {
        // ❌ 瞬时价格，极易被闪电贷操纵
        return reserve1 * 1e18 / reserve0;
    }

    function swap(uint256 amountIn) external {
        uint256 price = getPrice(); // 被操纵的价格
        uint256 amountOut = amountIn * price / 1e18;
        // ...
    }
}
```

```solidity
// ✅ 用 TWAP (Time-Weighted Average Price) 防御
import "@uniswap/v2-periphery/contracts/libraries/UniswapV2OracleLibrary.sol";

contract SecureAMM {
    using UniswapV2OracleLibrary for address;

    function getTWAP(
        address pair,
        uint256 period // e.g., 30 minutes
    ) public view returns (uint256) {
        // TWAP 需要至少两个时间点的观测值
        // 闪电贷无法在单个交易中操纵 30 分钟的历史价格
        (uint256 price0Cumulative,, uint32 blockTimestamp) =
            UniswapV2OracleLibrary.currentCumulativePrices(pair);

        uint256 timeElapsed = blockTimestamp - lastBlockTimestamp;
        return (price0Cumulative - lastPrice0Cumulative) / timeElapsed;
    }
}
```

### 4. MEV — 三明治攻击

```solidity
// 用户预期以 3000 USDC/ETH 买入
// tx: swap 10 ETH → ~30000 USDC

// 攻击者发现此交易在 mempool 中，构造三明治：
// 1. Front-run: 攻击者先买入 ETH，推高价格到 3100
// 2. Victim:   用户以 3100 价格买入（多付了 1000 USDC）
// 3. Back-run:  攻击者卖出 ETH，价格回落并赚取差价
```

```solidity
// ✅ 防御策略 1: 滑点保护
contract SecureSwap {
    function swapWithSlippage(
        uint256 amountIn,
        uint256 minAmountOut, // 最小可接受输出
        uint256 deadline
    ) external {
        require(block.timestamp <= deadline, "Expired");

        uint256 amountOut = _calculateSwap(amountIn);
        require(amountOut >= minAmountOut, "Slippage too high");

        _executeSwap(amountIn, amountOut);
    }
}

// ✅ 防御策略 2: Flashbots / MEV-Boost（发送到私有 mempool）
// 通过 Flashbots RPC 直接发送 bundle 给矿工，跳过公共 mempool
```

### 5. 前端攻击

```typescript
// ❌ 前端漏洞场景

// 1. DNS 劫持 / 域名仿冒
// uniswap.org vs uniswap.com vs unıswap.org (同形异义字攻击)

// 2. 恶意合约地址注入
// 攻击者在 HTML 中替换合约地址
const MALICIOUS_CONTRACT = '0x...攻击者地址' // 被注入

// 3. JSON-RPC 中间人攻击
// 修改 RPC 返回的合约调用结果

// ✅ 防御
// 1. ENS + IPFS 部署（immutable + content-addressed）
// 2. 合约地址硬编码 + 构建时校验
// 3. 验证交易内容：在硬件钱包/手机端确认具体金额和接收地址
```

### 6. 访问控制缺陷

```solidity
// ❌ 常见访问控制漏洞

// 1. tx.origin 钓鱼
contract VulnerableWallet {
    address public owner;

    constructor() { owner = msg.sender; }

    function transfer(address to, uint256 amount) external {
        // ❌ tx.origin 永远是原始调用者，即使通过中间合约调用
        require(tx.origin == owner, "Not owner");
        payable(to).transfer(amount);
    }
}

// 攻击：用户被诱导调用恶意合约 → 恶意合约调用 VulnerableWallet
// → tx.origin 是用户 → 通过检查 → 资金被盗

// ✅ 用 msg.sender 代替
require(msg.sender == owner, "Not owner");

// 2. 缺少 onlyOwner 的函数
function setFee(uint256 _fee) external {
    // ❌ 任何人都能调用！
    fee = _fee;
}

// 3. 初始化函数可被多次调用
function initialize(address _owner) external {
    // ❌ 没有检查是否已初始化
    owner = _owner;
}

// ✅ OZ Initializable 的 initializer modifier
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";

function initialize(address _owner) external initializer {
    owner = _owner;
}
```

### 7. 闪电贷 + 重入组合

```solidity
// 真实攻击：Euler Finance ($200M, 2023)
// 漏洞：donateToReserves 没有进行健康检查
// 攻击链：闪电贷借 → 存 → 借（利用错误价格） → 清算自己 → 获利

// 防御原则：
// 1. 每次状态变更后必须检查不变量
// 2. 关键操作后执行健康因子检查
// 3. 使用 CEI 模式
function borrow(uint256 amount) external {
    // ... borrow logic ...

    // ✅ 借出后立即检查账户健康度
    require(
        getAccountHealth(msg.sender) >= MIN_HEALTH_FACTOR,
        "Unhealthy position"
    );
}
```

## 核心原理

### 智能合约漏洞的本质：信任边界被打破

智能合约漏洞与传统软件漏洞的根本区别在于：**代码即法律，漏洞不可修补**。一旦合约部署到链上，即使是 $1B TVL 的协议也无法热修复一个逻辑错误。

从攻击面来看，合约漏洞可以归为三个维度：

1. **状态管理缺陷**（Reentrancy、整数溢出）：EVM 的状态更新不是原子的，跨合约调用时状态可能不一致。
2. **经济模型缺陷**（闪电贷攻击、价格操纵）：攻击者可以在单笔交易中借入巨额资金，扭曲经济假设。
3. **权限控制缺陷**（`tx.origin` 误用、未检查的 `delegatecall`）：信任边界不清晰，未预期的调用者可以执行特权操作。

```mermaid
graph TD
    subgraph "攻击面三层模型"
        L1["🔴 状态层: Reentrancy / 溢出 / 未初始化"]
        L2["🟠 经济层: 闪电贷 / 价格操纵 / 清算套利"]
        L3["🟡 权限层: tx.origin / delegatecall / 签名重放"]
    end

    L1 -->|利用| EVM[EVM 执行模型]
    L2 -->|利用| DEFI[DeFi 可组合性]
    L3 -->|利用| AUTH[权限模型缺陷]

    EVM --> ATTACK[💰 攻击成功]
    DEFI --> ATTACK
    AUTH --> ATTACK

    style L1 fill:#f87171,color:#000
    style L2 fill:#fb923c,color:#000
    style L3 fill:#fbbf24,color:#000
    style ATTACK fill:#ef4444,color:#fff
```

### Reentrancy 攻击的精确机制

Reentrancy 的核心在于 EVM 的**同步执行模型**：`CALL` 操作码将控制权转移给被调用方，直到被调用方执行完毕（或 revert）才返回。如果被调用方在回调中再次进入原合约，而原合约的状态尚未更新，就形成了重入。

```solidity
// 漏洞模式
function withdraw() external {
    uint256 amount = balances[msg.sender];
    (bool ok, ) = msg.sender.call{value: amount}("");  // ← 控制权转移
    require(ok);
    balances[msg.sender] = 0;  // ← 状态更新太晚！
}
```

关键洞察：**EVM 的 `CALL` 不是"发送消息后继续"，而是"暂停当前执行，跳转到目标，完成后返回"**。这个同步语义是 Reentrancy 存在的根本原因。

### Checks-Effects-Interactions 模式

防御的数学本质是 **Lamport 的 happens-before 关系**：确保状态更新在先（Effects），外部调用在后（Interactions），让重入调用看到的总是已更新的状态。

## 面试核心

### Q1: Reentrancy 的三种类型？
1. **Single-function Reentrancy**：攻击者在同一函数中重入（经典 withdraw 攻击）
2. **Cross-function Reentrancy**：利用两个共享状态的函数（如 withdraw + transfer）
3. **Cross-contract Reentrancy**：利用多个合约的共享状态

### Q2: CEI 模式是什么？
**C**hecks → **E**ffects → **I**nteractions：
1. Checks：验证所有前置条件（余额、权限、时间锁）
2. Effects：更新合约状态（余额、标志位）
3. Interactions：调用外部合约（转账、调用其他合约）

这个顺序确保即使外部调用被攻击者利用，合约状态已经更新，重入不会再造成危害。

### Q3: 闪电贷攻击的本质是什么？
闪电贷不是漏洞，而是**放大了已存在的漏洞**。攻击的本质是：
- 利用无抵押借到的巨量资金
- 在单个交易中操纵价格预言机
- 利用协议间的价格不一致套利

防御核心：**不要依赖瞬时现货价**，使用 TWAP 或 Chainlink 等去中心化预言机。

### Q4: 如何发现一个合约的潜在漏洞？
1. **Slither**：静态分析，扫描常见漏洞模式
2. **Mythril**：符号执行，发现复杂攻击路径
3. **手动审计**：逐行审查，验证 CEI 模式、访问控制、算术安全
4. **Fuzzing**：随机输入测试边界情况
5. **形式化验证**：数学证明关键不变量

### Q5: `tx.origin` 和 `msg.sender` 的区别？
- `msg.sender`：当前直接调用者（可能是合约或 EOA）
- `tx.origin`：整个交易链的发起者（永远是 EOA）
- 永远不要用 `tx.origin` 做权限检查，因为中间合约会让 `tx.origin` 不等于调用者

## 参考资料

- [SWC Registry (Smart Contract Weakness Classification)](https://swcregistry.io/) — 智能合约弱点分类注册表
- [DeFi Hacks 数据库 (Rekt)](https://rekt.news/) — DeFi 安全事件复盘与统计
- [OpenZeppelin 安全最佳实践](https://docs.openzeppelin.com/contracts/security) — OpenZeppelin 安全开发指南
- [EIP-3156: Flash Loans](https://eips.ethereum.org/EIPS/eip-3156) — 闪电贷标准接口规范
- [Consensys Smart Contract Security](https://consensys.io/smart-contract-best-practices) — Consensys 智能合约安全最佳实践
- [Solcurity: Solidity 安全标准](https://github.com/transmissions11/solcurity) — Solidity 代码安全标准检查清单
