# 链上监控

## 技术背景

Web3 系统的可靠性不仅取决于你的代码，还取决于区块链本身的状态。你的 dApp 可能正常运行，但如果 RPC 节点不同步、Gas 价格飙升、合约被暂停、或链上出现了针对你协议的可疑交易——你的用户就会受影响。

**链上监控（On-chain Monitoring）** 是主动检测链上异常的系统，它回答核心问题：
- 我们的合约是否被调用了不应该被调用的函数？
- TVL 是否突然下降？
- Gas 价格是否异常（可能预示着 MEV 攻击）？
- 是否有可疑的大额交易？

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 合约异常调用不知情 | 实时监控 + 告警 |
| TVL 被盗才后知后觉 | 大额转账/TVL 突变告警 |
| Gas 异常导致交易失败 | Gas 价格监控 |
| RPC 节点延迟或不可用 | 节点健康检查 |

## 模块与 Demo

### 1. 合约事件监控

```typescript
// monitor/event-monitor.ts
import { createPublicClient, http, parseAbiItem, webSocket } from 'viem'
import { mainnet } from 'viem/chains'

// WebSocket 实时监听
const wsClient = createPublicClient({
  chain: mainnet,
  transport: webSocket(process.env.WS_RPC_URL!),
})

// 监控大额转账 (>100 ETH)
const TRANSFER_EVENT = parseAbiItem(
  'event Transfer(address indexed from, address indexed to, uint256 value)'
)

const WETH = '0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2'
const LARGE_THRESHOLD = 100000000000000000000n // 100 ETH

wsClient.watchEvent({
  address: WETH,
  event: TRANSFER_EVENT,
  onLogs: (logs) => {
    for (const log of logs) {
      if (log.args.value! >= LARGE_THRESHOLD) {
        // 发送告警
        sendAlert({
          severity: 'WARNING',
          title: 'Large WETH Transfer',
          message: `${log.args.from} → ${log.args.to}: ${formatEther(log.args.value!)} ETH`,
          txHash: log.transactionHash,
          blockNumber: log.blockNumber,
        })
      }
    }
  },
})
```

### 2. 监控合约（自建）

```solidity
// src/Watchdog.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract Watchdog is Ownable {
    struct Monitor {
        address target;        // 被监控的合约
        bytes4 selector;      // 被监控的函数
        uint256 threshold;    // 触发阈值
        bool active;
    }

    event ThresholdExceeded(
        uint256 indexed monitorId,
        address caller,
        uint256 value,
        uint256 threshold
    );

    Monitor[] public monitors;
    mapping(uint256 => uint256) public lastAlertedAt;
    uint256 public cooldown = 1 hours;

    function addMonitor(
        address _target,
        bytes4 _selector,
        uint256 _threshold
    ) external onlyOwner returns (uint256) {
        monitors.push(Monitor({
            target: _target,
            selector: _selector,
            threshold: _threshold,
            active: true
        }));
        return monitors.length - 1;
    }

    /// @notice 由外部调用（如 Chainlink Automation）检查条件
    function check(uint256 monitorId, uint256 value) external returns (bool) {
        Monitor storage m = monitors[monitorId];
        require(m.active, "Inactive");

        if (value >= m.threshold) {
            // 冷却时间内不重复告警
            if (block.timestamp - lastAlertedAt[monitorId] >= cooldown) {
                lastAlertedAt[monitorId] = block.timestamp;
                emit ThresholdExceeded(monitorId, msg.sender, value, m.threshold);
                return true;
            }
        }
        return false;
    }
}
```

### 3. 后台监控服务

```typescript
// monitor/index.ts — 生产级监控服务
import { createPublicClient, http, formatEther } from 'viem'
import { mainnet } from 'viem/chains'
import { CronJob } from 'cron'
import nodemailer from 'nodemailer'
import { PagerDuty } from '@pagerduty/pdjs'

// 监控配置
const MONITORS = [
  {
    name: 'Vault TVL',
    type: 'contract-read',
    address: '0xVAULT',
    abi: ['function totalValueLocked() view returns (uint256)'],
    functionName: 'totalValueLocked',
    threshold: {
      min: 1000000000000n, // 最低 TVL
      maxChangePercent: 20, // 5 分钟内变化超过 20% 告警
    },
    interval: '*/5 * * * *', // 每 5 分钟
  },
  {
    name: 'RPC Health',
    type: 'rpc-health',
    endpoints: [
      process.env.RPC_PRIMARY!,
      process.env.RPC_FALLBACK!,
    ],
    interval: '*/1 * * * *', // 每分钟
  },
  {
    name: 'Gas Price',
    type: 'gas-price',
    threshold: 100 * 1e9, // 100 Gwei
    interval: '*/1 * * * *',
  },
]

// 告警发送器
class AlertManager {
  private email: nodemailer.Transporter
  private pagerduty: any

  constructor() {
    this.email = nodemailer.createTransport({
      host: process.env.SMTP_HOST,
      auth: { user: process.env.SMTP_USER, pass: process.env.SMTP_PASS },
    })
    if (process.env.PAGERDUTY_KEY) {
      this.pagerduty = new PagerDuty({ token: process.env.PAGERDUTY_KEY })
    }
  }

  async sendAlert(alert: {
    severity: 'critical' | 'warning' | 'info'
    monitor: string
    message: string
    data?: any
  }) {
    // Discord / Slack Webhook
    if (process.env.DISCORD_WEBHOOK) {
      await fetch(process.env.DISCORD_WEBHOOK, {
        method: 'POST',
        body: JSON.stringify({
          embeds: [{
            title: `[${alert.severity.toUpperCase()}] ${alert.monitor}`,
            description: alert.message,
            color: alert.severity === 'critical' ? 0xff0000 : 0xffa500,
            fields: alert.data ? Object.entries(alert.data).map(([k, v]) => ({
              name: k, value: String(v), inline: true,
            })) : [],
          }],
        }),
        headers: { 'Content-Type': 'application/json' },
      })
    }

    // Email (critical only)
    if (alert.severity === 'critical') {
      await this.email.sendMail({
        from: 'monitor@mydapp.io',
        to: 'oncall@mydapp.io',
        subject: `CRITICAL: ${alert.monitor} - ${alert.message}`,
        text: JSON.stringify(alert, null, 2),
      })
    }

    // PagerDuty (critical only)
    if (alert.severity === 'critical' && this.pagerduty) {
      await this.pagerduty.events.sendEvent({
        routing_key: process.env.PAGERDUTY_KEY,
        event_action: 'trigger',
        payload: {
          summary: alert.message,
          source: alert.monitor,
          severity: 'critical',
          custom_details: alert.data,
        },
      })
    }
  }
}

const alertManager = new AlertManager()

// TVL 监控
async function monitorTVL() {
  const client = createPublicClient({
    chain: mainnet,
    transport: http(process.env.RPC_URL),
  })

  let lastTVL = 0n

  setInterval(async () => {
    try {
      const tvl = await client.readContract({
        address: '0xVAULT',
        abi: ['function totalValueLocked() view returns (uint256)'],
        functionName: 'totalValueLocked',
      }) as bigint

      if (lastTVL > 0n) {
        const changePercent = Math.abs(
          Number((tvl - lastTVL) * 10000n / lastTVL) / 100
        )
        if (changePercent > 20) {
          alertManager.sendAlert({
            severity: 'critical',
            monitor: 'Vault TVL',
            message: `TVL changed by ${changePercent}% in 5 minutes`,
            data: {
              previous: formatEther(lastTVL) + ' ETH',
              current: formatEther(tvl) + ' ETH',
              change: formatEther(tvl - lastTVL) + ' ETH',
            },
          })
        }
      }

      lastTVL = tvl
    } catch (err) {
      alertManager.sendAlert({
        severity: 'warning',
        monitor: 'Vault TVL',
        message: `Failed to read TVL: ${err.message}`,
      })
    }
  }, 300_000) // 5 minutes
}

// Gas 监控
async function monitorGas() {
  const client = createPublicClient({
    chain: mainnet,
    transport: http(process.env.RPC_URL),
  })

  setInterval(async () => {
    const gasPrice = await client.getGasPrice()
    if (gasPrice > 100n * 10n ** 9n) {
      alertManager.sendAlert({
        severity: 'warning',
        monitor: 'Gas Price',
        message: `Gas price is ${Number(gasPrice) / 1e9} Gwei (threshold: 100 Gwei)`,
        data: { gasPrice: `${Number(gasPrice) / 1e9} Gwei` },
      })
    }
  }, 60_000)
}

// 启动所有监控
monitorTVL()
monitorGas()
console.log('Monitoring started')
```

### 4. Grafana + Prometheus 指标

```yaml
# 指标暴露（Prometheus endpoint）
# 在应用中添加 /metrics endpoint
```

```typescript
// metrics.ts — 暴露自定义 Prometheus 指标
import { Registry, Counter, Gauge, Histogram } from 'prom-client'

const registry = new Registry()

// 索引器指标
export const blocksIndexed = new Counter({
  name: 'web3_blocks_indexed_total',
  help: 'Total number of blocks indexed',
  labelNames: ['chain'],
  registers: [registry],
})

export const eventsProcessed = new Counter({
  name: 'web3_events_processed_total',
  help: 'Total number of events processed',
  labelNames: ['contract', 'event'],
  registers: [registry],
})

export const rpcLatency = new Histogram({
  name: 'web3_rpc_latency_seconds',
  help: 'RPC call latency',
  labelNames: ['method', 'provider'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5],
  registers: [registry],
})

export const tvlGauge = new Gauge({
  name: 'web3_tvl_eth',
  help: 'Total Value Locked in ETH',
  labelNames: ['vault'],
  registers: [registry],
})

export { registry }

// 在 Express/Koa 中暴露 /metrics
import express from 'express'
const app = express()

app.get('/metrics', async (req, res) => {
  res.set('Content-Type', registry.contentType)
  res.end(await registry.metrics())
})
```

## 核心原理

### 链上监控的四层模型

链上监控与传统 APM 的本质区别在于**数据源不是应用自身，而是区块链**：

```mermaid
graph TD
    subgraph "数据源"
        EVENT[链上事件<br/>Transfer/Swap/Liquidation]
        TX[交易<br/>pending/confirmed/failed]
        STATE[链状态<br/>TVL/APY/Utilization]
        MEMPOOL[Mempool<br/>待确认交易]
    end

    subgraph "采集层"
        INDEXER[索引器<br/>The Graph / 自定义]
        RPC[RPC 轮询<br/>eth_getLogs / eth_call]
        WS[WebSocket<br/>实时事件推送]
        FORTA[Forta Bot<br/>实时威胁检测]
    end

    subgraph "分析层"
        METRICS[Prometheus 指标]
        DETECT[异常检测规则<br/>(TVL 骤降 / 大额转账)]
    end

    subgraph "告警层"
        ALERT[PagerDuty / Slack / Discord]
    end

    EVENT --> INDEXER
    EVENT --> WS
    TX --> RPC
    STATE --> RPC
    MEMPOOL --> FORTA

    INDEXER --> METRICS
    RPC --> METRICS
    WS --> METRICS
    FORTA --> DETECT

    METRICS --> ALERT
    DETECT --> ALERT

    style MEMPOOL fill:#f87171,color:#000
    style ALERT fill:#fbbf24,color:#000
```

### 链上监控的延迟悖论

传统监控追求秒级甚至毫秒级告警。但链上监控有独特的延迟约束：
- **RPC 轮询**：最短间隔受限于区块时间（以太坊 12s），频繁轮询消耗 RPC 配额
- **索引器延迟**：The Graph 子图同步有 1-5 分钟延迟
- **最终性**：在 PoS 以太坊上，2 个 epoch（~12.8 分钟）才达到经济最终性

这意味着链上监控的告警延迟通常在 1-15 分钟，无法做到传统 Web2 的秒级响应。

## 面试核心

### Q1: 链上监控和传统监控的主要区别？
1. **数据源不同**：链上数据来自 RPC/WebSocket 事件，非 HTTP 请求/Apache 日志
2. **告警不可逆**：合约资金转移后无法rollback，监控必须足够快
3. **需要理解链语义**：监控器需要解析 ABIs、事件结构、区块确认深度
4. **跨服务关联**：你的 app 日志 + RPC 状态 + 链上事件 + Mempool 状态

### Q2: 如何监控 Mempool（交易池）？
使用 WebSocket 订阅 `pending` 状态的变化，检测：
- 是否有针对你合约的 sandwich attack 正在构造
- 是否有大额 abnormal 交易待确认
- 合约调用参数的异常模式

```typescript
// Mempool 监控（只监控相关地址的交易）
wsClient.watchPendingTransactions({
  onTransactions: (tx) => {
    if (tx.to?.toLowerCase() === VAULT_ADDRESS) {
      checkSuspiciousTransaction(tx)
    }
  },
})
```

### Q3: 如何避免监控误报（False Positive）？
1. **冷却时间**：同一告警 N 分钟内不重复（`cooldown`）
2. **确认深度**：等待区块确认后才告警（避免重组误报）
3. **趋势判断**：使用移动平均而非单点值
4. **复合条件**：同时满足多个条件才告警（如 TVL 下降 20% + 同时有异常 withdraw 调用）

### Q4: 告警通道的优先级？
- **L1 - PagerDuty/电话**：资金损失、合约被攻击（5 分钟内需响应）
- **L2 - Discord/Slack**：TVL 波动、Gas 异常、RPC 延迟
- **L3 - Email**：每日摘要、非紧急通知
- **L4 - Dashboard**：指标可视化，无需主动告警

## 参考资料

- [Tenderly 监控文档](https://docs.tenderly.co/monitoring) — 智能合约实时监控和告警
- [OpenZeppelin Defender Sentinel](https://docs.openzeppelin.com/defender/sentinel) — 合约活动和交易监控
- [Forta Network](https://docs.forta.network/) — 去中心化链上监控网络
- [Alchemy Monitor](https://docs.alchemy.com/docs/alchemy-monitor) — Alchemy 的合约监控服务
- [Etherscan Event Logs](https://docs.etherscan.io/api-endpoints/logs) — Etherscan 事件日志 API
- [The Graph Substreams](https://thegraph.com/docs/en/substreams/) — 实时链上数据流处理
