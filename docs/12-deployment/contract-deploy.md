# 合约部署与验证

## 技术背景

合约部署是将 Solidity 代码从「开发环境」推向「链上生产环境」的最后一步。但部署不是简单的 `forge create`——你需要：选择正确的部署脚本框架、管理部署者私钥、验证合约源码、处理多链部署、确保部署确定性（CREATE2）。

2017 年 Parity 多签钱包因部署不当导致 $300M 被冻结——部署脚本的一个 bug 永久锁死了合约。这让整个行业意识到部署流程需要和合约代码一样被严格审查和测试。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 部署者私钥泄露 | 硬件钱包/Ledger + 多签 |
| 合约地址不可预测 | CREATE2 确定性部署 |
| 多链部署繁琐 | 部署脚本 + 工厂合约 |
| 合约源码不可见 | Etherscan/Sourcify 验证 |
| 升级部署出错 | 代理部署 + 验证脚本 |

## 模块与 Demo

### 1. Foundry 部署脚本

```solidity
// script/Deploy.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Script, console} from "forge-std/Script.sol";
import {MyToken} from "../src/MyToken.sol";
import {MyVault} from "../src/MyVault.sol";

contract DeployScript is Script {
    function setUp() public {}

    function run() external {
        // 从环境变量读取部署者私钥
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        address deployer = vm.addr(deployerPrivateKey);

        console.log("Deployer:", deployer);
        console.log("Chain ID:", block.chainid);

        vm.startBroadcast(deployerPrivateKey);

        // 1. 部署 Token
        MyToken token = new MyToken("MyToken", "MTK");
        console.log("MyToken deployed at:", address(token));

        // 2. 部署 Vault（依赖 Token）
        MyVault vault = new MyVault(address(token));
        console.log("MyVault deployed at:", address(vault));

        // 3. 初始化（设置 Vault 的 Token 权限）
        token.setMinter(address(vault), true);

        vm.stopBroadcast();

        // 4. 写入部署日志
        string memory log = string(
            abi.encodePacked(
                'export MYTOKEN_ADDRESS=', vm.toString(address(token)),
                '\nexport MYVAULT_ADDRESS=', vm.toString(address(vault))
            )
        );
        vm.writeFile("./deployments/addresses.txt", log);
    }
}
```

```bash
# 模拟部署（Dry Run）
forge script script/Deploy.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --sig "run()"

# 实际部署
forge script script/Deploy.s.sol \
  --rpc-url $SEPOLIA_RPC_URL \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY \
  --sig "run()"

# 多链部署（同一脚本）
forge script script/Deploy.s.sol \
  --rpc-url $ARBITRUM_RPC_URL \
  --broadcast \
  --verify \
  -vvvv
```

### 2. CREATE2 确定性部署

```solidity
// script/Create2Deploy.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Script} from "forge-std/Script.sol";
import {Create2} from "@openzeppelin/contracts/utils/Create2.sol";

contract Create2Deploy is Script {
    // 在所有 EVM 链上部署到相同地址
    function run() external {
        uint256 deployerKey = vm.envUint("PRIVATE_KEY");

        // 使用 CREATE2 Factory
        address factory = 0x4e59b44847b379578588920cA78FbF26c0B4956C; // 确定性部署工厂

        bytes32 salt = keccak256(abi.encodePacked("my-contract-v1"));
        bytes memory bytecode = type(MyContract).creationCode;

        vm.startBroadcast(deployerKey);

        // 计算部署地址
        address predicted = Create2.computeAddress(salt, keccak256(bytecode), factory);
        console.log("Predicted address:", predicted);

        // 部署（所有 EVM 链得到相同地址！）
        (bool success, ) = factory.call(abi.encodePacked(salt, bytecode));
        require(success, "CREATE2 deploy failed");

        vm.stopBroadcast();
    }
}
```

```solidity
// src/Create2Factory.sol
// 轻量确定性部署工厂
contract Create2Factory {
    event Deployed(address addr, bytes32 salt);

    function deploy(bytes32 salt, bytes memory bytecode) external returns (address) {
        address addr;
        assembly {
            addr := create2(0, add(bytecode, 0x20), mload(bytecode), salt)
        }
        require(addr != address(0), "Create2: Failed");
        emit Deployed(addr, salt);
        return addr;
    }
}
```

### 3. 合约验证

```bash
# Foundry 自动验证（部署时）
forge script script/Deploy.s.sol \
  --rpc-url $RPC_URL \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY

# 单独验证已部署的合约
forge verify-contract \
  0x1234...5678 \
  src/MyContract.sol:MyContract \
  --etherscan-api-key $ETHERSCAN_API_KEY \
  --constructor-args $(cast abi-encode "constructor(address,uint256)" $ARG1 $ARG2)

# 验证代理合约（EIP-1967）
forge verify-contract \
  0xPROXY_ADDRESS \
  src/MyContract.sol:MyContract \
  --etherscan-api-key $ETHERSCAN_API_KEY \
  --guess-constructor-args  # 自动探测构造参数
```

```typescript
// Hardhat 验证
import { run } from "hardhat"

async function verify(address: string, ...args: any[]) {
  console.log("Verifying contract...")
  try {
    await run("verify:verify", {
      address,
      constructorArguments: args,
    })
  } catch (e: any) {
    if (e.message.includes("Already Verified")) {
      console.log("Already verified!")
    } else {
      console.error(e)
    }
  }
}

// 使用
await verify("0x1234...", "MyToken", "MTK")
```

### 4. 多签部署流程

```solidity
// 使用 Gnosis Safe 多签部署
// 流程：
// 1. 团队成员在 Safe 中创建交易
// 2. N-of-M 签名者批准
// 3. 达到阈值后自动执行

// 部署脚本使用 Safe 部署
contract SafeDeploy is Script {
    function run() external {
        // Safe 地址（多签钱包）
        address safe = 0xSAFE_ADDRESS;

        // 构建部署 calldata
        bytes memory deployCalldata = abi.encodePacked(
            type(MyContract).creationCode,
            abi.encode("MyToken", "MTK") // constructor args
        );

        // 通过 Safe 的交易构建器提交
        // Safe → New Transaction → Contract Interaction
        // 或使用 Safe CLI / API
    }
}
```

### 5. 部署后检查清单

```typescript
// scripts/verify-deployment.ts
import { createPublicClient, http, getContract } from 'viem'
import { sepolia } from 'viem/chains'

const client = createPublicClient({
  chain: sepolia,
  transport: http(process.env.RPC_URL),
})

async function verifyDeployment(address: `0x${string}`) {
  console.log('=== Deployment Verification ===')

  // 1. 验证合约代码存在
  const code = await client.getBytecode({ address })
  if (!code || code === '0x') {
    throw new Error('No code at address!')
  }
  console.log('✅ Code exists at', address)

  // 2. 验证合约所有者
  const owner = await client.readContract({
    address,
    abi: ['function owner() view returns (address)'],
    functionName: 'owner',
  })
  console.log('✅ Owner:', owner)

  // 3. 验证初始状态
  const totalSupply = await client.readContract({
    address,
    abi: ['function totalSupply() view returns (uint256)'],
    functionName: 'totalSupply',
  })
  console.log('✅ Total Supply:', totalSupply.toString())

  // 4. 验证 Etherscan 已认证
  // (通过 Etherscan API 检查)
}

verifyDeployment('0x...').catch(console.error)
```

## 核心原理

### 合约部署的状态机

合约部署不是简单的"上传代码"，而是一个确定性的状态转换过程：

**部署的核心数学**：

合约地址由 **部署者地址 + nonce** 通过 RLP 编码后 Keccak256 哈希确定（CREATE）：
```
address = keccak256(rlp([sender, nonce]))[12:]
```

而 CREATE2 引入 salt，使地址在部署前就可预测：
```
address = keccak256(0xff + sender + salt + keccak256(init_code))[12:]
```

```mermaid
sequenceDiagram
    participant DEV as 开发者
    participant CLI as 部署脚本
    participant RPC as RPC 节点
    participant CHAIN as 区块链
    participant VERIFY as Etherscan

    DEV->>CLI: forge script Deploy.s.sol
    CLI->>CLI: 模拟部署 (dry-run)
    CLI->>RPC: eth_estimateGas
    RPC-->>CLI: gas estimate
    
    DEV->>CLI: forge script --broadcast
    CLI->>RPC: eth_sendTransaction (合约创建)
    RPC->>CHAIN: 交易入块
    CHAIN-->>RPC: contractAddress + receipt
    
    CLI->>VERIFY: forge verify-contract
    VERIFY->>VERIFY: 编译器验证 (solc metadata)
    VERIFY-->>CLI: ✅ Verified + source published
```

### 代理模式的核心原理

可升级合约的三种代理模式都是**分离存储与逻辑**：

| 模式 | 存储位置 | 升级方式 | 风险 |
|------|----------|----------|------|
| Transparent Proxy | Proxy 合约 | admin 更换 implementation | 函数选择器冲突 |
| UUPS | Logic 合约（通过继承） | Logic 自身包含 `upgradeTo` | 升级函数丢失风险 |
| Beacon | 独立 Beacon 合约 | Beacon 指向新 implementation | 额外 Gas（多一次 CALL） |

关键是 `delegatecall` 的语义：**在 Proxy 的上下文中执行 Logic 的代码**——`SSTORE` 写入 Proxy 的存储，`msg.sender` 不变。

## 面试核心

### Q1: CREATE2 和 CREATE 的区别？
| 维度 | CREATE | CREATE2 |
|------|--------|---------|
| 地址计算 | `keccak256(sender + nonce)` | `keccak256(0xff + sender + salt + keccak256(bytecode))` |
| 确定性 | 取决于部署者 nonce | 完全与 nonce 无关 |
| 可预测 | 需知道 nonce | 提前计算，固定 salt |
| 用途 | 普通部署 | 工厂合约、跨链同地址部署 |

### Q2: 如何处理多链部署的合约地址管理？
1. **确定性地址（CREATE2）**：所有 EVM 链相同地址
2. **部署注册表**：维护 `deployments/<chain>/<contract>.json`
3. **ENS 子域名**：如 `mycontract.mainnet.myprotocol.eth`
4. **Cross-chain 注册表合约**：一个注册表合约记录各链的部署地址

### Q3: 合约验证失败常见原因？
1. **编译器版本不匹配**：部署用的 solc 版本与验证时不同
2. **优化参数不一致**：`optimizer_runs` 不同导致字节码不同
3. **构造参数错误**：构造函数参数编码错误
4. **metadata hash 不同**：`--no-cbor-metadata` 会导致字节码差异
5. **代理合约**：需要通过特殊方式验证（EIP-1967 标准）

### Q4: 部署私钥的安全管理？
| 层级 | 方案 |
|------|------|
| 开发/测试 | 环境变量（`.env`，已 gitignored） |
| 测试网 | CI Secrets + 专用测试网账户 |
| 主网 | Ledger 硬件钱包 + 多签（Gnosis Safe） |
| 紧急操作 | 硬件钱包 + 多人物理位置 + 视频见证 |

**铁律**：主网私钥绝不存储在 CI、云服务或任何联网设备中。

## 参考资料

- [Hardhat Deploy 插件](https://github.com/wighawag/hardhat-deploy) — Hardhat 合约部署管理插件
- [Foundry 脚本部署](https://book.getfoundry.sh/tutorials/solidity-scripting) — Foundry Solidity 脚本部署指南
- [OpenZeppelin Defender](https://docs.openzeppelin.com/defender/) — 合约管理、部署和监控平台
- [Etherscan API](https://docs.etherscan.io/) — 合约验证和链上数据 API
- [CREATE2 工厂模式](https://eips.ethereum.org/EIPS/eip-1014) — EIP-1014 确定性合约部署
- [Hardhat Verify Plugin](https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-verify) — Hardhat 合约验证插件
