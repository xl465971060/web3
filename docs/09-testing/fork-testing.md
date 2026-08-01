# 分叉主网测试

## 技术背景

单元测试用 Mock 数据，但 Mock 无法模拟真实链上的复杂状态——比如 Uniswap V3 池子里有真实的流动性，Compound 里有真实的借贷头寸。在 Mock 环境测试通过的合约，部署到主网后可能因为与真实协议的交互而崩溃。

**分叉测试（Fork Testing）** 就是在本地 EVM 中「复制」主网的某个状态，让你可以在近乎真实的环境中测试。Foundry 和 Hardhat 都支持通过 RPC URL 分叉主网，本地区块链的状态与主网完全一致。

2021 年 Uniswap V3 Bug（因 Tick 计算错误导致流动性提供者损失）如果做了充分的分叉测试，完全可以在上线前被发现。

## 解决的痛点

| 痛点 | Mock 测试 | 分叉测试 |
|------|----------|---------|
| 协议交互 | Mock 数据不真实 | 真实主网状态 |
| 状态依赖 | 无法模拟复杂状态 | 完全复制主网 |
| Gas 估算 | 与主网差异大 | 完全一致 |
| 跨协议集成 | 需要 Mock N 个协议 | 真实状态，即开即用 |
| 生产环境一致性 | 预测性差 | 极高一致性（相同 EVM） |

## 模块与 Demo

### 1. Foundry 分叉测试

```solidity
// test/ForkTest.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Test, console} from "forge-std/Test.sol";
import {IERC20} from "forge-std/interfaces/IERC20.sol";
import {IUniswapV3Pool} from "../src/interfaces/IUniswapV3Pool.sol";
import {ISwapRouter} from "../src/interfaces/ISwapRouter.sol";

contract UniswapForkTest is Test {
    // 主网地址
    address constant WETH = 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2;
    address constant USDC = 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48;
    address constant USDC_WETH_POOL = 0x8ad599c3A0ff1De082011EFDDc58f1908eb6e6D8;
    address constant SWAP_ROUTER = 0xE592427A0AEce92De3Edee1F18E0157C05861564;

    IERC20 public weth;
    IERC20 public usdc;
    IUniswapV3Pool public pool;
    ISwapRouter public router;

    function setUp() public {
        weth = IERC20(WETH);
        usdc = IERC20(USDC);
        pool = IUniswapV3Pool(USDC_WETH_POOL);
        router = ISwapRouter(SWAP_ROUTER);
    }

    /// @notice 测试在主网环境中执行 Swap
    function test_SwapWETHForUSDC() public {
        // 给测试账户充值 WETH
        address user = address(0x1234);
        uint256 wethAmount = 10 ether;

        // 从 Binance 钱包获取 WETH（主网上有大额持有者）
        address binance = 0x28C6c06298d514Db089934071355E5743bf21d60;
        vm.prank(binance);
        weth.transfer(user, wethAmount);

        // 查询 Swap 之前的价格
        (uint160 sqrtPriceX96Before,,,,,,) = pool.slot0();

        // 执行 Swap
        vm.prank(user);
        weth.approve(address(router), wethAmount);

        vm.prank(user);
        uint256 amountOut = router.exactInputSingle(
            ISwapRouter.ExactInputSingleParams({
                tokenIn: WETH,
                tokenOut: USDC,
                fee: 3000, // 0.3%
                recipient: user,
                deadline: block.timestamp + 300,
                amountIn: wethAmount,
                amountOutMinimum: 0,
                sqrtPriceLimitX96: 0
            })
        );

        // 验证
        (uint160 sqrtPriceX96After,,,,,,) = pool.slot0();
        assertGt(amountOut, 0, "Should receive USDC");
        assertLt(sqrtPriceX96After, sqrtPriceX96Before, "Price should move");
        assertGt(usdc.balanceOf(user), 0, "User should have USDC");

        console.log("Received USDC:", amountOut / 1e6);
    }

    /// @notice 在分叉模式下测试闪电贷攻击场景
    function test_FlashLoanAttackScenario() public {
        // 模拟真实攻击者行为
        address attacker = address(0xBEEF);

        // 1. 从 Aave 借入大量 WETH（闪电贷）
        // 2. 用 WETH 砸盘 Uniswap 池
        // 3. 从另一个 DEX 低价买入
        // 4. 归还闪电贷

        // 验证我们的合约能否防御此类攻击
        // ...测试逻辑...
    }
}
```

```bash
# 分叉主网运行测试
forge test --fork-url $ETH_RPC_URL

# 指定分叉区块号（确保测试可重复）
forge test --fork-url $ETH_RPC_URL --fork-block-number 19234000

# 多个分叉（测试跨链）
forge test --fork-url $ETH_RPC_URL --fork-url polygon=$POLYGON_RPC_URL
```

### 2. Hardhat 分叉测试

```typescript
// hardhat.config.ts
import { HardhatUserConfig } from "hardhat/config"
import "@nomicfoundation/hardhat-toolbox"

const config: HardhatUserConfig = {
  solidity: "0.8.20",
  networks: {
    hardhat: {
      forking: {
        url: `https://eth-mainnet.g.alchemy.com/v2/${process.env.ALCHEMY_KEY}`,
        blockNumber: 19234000, // 固定区块号
      },
    },
  },
}
```

```typescript
// test/fork-test.ts
import { expect } from "chai"
import { ethers, network } from "hardhat"

const WETH = "0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2"
const USDC = "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48"
const SWAP_ROUTER = "0xE592427A0AEce92De3Edee1F18E0157C05861564"

describe("Uniswap Fork Test", function () {
  // 模拟主网大户
  const BINANCE = "0x28C6c06298d514Db089934071355E5743bf21d60"

  before(async function () {
    await network.provider.request({
      method: "hardhat_impersonateAccount",
      params: [BINANCE],
    })
  })

  it("should swap WETH for USDC", async function () {
    const [user] = await ethers.getSigners()
    const weth = await ethers.getContractAt("IERC20", WETH)

    // 从 Binance 转账
    const signer = await ethers.getSigner(BINANCE)
    await weth.connect(signer).transfer(user.address, ethers.parseEther("10"))

    // Swap 需要 Router ABI
    const router = await ethers.getContractAt("ISwapRouter", SWAP_ROUTER)
    await weth.connect(user).approve(SWAP_ROUTER, ethers.parseEther("10"))

    const tx = await router.connect(user).exactInputSingle({
      tokenIn: WETH,
      tokenOut: USDC,
      fee: 3000,
      recipient: user.address,
      deadline: Math.floor(Date.now() / 1000) + 300,
      amountIn: ethers.parseEther("10"),
      amountOutMinimum: 0,
      sqrtPriceLimitX96: 0,
    })

    await tx.wait()

    const usdc = await ethers.getContractAt("IERC20", USDC)
    const balance = await usdc.balanceOf(user.address)
    console.log("Received USDC:", ethers.formatUnits(balance, 6))
    expect(balance).to.be.gt(0)
  })
})
```

### 3. 高级技巧：存储操控

```solidity
// 直接操控主网上某个合约的存储
contract StorageManipulation is Test {
    function test_ManipulateUniswapPool() public {
        // 读取 Uniswap V3 pool slot0
        bytes32 slot0 = vm.load(USDC_WETH_POOL, bytes32(uint256(0)));

        // 修改池的 sqrtPriceX96（模拟极端价格）
        uint160 extremePrice = 4295128739; // 极低价
        vm.store(
            USDC_WETH_POOL,
            bytes32(uint256(0)),
            bytes32(bytes20(address(0))) | bytes32(uint256(extremePrice))
        );

        // 现在池子价格被操控了，测试你的合约在此情况下的行为
    }

    function test_SetArbitraryBalance() public {
        // 给测试账户任意 ERC20 余额，无需实际 Swap
        deal(USDC, address(this), 1_000_000 * 1e6); // 100 万 USDC
        assertEq(IERC20(USDC).balanceOf(address(this)), 1_000_000 * 1e6);
    }
}
```

### 4. 可重复的分叉测试

```bash
# Makefile — 管理分叉测试
.PHONY: test-fork test-fork-cached

# 创建分叉缓存（加速后续运行）
setup-fork:
	forge test --fork-url $$ETH_RPC_URL --fork-block-number 19234000 -vvv
	# Foundry 自动缓存分叉数据到 ~/.foundry/cache/

# 使用缓存运行（更快，离线可用）
test-fork:
	forge test --fork-url $$ETH_RPC_URL --fork-block-number 19234000

# CI 模式（使用固定区块、缓存）
test-fork-ci:
	forge test --fork-url $$ETH_RPC_URL \\
		--fork-block-number $$FORK_BLOCK_NUMBER \\
		--no-match-test "testFuzz" \\
		-vv
```

## 核心原理

### 分叉测试的底层机制

Fork Testing 不是"模拟"主网，而是**在本地创建主网的精确副本**——但只在需要时才拉取数据。

**Anvil 分叉的工作原理**：

1. **按需拉取（Lazy Fetching）**：当你部署的分叉链第一次访问某个合约的存储槽或账户余额时，Anvil 向配置的 RPC 发起 `eth_getProof` + `eth_getStorageAt` 请求，将远程数据缓存到本地。

2. **本地状态覆盖**：缓存后的数据在分叉链的本地状态中，后续读写不再依赖 RPC。你可以用 `vm.deal()`、`vm.store()` 随意修改。

3. **区块号锚定**：分叉链从指定的 `--fork-block-number` 开始，之后的所有区块都在本地生成。这意味着价格预言机、时间锁等依赖区块号的逻辑可被精确测试。

```mermaid
sequenceDiagram
    participant Test as 测试合约
    participant Anvil as Anvil 分叉节点
    participant Cache as 本地缓存 (SQLite)
    participant RPC as 主网 RPC

    Test->>Anvil: 读取 USDC.balanceOf(alice)
    Anvil->>Cache: 检查缓存
    alt 缓存命中
        Cache-->>Anvil: 返回缓存值
    else 缓存未命中
        Anvil->>RPC: eth_call(balanceOf, alice)
        RPC-->>Anvil: 返回余额
        Anvil->>Cache: 写入缓存
    end
    Anvil-->>Test: 返回余额

    Test->>Anvil: vm.deal(alice, 1000 ETH)
    Note over Anvil: 本地状态覆盖（不经过 RPC）

    Test->>Test: 执行 fork 测试逻辑
    Note over Test: 所有后续读写都走本地缓存

    Test->>Anvil: 验证结果
```

### 分叉测试 vs Mock：本质差异

| 维度 | Mock | Fork Testing |
|------|------|-------------|
| 外部依赖 | 手动构造假数据 | 真实主网数据 |
| Gas 精度 | 估算 | 精确（同 EVM 版本） |
| 集成风险 | 可能遗漏 | 真实发现（如 USDC 的 blacklist） |
| 速度 | 极快（无网络） | 首次慢（RPC 拉取），后续快（缓存） |
| 适用阶段 | 开发早期 | PR 审查 + 部署前验证 |

Fork testing 解决了 mock 的最大问题：**你的 mock 可能和真实合约行为不一致**。USDC 有 `blacklist`、Aave 有 `reserve factor` 动态调整——这些细节 mock 难以覆盖。

## 面试核心

### Q1: 分叉测试和 Mock 测试的区别，什么时候用哪个？
- **Mock 测试**：快速反馈（毫秒级），适合开发迭代阶段、单元测试。不需要网络。
- **分叉测试**：真实环境（秒级，需要 RPC），适合集成测试、部署前验证、攻击场景模拟。

推荐流程：Mock 开发迭代 → 分叉集成验证 → 测试网 → 主网。

### Q2: 分叉测试的性能优化？
1. **固定区块号**：避免每次都请求最新状态
2. **RPC 缓存**：Foundry 自动缓存，首次慢后续快
3. **减少链上查询**：只查询必要的状态，不要遍历历史事件
4. **本地 RPC 节点**：用 Erigon 自建节点（毫秒级响应）

### Q3: 分叉测试能否模拟跨链操作？
不能直接模拟。一个 `forge test` 运行只有一个 EVM 实例。但可以：
1. **多分叉**：`forge test --fork-url $ETH --fork-url $ARB` 使用 `vm.selectFork(chainId)`
2. **分步测试**：在不同测试中分别分叉不同链
3. **消息桥接**：手动 `vm.store` 模拟跨链消息到达

### Q4: `vm.impersonate` 和 `vm.prank` 有什么区别？
- `vm.prank(address)`：改变 `msg.sender` 但不给该地址实际余额
- `vm.deal(address, amount)`：给地址 ETH 余额
- `vm.impersonate(address)`：完整模拟该地址（余额、nonce、合约代码）

```solidity
// prank: 只改 msg.sender，余额不受影响
vm.prank(vitalik);
// vitalik 在此调用中是 msg.sender，但余额不会变

// impersonate（Hardhat）/ deal + prank（Foundry）
vm.deal(alice, 100 ether);
vm.prank(alice);
// alice 是 msg.sender 且有 100 ETH
```

## 参考资料

- [Foundry Fork Testing](https://book.getfoundry.sh/forge/fork-testing) — Foundry 分叉测试官方文档
- [Anvil: 本地测试节点](https://book.getfoundry.sh/anvil/) — Foundry 的本地以太坊节点，支持主网分叉
- [Hardhat Mainnet Forking](https://hardhat.org/hardhat-network/docs/guides/forking-other-networks) — Hardhat 主网分叉指南
- [Tenderly Virtual TestNets](https://docs.tenderly.co/virtual-testnets) — Tenderly 虚拟测试网，支持状态 fork
- [Anvil 源码](https://github.com/foundry-rs/foundry/tree/master/crates/anvil) — Anvil Rust 实现源码
- [ERC-20 Token Standard](https://eips.ethereum.org/EIPS/eip-20) — ERC-20 代币标准，分叉测试常用目标合约
