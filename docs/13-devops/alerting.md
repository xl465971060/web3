# 告警系统

## 技术背景

收集了日志、部署了监控，但如果没人看到警报 = 白做。Web3 项目的告警系统需要做到：**在造成资金损失之前发现异常**。这比传统 SaaS 的要求高得多——SaaS 服务中断 5 分钟最多影响用户体验，Web3 合约被攻击 5 分钟可能清零所有资金。

一个有效的告警系统需要覆盖四个层面：链上（合约状态、交易）、链下（RPC 节点、索引器）、基础设施（数据库、消息队列）、业务（TVL、用户量、手续费收入）。同时需要告警分级、升级（escalation）、值班轮换机制。

## 解决的痛点

| 痛点 | 方案 |
|------|------|
| 告警被忽略（告警疲劳） | 严格分级，降噪 |
| 无人响应 | On-call 轮换 + 升级策略 |
| 告警信息不足 | 丰富的上下文 + Runbook 链接 |
| 告警通道单一 | 多渠道（PagerDuty/Slack/Email） |
| 无法追踪 | 告警 ticket 化，事后复盘 |

## 模块与 Demo

### 1. 告警分级体系

```typescript
// alerting/levels.ts
export enum AlertSeverity {
  CRITICAL = 'critical',   // 立即响应（< 5min），资金风险
  HIGH = 'high',           // 30min 内响应，服务降级
  MEDIUM = 'medium',       // 2h 内响应，性能异常
  LOW = 'low',             // 24h 内处理，非紧急
  INFO = 'info',           // 仅记录，无需响应
}

export enum AlertCategory {
  SECURITY = 'security',       // 安全事件（合约异常调用）
  FUNDS = 'funds',             // 资金相关（TVL 突变）
  AVAILABILITY = 'availability', // 服务可用性
  PERFORMANCE = 'performance',   // 性能退化
  DATA = 'data',               // 数据一致性
  INFRA = 'infrastructure',    // 基础设施
}

export interface AlertRule {
  name: string
  description: string
  severity: AlertSeverity
  category: AlertCategory
  // 降噪配置
  cooldownMinutes: number      // 冷却时间
  confirmationCount: number    // 需要连续触发 N 次才发告警
  // 升级策略
  escalateAfterMinutes: number // 多少分钟后升级到下一级
  escalateTo: string[]         // 升级目标（email/slack channel）
  // 静默时段
  silenceHours?: { start: number; end: number }[] // 非工作时间静默
  runbookUrl?: string          // 处理手册链接
}

// 生产级告警规则
const ALERT_RULES: AlertRule[] = [
  {
    name: 'vault-drain',
    description: 'Vault balance dropped by > 50% in 5 minutes',
    severity: AlertSeverity.CRITICAL,
    category: AlertCategory.FUNDS,
    cooldownMinutes: 10,
    confirmationCount: 2,  // 连续 2 次检测到才告警
    escalateAfterMinutes: 5,
    escalateTo: ['phone-call', 'cto'],
    runbookUrl: 'https://wiki.mydapp.io/runbooks/vault-drain',
  },
  {
    name: 'rpc-node-unreachable',
    description: 'Primary RPC node unreachable, failover to secondary',
    severity: AlertSeverity.HIGH,
    category: AlertCategory.AVAILABILITY,
    cooldownMinutes: 5,
    confirmationCount: 3,
    escalateAfterMinutes: 15,
    escalateTo: ['devops-oncall'],
  },
  {
    name: 'gas-price-extreme',
    description: 'Gas price > 500 Gwei',
    severity: AlertSeverity.MEDIUM,
    category: AlertCategory.PERFORMANCE,
    cooldownMinutes: 30,
    confirmationCount: 1,
    escalateAfterMinutes: 60,
    escalateTo: ['dev-channel'],
    silenceHours: [{ start: 2, end: 6 }], // 凌晨 2-6 点静默
  },
  {
    name: 'indexer-lag',
    description: 'Indexer > 50 blocks behind head',
    severity: AlertSeverity.HIGH,
    category: AlertCategory.DATA,
    cooldownMinutes: 10,
    confirmationCount: 2,
    escalateAfterMinutes: 20,
    escalateTo: ['devops-oncall'],
  },
]
```

### 2. Alertmanager 配置（Prometheus 生态）

```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/xxx'
  pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'

# 路由：根据标签决定发到哪个接收者
route:
  receiver: 'default'
  group_by: ['alertname', 'severity']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h

  routes:
    # Critical 告警 → PagerDuty（电话叫醒）
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      repeat_interval: 5m  # 未解决的 critical 每 5 分钟重复

    # High 告警 → Slack #oncall
    - match:
        severity: high
      receiver: 'slack-oncall'

    # 其他告警 → Slack #monitoring
    - match_re:
        severity: 'medium|low'
      receiver: 'slack-monitoring'

# 接收者
receivers:
  - name: 'default'
    slack_configs:
      - channel: '#monitoring'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}\n{{ end }}'

  - name: 'pagerduty-critical'
    pagerduty_configs:
      - routing_key: 'PD_KEY'
        severity: 'critical'
        description: '{{ .CommonAnnotations.description }}'
        client: 'Alertmanager'
        client_url: '{{ .CommonAnnotations.runbook_url }}'

  - name: 'slack-oncall'
    slack_configs:
      - channel: '#oncall'
        title: '🚨 {{ .GroupLabels.alertname }}'
        text: |
          *Severity:* {{ .CommonLabels.severity }}
          *Description:* {{ .CommonAnnotations.description }}
          *Runbook:* {{ .CommonAnnotations.runbook_url }}
        color: '{{ if eq .CommonLabels.severity "critical" }}danger{{ else }}warning{{ end }}'

  - name: 'slack-monitoring'
    slack_configs:
      - channel: '#monitoring'
        title: '{{ .GroupLabels.alertname }}'
        text: '{{ .CommonAnnotations.description }}'

# 抑制规则：如果 Vault 挂了，不发 Vault 内的子告警
inhibit_rules:
  - source_match:
      alertname: 'VaultDown'
    target_match_re:
      alertname: 'Vault.*'
    equal: ['instance']
```

### 3. 自定义告警引擎

```typescript
// alerting/engine.ts
import { EventEmitter } from 'events'

interface Alert {
  id: string
  rule: AlertRule
  message: string
  context: Record<string, any>
  timestamp: Date
  acknowledged: boolean
  resolved: boolean
}

class AlertEngine extends EventEmitter {
  private activeAlerts = new Map<string, Alert>()
  private alertHistory: Alert[] = []
  private confirmationCounters = new Map<string, number>()

  async evaluate(rule: AlertRule, condition: boolean, context: Record<string, any>) {
    if (!condition) return

    // 确认计数
    const currentCount = (this.confirmationCounters.get(rule.name) || 0) + 1
    this.confirmationCounters.set(rule.name, currentCount)

    if (currentCount < rule.confirmationCount) {
      return // 还没达到确认次数
    }

    // 检查冷却
    const lastAlert = this.activeAlerts.get(rule.name)
    if (lastAlert) {
      const cooldownMs = rule.cooldownMinutes * 60 * 1000
      if (Date.now() - lastAlert.timestamp.getTime() < cooldownMs) {
        return // 冷却中
      }
    }

    // 静默时段检查
    if (rule.silenceHours) {
      const hour = new Date().getHours()
      if (rule.silenceHours.some(s => hour >= s.start && hour < s.end)) {
        return
      }
    }

    // 创建告警
    const alert: Alert = {
      id: `${rule.name}-${Date.now()}`,
      rule,
      message: `[${rule.severity.toUpperCase()}] ${rule.name}: ${rule.description}`,
      context: {
        ...context,
        runbook: rule.runbookUrl,
        severity: rule.severity,
        category: rule.category,
      },
      timestamp: new Date(),
      acknowledged: false,
      resolved: false,
    }

    this.activeAlerts.set(rule.name, alert)
    this.alertHistory.push(alert)
    this.confirmationCounters.set(rule.name, 0)

    // 触发通知
    this.emit('alert', alert)

    // 升级计时器
    if (rule.escalateAfterMinutes > 0) {
      setTimeout(() => {
        const a = this.activeAlerts.get(rule.name)
        if (a && !a.acknowledged) {
          this.escalate(alert, rule.escalateTo)
        }
      }, rule.escalateAfterMinutes * 60 * 1000)
    }
  }

  private escalate(alert: Alert, channels: string[]) {
    this.emit('escalate', { alert, channels })
    // 升级到更高级别的通道
    if (channels.includes('phone-call')) {
      // 触发 PagerDuty 电话通知
      this.sendPhoneCall(alert)
    }
    if (channels.includes('cto')) {
      // 直接通知 CTO
      this.sendCTONotification(alert)
    }
  }

  acknowledge(alertId: string, acknowledgedBy: string) {
    const alert = [...this.activeAlerts.values()].find(a => a.id === alertId)
    if (alert) {
      alert.acknowledged = true
      this.emit('acknowledged', { alert, acknowledgedBy })
    }
  }

  resolve(ruleName: string) {
    const alert = this.activeAlerts.get(ruleName)
    if (alert) {
      alert.resolved = true
      this.activeAlerts.delete(ruleName)
      this.emit('resolved', alert)
    }
  }

  // 获取活跃告警（用于 Dashboard）
  getActiveAlerts(): Alert[] {
    return [...this.activeAlerts.values()]
  }

  // 获取告警统计（每日摘要）
  getDailySummary(): object {
    const today = new Date()
    today.setHours(0, 0, 0, 0)
    const todayAlerts = this.alertHistory.filter(
      a => a.timestamp >= today
    )

    return {
      total: todayAlerts.length,
      bySeverity: {
        critical: todayAlerts.filter(a => a.rule.severity === 'critical').length,
        high: todayAlerts.filter(a => a.rule.severity === 'high').length,
        medium: todayAlerts.filter(a => a.rule.severity === 'medium').length,
        low: todayAlerts.filter(a => a.rule.severity === 'low').length,
      },
      byCategory: {
        security: todayAlerts.filter(a => a.rule.category === 'security').length,
        funds: todayAlerts.filter(a => a.rule.category === 'funds').length,
        availability: todayAlerts.filter(a => a.rule.category === 'availability').length,
      },
      acknowledged: todayAlerts.filter(a => a.acknowledged).length,
      unresolved: todayAlerts.filter(a => !a.resolved).length,
    }
  }
}

export const alertEngine = new AlertEngine()
```

### 4. 值班轮换（On-call Rotation）

```yaml
# opsgenie/oncall-schedule.yaml
# 使用 OpsGenie / PagerDuty 管理值班

schedule:
  name: "Web3 On-Call"
  timezone: "UTC"
  
  rotations:
    - name: "Weekday Rotation"
      participants:
        - alice@mydapp.io  # Mon-Wed (UTC 0-24)
        - bob@mydapp.io    # Wed-Fri (UTC 0-24)
      
    - name: "Weekend Rotation"
      participants:
        - all@mydapp.io    # Round-robin

  escalation_policies:
    - name: "Standard Incident"
      steps:
        - delay: 0
          notify: ["oncall"]
        - delay: 15  # 15 分钟未响应
          notify: ["backup-oncall", "team-lead"]
        - delay: 30  # 30 分钟未响应
          notify: ["cto", "security-lead"]
```

### 5. 告警 Dashboard

```typescript
// API endpoint: GET /api/alerts/status
app.get('/api/alerts/status', async (req, res) => {
  const activeAlerts = alertEngine.getActiveAlerts()
  const dailySummary = alertEngine.getDailySummary()

  res.json({
    timestamp: new Date().toISOString(),
    activeAlertCount: activeAlerts.length,
    activeAlerts: activeAlerts.map(a => ({
      name: a.rule.name,
      severity: a.rule.severity,
      message: a.message,
      since: a.timestamp.toISOString(),
      acknowledged: a.acknowledged,
    })),
    dailySummary,
    healthStatus: activeAlerts.some(a => a.rule.severity === 'critical')
      ? 'unhealthy'
      : activeAlerts.some(a => a.rule.severity === 'high')
      ? 'degraded'
      : 'healthy',
  })
})
```

## 核心原理

### 告警系统的漏斗模型

告警管理的核心矛盾：**敏感度 vs 信噪比**。太敏感 → 告警疲劳；太迟钝 → 漏报关键事件。

```mermaid
graph TD
    RAW[原始指标<br/>(100K+ 数据点/天)] --> THRESHOLD[静态阈值过滤]
    THRESHOLD --> ANOMALY[异常检测<br/>(PromQL / ML)]
    ANOMALY --> DEDUP[去重 + 分组<br/>(Alertmanager)]
    DEDUP --> ROUTE[路由分发<br/>(按 severity / team)]
    ROUTE --> HUMAN[👤 人工响应]

    THRESHOLD -->|"假阳性"| NOISE[🔇 噪声]
    ANOMALY -->|"假阳性"| NOISE
    
    style RAW fill:#60a5fa,color:#000
    style HUMAN fill:#4ade80,color:#000
    style NOISE fill:#9ca3af,color:#000
```

### Web3 告警的分级策略

| 级别 | 触发条件 | 响应时间 | 通道 |
|------|---------|---------|------|
| P0 Critical | 合约资金异常流出 > $10K | 5 分钟 | PagerDuty + 电话 |
| P1 High | TVL 骤降 20% / Gas 异常 | 30 分钟 | Slack @channel |
| P2 Medium | RPC 延迟 > 2s / 索引器延迟 | 2 小时 | Slack 普通消息 |
| P3 Low | 非关键指标偏离 | 24 小时 | Email / Dashboard |

### Forta Bot 的实时检测原理

Forta 是 Web3 原生的威胁检测网络：
1. **Scan Node** 持续监听每个新区块和交易
2. **Detection Bot**（用户自定义逻辑）检查交易是否匹配攻击模式
3. 匹配时通过 Webhook 推送到 Alertmanager

## 面试核心

### Q1: 如何避免告警疲劳（Alert Fatigue）？
1. **严格分级**：只有真正需要人工响应的事件才发告警
2. **降噪**：冷却时间、确认计数、静默时段
3. **聚合**：同类告警合并为一组
4. **自动恢复**：判断条件消失自动 resolve，不要积累未处理告警
5. **定期审计**：每月 review 告警规则，删除不再需要的

### Q2: On-call 流程的关键要素？
1. **清晰的升级路径**：一级响应人 → 二级 → 管理者
2. **Runbook**：每个告警都有对应的处理手册
3. **时间承诺**：一级 5 分钟确认，二级 15 分钟
4. **补偿**：On-call 应有额外补偿（钱或调休）
5. **事后不追责**：On-call 值班出现的问题应该改进系统，而非责怪个人

### Q3: 合约安全告警的特殊考虑？
- **误报代价**：安全告警宁可信其有（宁可误报不能漏报）
- **响应速度**：MEV 攻击可能在 12 秒内完成（一个区块），告警必须足够快
- **自动化响应**：预置「紧急暂停」脚本（需预先签名 + 时间锁 + 多签审批）
- **分叉测试**：告警规则的逻辑需要在分叉环境测试

### Q4: 如何选择告警工具？
| 规模 | 推荐工具 |
|------|---------|
| 个人/小团队 | Grafana Alerting + Slack Webhook |
| 中型团队 | Prometheus + Alertmanager + PagerDuty |
| 大型团队 | PagerDuty/OpsGenie + 专业 SRE 团队 |
| Web3 特有 | Tenderly Alerts + Forta + OpenZeppelin Defender |

## 参考资料

- [PagerDuty 文档](https://support.pagerduty.com/docs) — 事件管理和告警平台
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/) — Grafana 内置告警系统
- [Opsgenie 文档](https://docs.opsgenie.com/docs) — Atlassian 告警管理平台
- [Alertmanager (Prometheus)](https://prometheus.io/docs/alerting/latest/alertmanager/) — Prometheus 告警管理器
- [Better Stack (Better Uptime)](https://betterstack.com/docs/) — 网站监控和告警服务
- [Tenderly Alerts](https://docs.tenderly.co/alerts) — 链上事件实时告警配置
