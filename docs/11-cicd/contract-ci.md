# 合约 CI Pipeline

## 技术背景

合约开发与前端开发有本质区别：合约部署到主网后不可修改，且直接控制资金。这让合约 CI 不仅是「代码质量检查」，而是「**部署前的最后一道防线**」。

一个完整的合约 CI Pipeline 覆盖：编译 → Lint → 单元测试 → Fuzzing → Gas 快照 → 覆盖率 → 安全扫描 → 部署脚本验证 → 分叉测试。这比传统软件的 CI 长得多，但每一步都是必要的。

## 解决的痛点

| 痛点 | CI Pipeline 方案 |
|------|-----------------|
| 合并后才跑测试 | PR 阶段自动阻止不合规代码 |
| Gas 成本意外增加 | Gas diff 报告，超过阈值报警 |
| 安全漏洞进生产 | 自动扫描阻止高危漏洞合并 |
| 测试覆盖率不足 | 设置覆盖率门限 |
| 多 Solc 版本兼容 | 矩阵测试覆盖所有版本 |

## 模块与 Demo

### 1. 完整合约 CI Pipeline

```yaml
# .github/workflows/contract-full-ci.yml
name: Contract Full CI

on:
  pull_request:
    paths:
      - 'src/**/*.sol'
      - 'test/**/*.sol'
      - 'script/**/*.sol'
      - 'foundry.toml'
      - 'remappings.txt'

env:
  FOUNDRY_PROFILE: ci

jobs:
  # ==========================================
  # Stage 1: 快速检查（并行运行）
  # ==========================================
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge fmt --check  # 代码格式化检查
      - run: |
          npm install -g solhint
          solhint 'src/**/*.sol'

  compile:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        solc: ['0.8.19', '0.8.24']
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install
      - run: forge build --sizes  # 输出合约大小

  # ==========================================
  # Stage 2: 测试（并行运行）
  # ==========================================
  unit-test:
    runs-on: ubuntu-latest
    needs: [compile]
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install
      - run: forge test -vvv
      - name: Check test count
        run: |
          TESTS=$(forge test --json | jq '.test_results | length')
          echo "Total tests: $TESTS"
          if [ "$TESTS" -lt 50 ]; then
            echo "WARNING: Less than 50 tests!"
          fi

  fuzz-test:
    runs-on: ubuntu-latest
    needs: [compile]
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install
      - run: forge test --fuzz-runs 10000 --fuzz-max-test-rejects 1000000

  coverage:
    runs-on: ubuntu-latest
    needs: [compile]
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install
      - run: forge coverage --report summary --report lcov
      - name: Check coverage threshold
        run: |
          COVERAGE=$(grep -oP 'lines......: \K[\d.]+' lcov.info | head -1)
          echo "Line coverage: $COVERAGE%"
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "ERROR: Coverage below 80%"
            exit 1
          fi

  # ==========================================
  # Stage 3: 安全扫描
  # ==========================================
  security-scan:
    runs-on: ubuntu-latest
    needs: [compile]
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install

      - name: Slither
        uses: crytic/slither-action@v0.4.0
        with:
          target: 'src/'
          slither-args: '--fail-high --filter-paths "test|script"'

      - name: Aderyn
        uses: Cyfrin/aderyn-action@v2
        with:
          fail-on: 'high'

  # ==========================================
  # Stage 4: Gas 报告
  # ==========================================
  gas-report:
    runs-on: ubuntu-latest
    needs: [unit-test]
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - run: forge install
      - run: forge snapshot > gas-report.txt

      - name: Comment gas report on PR
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const report = fs.readFileSync('gas-report.txt', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '## ⛽ Gas Report\n```\n' + report.slice(0, 3000) + '\n```'
            });
```

### 2. Gas 变化检测

```typescript
// scripts/gas-diff.ts
// 对比当前 PR 和 main 分支的 Gas 消耗变化
import { execSync } from 'child_process'

interface GasEntry {
  contract: string
  method: string
  min: number
  avg: number
  max: number
}

function parseGasReport(output: string): Map<string, GasEntry> {
  const map = new Map()
  const lines = output.split('\n')
  for (const line of lines) {
    const match = line.match(/^\| (.+) \| (.+) \| (\d+) \| (\d+) \| (\d+) \|/)
    if (match) {
      map.set(`${match[1]}.${match[2]}`, {
        contract: match[1],
        method: match[2],
        min: parseInt(match[3]),
        avg: parseInt(match[4]),
        max: parseInt(match[5]),
      })
    }
  }
  return map
}

// 运行当前分支的快照
const currentOutput = execSync('forge snapshot', { encoding: 'utf8' })
const current = parseGasReport(currentOutput)

// 运行 main 分支的快照
execSync('git stash')
execSync('git checkout main')
const mainOutput = execSync('forge snapshot', { encoding: 'utf8' })
execSync('git checkout -')
execSync('git stash pop')
const main = parseGasReport(mainOutput)

// 对比差异
let totalDiff = 0
for (const [key, entry] of current) {
  const mainEntry = main.get(key)
  if (mainEntry) {
    const diff = entry.avg - mainEntry.avg
    if (diff !== 0) {
      const sign = diff > 0 ? '+' : ''
      console.log(`${key}: ${sign}${diff} gas (${mainEntry.avg} → ${entry.avg})`)
      totalDiff += diff
    }
  }
}

console.log(`\nTotal avg gas change: ${totalDiff > 0 ? '+' : ''}${totalDiff}`)

// 如果总 Gas 增长超过阈值，CI 失败
if (totalDiff > 50000) {
  console.error('❌ Gas increase exceeds threshold!')
  process.exit(1)
}
```

### 3. 合约大小检查

```solidity
// 合约大小检查脚本
// 超过 24576 字节（EIP-170 限制）无法部署

// 在 foundry.toml 中配置
// [profile.ci]
// via_ir = true
// optimizer = true
// optimizer_runs = 1000000
```

```bash
# CI 步骤
- name: Check contract sizes
  run: |
    forge build --sizes
    # Foundry 自动显示每个合约的大小
    # 如果有合约超过 24KB，会以红色标注

    # 强制检查
    MAX_SIZE=24576
    for contract in $(forge build --sizes --json | jq -r '.[].size'); do
      if [ "$contract" -gt "$MAX_SIZE" ]; then
        echo "ERROR: Contract exceeds max size ($MAX_SIZE bytes)"
        exit 1
      fi
    done
```

### 4. 部署脚本的 Dry Run

```solidity
// script/Deploy.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Script} from "forge-std/Script.sol";

contract DeployScript is Script {
    function run() external {
        uint256 deployerKey = vm.envUint("DEPLOYER_KEY");
        vm.startBroadcast(deployerKey);

        // 部署逻辑...
        // MyContract contract = new MyContract();

        vm.stopBroadcast();
    }
}
```

```yaml
# CI 中验证部署脚本（simulation 模式）
- name: Simulate deployment
  run: |
    forge script script/Deploy.s.sol \
      --rpc-url ${{ secrets.MAINNET_RPC_URL }} \
      --sig "run()" \
      # 不加 --broadcast，仅模拟不实际发送交易
```

## 核心原理

### 合约 CI 与前端 CI 的本质区别

智能合约 CI 和传统前端 CI 的根本区别在于**输出的不可变性**：

| 维度 | 前端 CI | 合约 CI |
|------|---------|---------|
| 构建产物 | 可替换（重新部署） | 不可替换（部署即最终） |
| 测试要求 | 功能正确 | 功能正确 + 安全 |
| 部署验证 | 浏览器验证 | 字节码验证 + 多签 |
| 回滚能力 | `git revert` + 重新部署 | 几乎不可回滚 |

**合约 CI 的关键流水线**：

```mermaid
sequenceDiagram
    participant PR as Pull Request
    participant CI as GitHub Actions
    participant Foundry as Foundry
    participant Slither as Slither
    participant Review as Code Review

    PR->>CI: push to branch
    CI->>Foundry: forge build
    Foundry-->>CI: ✅ 编译通过
    
    CI->>Slither: slither . --fail-high
    alt 发现高危漏洞
        Slither-->>CI: ❌ High severity
        CI-->>PR: Block merge
    else 无高危
        Slither-->>CI: ✅ 通过
    end
    
    CI->>Foundry: forge test --gas-report
    Foundry-->>CI: 📊 Test + Gas results
    
    CI->>CI: forge coverage (check >90%)
    CI-->>PR: 📋 Comment: test results + gas diff
    
    PR->>Review: 人工审查
    Review-->>PR: ✅ Approve / ❌ Request changes
```

### Gas 差异检测的原理

在 CI 中检测 Gas 变化的常用策略：
1. **基准对比**：将 PR 分支的 `forge test --gas-report` 输出与 main 分支比较
2. **阈值告警**：如果某函数 Gas 增加超过 5%，CI 警告（可能是引入不必要的存储写入）
3. **`forge snapshot --diff`**：Foundry 原生支持 `.gas-snapshot` 文件的 diff

## 面试核心

### Q1: 合约 CI 与前端 CI 有什么特殊要求？
合约 CI 额外需要：
1. **多 Solc 版本测试**：确保跨版本兼容
2. **Gas 快照**：追踪每次变更的 Gas 成本变化
3. **合约大小检查**：EIP-170 24KB 限制
4. **安全扫描**：Slither/Aderyn 必须在 CI 中运行
5. **分叉测试**：需要 RPC URL secret
6. **部署脚本验证**：dry-run 确保部署不会失败

### Q2: 如何在 CI 中处理分叉测试？
分叉测试需要主网 RPC URL 作为 secret。考虑：
- 免费 RPC（如公共端点）不稳定，可能导致 CI 随机失败
- Alchemy/Infura free tier 有速率限制
- **推荐**：使用固定的分叉区块号（`--fork-block-number`）+ Foundry 缓存
- **更佳**：CI runner 中运行本地 Anvil，预加载缓存数据

### Q3: 为什么需要 `via_ir = true`？
`via_ir` 启用 Solidity 的**新 IR（Intermediate Representation）编译管线**。它的优化器比旧管线更强大，通常能减少 5-20% 的 Gas 成本。缺点：编译更慢。

CI 中同时测试两种模式确保兼容性。

### Q4: PR 中如何自动评论测试结果？
使用 GitHub Actions 的 `actions/github-script`：
```yaml
- uses: actions/github-script@v7
  with:
    script: |
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: `## Test Results\n✅ All tests passed\nGas report: ...`
      })
```
这样审查者直接在 PR 页面看到测试结果，无需点击 CI 链接。

## 参考资料

- [Foundry CI 官方教程](https://book.getfoundry.sh/tutorials/foundry-with-github-actions) — Foundry + GitHub Actions 持续集成
- [Hardhat CI 指南](https://hardhat.org/hardhat-runner/docs/guides/ci) — Hardhat 项目的 CI 配置最佳实践
- [Slither CI 集成](https://github.com/crytic/slither-action) — Slither 静态分析 CI Action
- [Solidity Coverage (solidity-coverage)](https://github.com/sc-forks/solidity-coverage) — Solidity 代码覆盖率工具
- [gas-reporter: eth-gas-reporter](https://github.com/cgewecke/eth-gas-reporter) — 合约 Gas 消耗报告工具
- [OpenZeppelin Upgrades CI](https://docs.openzeppelin.com/upgrades-plugins/) — 可升级合约的 CI 验证
