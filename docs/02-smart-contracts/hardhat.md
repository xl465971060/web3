# Hardhat 框架：配置、任务、测试、脚本、插件生态

## 背景与痛点

2020 年以前以太坊开发工具链碎片化严重：Truffle 在 2018 年后维护停滞，Remix 适合快速原型但无法用于生产级项目，dapp.tools 的 `seth`/`dapp` 学习曲线陡峭。Nomic Foundation 在 2020 年推出 Hardhat——定位是"以太坊开发的灵活、可扩展任务运行器"。

Hardhat 的核心创新不是编译 Solidity（solc 已经能做），而是：
- **JavaScript/TypeScript 优先**：前端开发者无需学习新语言即可写测试和部署脚本
- **插件系统**：从 Ethers 集成到合约验证到 Gas 报告，社区插件生态极其丰富
- **Hardhat Network**：内置 EVM 模拟器，支持 `console.log` 在 Solidity 中（字节码层面注入）
- **Mainnet Forking**：无需 Infura 特权的本地主网分叉

2024 年 Hardhat 仍然是最流行的 EVM 开发框架，但与 Foundry 的选择焦虑成为新痛点：团队用 Hardhat 写 TypeScript 测试和部署，用 Foundry 跑 fuzz 和 invariant 测试，维护两套工具链。

## 核心模块

### 1. 项目配置（hardhat.config.ts）

```typescript
import { HardhatUserConfig } from "hardhat/config";
import "@nomicfoundation/hardhat-toolbox";
import "hardhat-gas-reporter";
import "solidity-coverage";

const config: HardhatUserConfig = {
  solidity: {
    version: "0.8.24",
    settings: {
      optimizer: { enabled: true, runs: 200 },
      viaIR: true,         // 通过 Yul 中间表示编译（解决 stack too deep）
      evmVersion: "cancun", // 支持 Cancun 升级
    },
  },
  networks: {
    mainnet: {
      url: process.env.MAINNET_RPC || "",
      accounts: [process.env.PRIVATE_KEY || ""],
    },
    sepolia: {
      url: process.env.SEPOLIA_RPC || "",
      accounts: [process.env.PRIVATE_KEY || ""],
    },
    // 多链配置
    arbitrum: {
      url: "https://arb1.arbitrum.io/rpc",
      accounts: [process.env.PRIVATE_KEY || ""],
    },
    hardhat: {
      forking: {
        url: process.env.MAINNET_RPC || "",
        blockNumber: 18000000,
      },
      allowUnlimitedContractSize: true, // 调试用
    },
  },
  etherscan: {
    apiKey: {
      mainnet: process.env.ETHERSCAN_API_KEY || "",
      arbitrumOne: process.env.ARBISCAN_API_KEY || "",
    },
  },
  gasReporter: {
    enabled: true,
    currency: "USD",
    coinmarketcap: process.env.COINMARKETCAP_API_KEY,
  },
};

export default config;
```

### 2. 自定义任务（Tasks）

```typescript
// tasks/balance.ts
import { task } from "hardhat/config";

task("balance", "Prints an account's balance")
  .addParam("account", "The account's address")
  .setAction(async ({ account }, { ethers }) => {
    const balance = await ethers.provider.getBalance(account);
    const eth = ethers.formatEther(balance);
    console.log(`${account}: ${eth} ETH`);
  });

// 运行：npx hardhat balance --account 0x1234... --network mainnet
```

```typescript
// tasks/deploy.ts — 带依赖的任务
task("deploy-token", "Deploys an ERC20 token")
  .addParam("name", "Token name")
  .addParam("symbol", "Token symbol")
  .addOptionalParam("supply", "Initial supply", "1000000")
  .setAction(async ({ name, symbol, supply }, { ethers, run }) => {
    await run("compile");
    const Token = await ethers.getContractFactory("MyToken");
    const token = await Token.deploy(name, symbol, ethers.parseEther(supply));
    await token.waitForDeployment();
    console.log(`Deployed at: ${await token.getAddress()}`);

    // 自动验证合约
    await run("verify:verify", {
      address: await token.getAddress(),
      constructorArguments: [name, symbol, ethers.parseEther(supply)],
    });
  });
```

### 3. 测试（TypeScript + Mocha + Chai）

```typescript
// test/Counter.test.ts
import { expect } from "chai";
import { ethers } from "hardhat";
import { loadFixture } from "@nomicfoundation/hardhat-toolbox/network-helpers";

describe("Counter", function () {
  async function deployFixture() {
    const [owner, other] = await ethers.getSigners();
    const Counter = await ethers.getContractFactory("Counter");
    const counter = await Counter.deploy();
    return { counter, owner, other };
  }

  it("should increment", async function () {
    const { counter } = await loadFixture(deployFixture);
    await counter.increment();
    expect(await counter.number()).to.equal(1);
  });

  it("should revert when non-owner tries restricted function", async function () {
    const { counter, other } = await loadFixture(deployFixture);
    await expect(
      counter.connect(other).onlyOwnerFunction()
    ).to.be.revertedWith("Not owner");
  });

  // 时间穿越
  it("should handle time-dependent logic", async function () {
    const { counter } = await loadFixture(deployFixture);
    await ethers.provider.send("evm_increaseTime", [86400]); // +1 day
    await ethers.provider.send("evm_mine"); // 挖一个区块
    // 现在 block.timestamp 增加了 1 天
  });

  // 模拟主网状态
  it("should interact with mainnet DAI", async function () {
    // 需要 hardhat.config.ts 中配置 forking
    const dai = await ethers.getContractAt("IERC20", "0x6B175474E89094C44Da98b954EedeAC495271d0F");
    const whale = "0x075e72a5eDf65F0A5f44699c7654C1a76941Ddc8";
    await hre.network.provider.request({
      method: "hardhat_impersonateAccount",
      params: [whale],
    });
    const signer = await ethers.getSigner(whale);
    console.log("DAI balance:", ethers.formatEther(await dai.balanceOf(whale)));
  });
});
```

### 4. 部署脚本（Ignition / 传统脚本）

```typescript
// scripts/deploy.ts — 传统方式
import { ethers } from "hardhat";

async function main() {
  const [deployer] = await ethers.getSigners();
  console.log("Deploying with:", deployer.address);

  const Counter = await ethers.getContractFactory("Counter");
  const counter = await Counter.deploy();
  await counter.waitForDeployment();

  console.log("Counter deployed to:", await counter.getAddress());
}

main().catch(console.error);
```

```typescript
// ignition/modules/Counter.ts — 声明式部署（Hardhat Ignition）
import { buildModule } from "@nomicfoundation/hardhat-ignition/modules";

export default buildModule("CounterModule", (m) => {
  const counter = m.contract("Counter");
  // 依赖关系自动解析
  return { counter };
});

// 运行：npx hardhat ignition deploy ignition/modules/Counter.ts --network sepolia
```

### 5. 关键插件生态

```bash
# 必需插件（hardhat-toolbox 一键安装）
@nomicfoundation/hardhat-toolbox   # ethers v6 + chai + typechain + verify

# 常用插件
hardhat-gas-reporter              # Gas 消耗报告（需 cmc API key）
solidity-coverage                 # 覆盖率（基于 istanbul）
hardhat-contract-sizer            # 合约大小检查
hardhat-abi-exporter              # 导出 ABI 到前端
@nomicfoundation/hardhat-verify   # Etherscan/Sourcify 验证
hardhat-deploy                    # 声明式部署（wighawag）
@openzeppelin/hardhat-upgrades    # UUPS/Transparent 代理部署

# 安全相关
hardhat-tracer                    # 交易 trace（opcode 级别）
hardhat-storage-layout            # 导出 storage 布局 JSON
```

## 核心原理

### Hardhat Network 的 WASM 内嵌 EVM 与 console.log 实现

Hardhat Network 是最早让 Solidity 开发者享受 `console.log` 调试体验的工具。它的实现原理深刻依赖其架构选择——revm 编译为 WASM 嵌入 Node.js 进程：

```
Solidity: console.log("balance:", balance);
    ↓ 编译时转换
EVM bytecode: STATICCALL(0x000000000000000000636F6e736F6c652e6c6f67, args)
    ↓ 运行时拦截
revm WASM: 检测到目标地址为 console 地址 → 不执行 EVM call
    ↓ 回调
Node.js: process.stdout.write("balance: 1000000000000000000")
```

console 地址 `0x000000000000000000636F6e736F6c652e6c6f67` 是 "console.log" 的 ASCII hex 编码——一个故意选择的人类可读地址。

### 编译器 solc 版本映射与 bytecode 确定性

Hardhat 和 Foundry 都使用 solc 编译器，但编译结果的确定性取决于多个变量：

```
bytecode hash = f(
  solc version,        // 每个 patch 版本可能生成不同字节码
  optimizer runs,      // 200 vs 10000 产生完全不同的优化结果
  viaIR,               // true/false → 不同的编译路径
  evmVersion,          // london/paris/shanghai/cancun 支持不同 opcode
  metadata hash        // 嵌入 bytecode 末尾的元数据哈希（可选移除）
)
```

Etherscan 验证要求所有参数与部署时完全一致——包括 metadata hash。如果你在本地编译时产生的 metadata 与 Etherscan 上不同（因为 solc 版本差异），验证就会失败。使用 `settings.metadata.bytecodeHash = "none"` 可移除 metadata 嵌入，但也失去了源码验证的部分信息。

```mermaid
graph TD
    Source["Solidity 源代码"] --> Solc[solc 编译器]
    Solc --> Opt["Optimizer<br/>runs=N"]
    Opt --> IR{"viaIR?"}
    IR -->|true| Yul["Yul IR<br/>+ Yul Optimizer"]
    IR -->|false| EVM1["直接 EVM 生成"]
    Yul --> EVM2[EVM 字节码]
    EVM1 --> Metadata[附加 metadata hash]
    EVM2 --> Metadata
    Metadata --> Deployed["deployed bytecode"]
    
    style Deployed fill:#4ade80,color:#000
```

### fixture 快照的底层机制：evm_snapshot/evm_revert

Hardhat 的 `loadFixture` 和 Foundry 的 `setUp` 都依赖一个共同的 EVM 特性：状态快照。

`evm_snapshot` 记录完整的链状态（账户余额、nonce、storage、代码哈希），返回一个 snapshot ID。`evm_revert(id)` 将状态回滚到快照点。关键特性：
- **快照可嵌套**：但 revert 到父快照会丢弃子快照
- **快照仅影响当前 fork**：不同 fork 的快照独立
- **快照不包含交易历史**：回滚后 transaction receipts 和 events 不会保留

这是测试速度优化的核心：`loadFixture` 首次调用时 snapshot，后续调用直接 evm_revert，避免了每次从头部署合约。

## 面试痛点与核心逻辑

### Q1: Hardhat Network 和 Anvil 的架构差异？

**核心逻辑**：Hardhat Network 是 Node.js 进程内嵌的 EVM 实现（JS 调用 Rust 的 revm 编译为 WASM），与 Node 共享进程空间——console.log 在 Solidity 中工作就是因为它直接回调 JS 的 stdout。Anvil 是独立的 Rust 进程（使用 revm 原生编译），通过 JSON-RPC 通信。架构决定了 Hardhat 测试更易 debug（同步堆栈），但执行速度慢 5-10 倍。

### Q2: `loadFixture` 的快照机制如何工作？

**核心逻辑**：`loadFixture` 在首次调用时执行 fixture 函数并使用 `evm_snapshot` 保存完整状态快照。后续调用不重新执行 fixture，而是 `evm_revert` 回滚到快照。这比每个 `beforeEach` 重新部署合约快 10-50 倍。局限性：快照是单链的（不能跨 fork 共享）、不能嵌套（snapshot 覆盖）。

### Q3: Hardhat 编译器和 solc 版本映射？

**核心逻辑**：Hardhat 默认使用 solcjs（solc 的 JS 绑定），也支持 native solc（通过 `useLiteralContent: false` 在 settings 中）。pragma 中的 `^0.8.0` 匹配 0.8.0 到 0.8.x 的最新版本。多版本项目用 `compilers` 数组而非单个 `version`。编译缓存基于文件内容的 SHA256，在多版本切换时注意清理 `cache/`。

### Q4: `hardhat-verify` 验证失败常见原因？

**核心逻辑**：(1) 构造函数参数不匹配——字节码构造参数 ABI 编码与实际部署不一致；(2) 编译器版本不完全一致（即使 patch version 差一位也会导致不同字节码）；(3) optimizer runs 不同导致 bytecode 哈希不同；(4) viaIR 开启/关闭影响中间表示；(5) 代理合约只验证 implementation 地址是正确的。用 `npx hardhat verify --list-networks` 查看支持的链。

### Q5: TypeChain 生成的类型如何与合约交互？

**核心逻辑**：TypeChain 将合约 ABI 转为 TypeScript 类型（`MyContract__factory`, `MyContract`）。factory 提供类型安全的 `deploy`，合约实例提供类型安全的函数调用（参数类型、返回值类型自动推断）。关键：TypeChain 类型与 ethers v5/v6 绑定——v5 用 `ContractFactory`，v6 用 `ContractFactory`+`BaseContract`，迁移时注意 breaking changes。对于 viem 用户，推荐 `hardhat-viem` 插件替代 TypeChain。

## 参考资料

- [Hardhat Documentation](https://hardhat.org/docs) — Hardhat 官方文档，涵盖配置、任务、测试、部署
- [Hardhat GitHub](https://github.com/NomicFoundation/hardhat) — Hardhat 源码仓库
- [Hardhat Network Reference](https://hardhat.org/hardhat-network/docs/overview) — 内嵌 EVM 网络（Hardhat Network）完整说明
- [Hardhat Ignition](https://hardhat.org/ignition/docs/getting-started) — 声明式部署模块（替代 legacy `hardhat-deploy`）
- [Hardhat Chai Matchers](https://hardhat.org/hardhat-chai-matchers/docs/overview) — 测试断言库（`revertedWith`、`emit` 等）
- [OpenZeppelin Upgrades Plugin for Hardhat](https://docs.openzeppelin.com/upgrades-plugins/1.x/hardhat-upgrades) — 可升级合约部署插件
- [TypeChain](https://github.com/dethcrypto/TypeChain) — 从 ABI 生成类型安全的 TypeScript 绑定
