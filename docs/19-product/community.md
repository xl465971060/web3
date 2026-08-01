# 社区运营（Discord / Telegram / Twitter / 治理论坛 / KOL）

## 背景与痛点

Web3 项目的社区不是"支持团队"——社区就是产品本身。协议的去中心化程度取决于社区的参与度：治理提案谁来讨论？技术讨论在哪儿发生？新用户谁在回答？没有活跃的社区，DAO 只是一串智能合约。

核心痛点：**(1) 平台碎片化**——Discord 管日常、Telegram 管公告和交易讨论、Twitter 管宣传和叙事、治理论坛管提案——运营团队需要在 5 个平台间切换，信息孤岛严重；**(2) 机器人/Spam**——Web3 的 Discord 和 Telegram 是 scam 的重灾区（假客服、钓鱼链接），社区 trust 极易被破坏；**(3) 代币化的社区激励**——用代币激励社区贡献确实提高了活跃度，但也吸引了"为钱而来"的贡献者，质量堪忧；**(4) KOL 营销的不确定性**——花 $10K 请 KOL 发推，得到 100K 曝光但 0 转化。怎么衡量 KOL ROI？

## 核心模块

### 1. Discord 社区架构

```yaml
# Discord 频道设计
categories:
  - name: "WELCOME"
    channels:
      - "👋 welcome"          # 新用户引导
      - "📜 rules"            # 社区规则
      - "🔗 official-links"   # 官网/合约/文档
  
  - name: "PROTOCOL"
    channels:
      - "📢 announcements"    # 官方公告（仅管理员）
      - "💬 general"          # 日常讨论
      - "❓ support"          # 技术支持
      - "🐛 bug-reports"      # Bug 提交
  
  - name: "GOVERNANCE"
    channels:
      - "📝 proposals"        # 提案讨论
      - "🗳️ temperature-check" # 温度检查投票
      - "🔒 delegates-only"   # 代表专属
  
  - name: "DEVELOPERS"
    channels:
      - "📚 docs-discussion"  # 文档讨论
      - "💻 smart-contracts"  # 合约开发
      - "🔌 integrations"     # 集成讨论
      - "🛠️ dev-support"      # 开发者支持

roles:
  - name: "Core Team"
    permissions: [admin]
  - name: "Moderator"
    permissions: [manage_messages, kick, ban]
  - name: "Contributor"
    permissions: [speak_in_gov_channels]
  - name: "OG"
    permissions: [special_emoji, early_access]
```

```typescript
// Discord Bot：自动化和安全
import { Client, GatewayIntentBits } from 'discord.js'

const client = new Client({
  intents: [GatewayIntentBits.Guilds, GatewayIntentBits.GuildMessages],
})

// 自动 Anti-Scam
client.on('messageCreate', async (message) => {
  // 检测钓鱼链接
  const scamPatterns = [
    /airdrop.*claim.*now/i,
    /urgent.*connect.*wallet/i,
    /free.*mint.*click/i,
    /http:\/\/.*discord.*gift/i,
  ]
  
  for (const pattern of scamPatterns) {
    if (pattern.test(message.content)) {
      await message.delete()
      // 如果来自新账户，自动 ban
      if (Date.now() - message.member.joinedTimestamp < 86400000) {
        await message.member.ban({ reason: 'Potential scam' })
      }
    }
  }
  
  // 自动回答 FAQ
  if (message.content.includes('contract address')) {
    await message.reply(`Official contract: ${CONTRACT_ADDRESS}`)
  }
})
```

### 2. Telegram 运营

```python
# Telegram Bot：社区管理
from telegram import Bot, Update
from telegram.ext import Application, CommandHandler, MessageHandler

# 自动回复 + 防 spam
async def handle_message(update: Update, context):
    text = update.message.text.lower()
    
    # 检测 scam 关键词
    scam_keywords = ['airdrop', 'claim', 'free', 'giveaway', 'urgent']
    if any(kw in text for kw in scam_keywords):
        user_id = update.effective_user.id
        join_date = update.effective_user.joined_date
        
        # 新用户 + scam 关键词 = 自动限制
        if (datetime.now() - join_date).days < 1:
            await context.bot.restrict_chat_member(
                chat_id, user_id, 
                permissions=no_send_permissions
            )
            await update.message.delete()

# 定时公告
async def daily_update(context):
    metrics = fetch_protocol_metrics()
    await context.bot.send_message(
        chat_id=CHANNEL_ID,
        text=f"""Daily Protocol Update:
TVL: ${metrics.tvl:,.0f}
24h Volume: ${metrics.volume:,.0f}
Active Users: {metrics.dau:,}
"""
    )
```

### 3. Twitter 策略

```markdown
## Twitter 内容策略

### 内容类型比例
- 40% 教育内容（教程、解释、行业分析）
- 30% 产品更新（新功能、里程碑）
- 20% 社区互动（AMA、投票、UGC）
- 10% Meme / 文化内容

### 发布频率
- 教育 thread: 2x/周
- 产品更新: 按需
- 社区互动: 1x/天
- Meme: 2-3x/周

### 增长技巧
- 与互补协议互相转推
- 参与行业热门话题（但不要硬蹭）
- 用 thread 展示深度而非单条推
- 分享数据而非观点（链上数据 > 主观判断）
```

### 4. 治理论坛结构

```markdown
# 治理论坛分类

## 📋 提案流程
1. [RFC] - Request for Comment（非正式讨论，至少 5 天）
2. [TEMP CHECK] - Snapshot 温度检查（5 天投票期）
3. [PROPOSAL] - 正式提案（含可执行代码）
4. [PASSED/REJECTED] - 投票结果

## 📂 板块
- 🏛️ Protocol Proposals（协议参数变更）
- 💰 Treasury Proposals（资金分配）
- 🔒 Security Proposals（安全相关）
- 🌐 Ecosystem Proposals（生态合作）
- ⚙️ Meta-Governance（治理本身的改进）

## 📝 提案模板
---
Title: [PROPOSAL] Increase swap fee to 0.05%
Author: @delegate_name
Status: TEMP CHECK
Created: 2024-01-15

## Summary
提议将 swap fee 从 0.01% 提高到 0.05%

## Motivation
当前 0.01% 的手续费不足以支撑金库可持续运营...

## Specification
- 将 `swapFee` 参数从 10 (0.01%) 修改为 50 (0.05%)
- 不影响现有 LP 的 accrued fees
- 通过 Governor.execute() 执行

## Pros & Cons
### Pros
- 金库年收入从 $1M 增加到 $5M
- 可持续支持 3 个全职开发者

### Cons
- 短期可能导致交易量下降 10-20%
- 用户可能迁移到竞争对手

## Implementation
[链接到 GitHub PR 或 on-chain proposal]
```

## 核心原理

### Web3 社区的生命周期

Web3 社区不是简单的"用户群"，而是**协议的共同所有者**——这改变了社区运营的一切：

```mermaid
graph TD
    BUILD["🔨 建设者阶段<br/>10-100 人<br/>核心团队 + 早期贡献者"] --> EARLY["🌱 早期社区<br/>100-1K 人<br/>Discord/电报群"]
    EARLY --> GROWTH["📈 增长期<br/>1K-10K 人<br/>代币分发 + 治理启动"]
    GROWTH --> MATURE["🏛️ 成熟期<br/>10K-100K+ 人<br/>DAU 治理 + 子社区"]
    MATURE --> DECENTRAL["🌐 完全去中心化<br/>社区自治"]

    style BUILD fill:#60a5fa,color:#000
    style MATURE fill:#fbbf24,color:#000
    style DECENTRAL fill:#4ade80,color:#000
```

### 社区激励的层次

| 层次 | 激励 | 适用阶段 | 风险 |
|------|------|----------|------|
| L1: 归属感 | 角色/徽章/认可 | 所有阶段 | 需真诚，不能有价无实 |
| L2: 治理权 | 投票/提案权 | 有代币后 | 大户垄断 |
| L3: 经济激励 | 代币/空投/赏金 | 增长期 | 吸引投机者而非建设者 |
| L4: 所有权 | 协议收入分成 | 成熟期 | 合规风险 |

核心原则：**经济激励吸引人，但文化和使命留住人**。最好的社区是"用户愿意无偿贡献"的社区。

## 面试痛点与核心逻辑

**Q: Discord vs Telegram 各用于什么？**
- Discord: 结构化社区（多频道、角色、深度讨论）、开发者社区
- Telegram: 实时性（行情讨论、快速公告）、亚洲用户习惯
- 推荐：Discord 做主社区 + Telegram 做镜像/亚洲社区

**Q: 如何衡量社区健康度？**
- 活跃度：DAU/MAU 比（Discord 日活/月活）
- 流动性：每日新成员 vs 退群数
- 转化率：社区成员 -> 治理论坛活跃者 -> 投票者
- 情感分析：消息的情绪正负比

**Q: KOL 合作如何衡量 ROI？**
- 使用专属 referral link / code
- 对比发布前后的链上活动数据
- 定性指标：推文质量、评论互动质量（非机器人评论）

**核心逻辑**：社区运营 = 结构（Discord 频道设计）+ 自动化（Anti-scam bot）+ 内容策略（教育 > 宣传）+ 治理流程（RFC -> Temp Check -> Proposal）。

## 参考资料

- [Discord 开发者文档](https://discord.com/developers/docs) — Discord 开发者 API 和 Bot 开发
- [Guild.xyz 文档](https://docs.guild.xyz/) — 基于代币和 NFT 的角色权限管理
- [Telegram Bot API](https://core.telegram.org/bots/api) — Telegram 机器人开发 API
- [Commonwealth 文档](https://docs.commonwealth.im/) — Web3 社区治理和讨论平台
- [Collab.Land 文档](https://docs.collab.land/) — 基于代币的社区访问管理
- [Orbis: 去中心化社交](https://docs.orbis.club/) — Web3 去中心化社交协议
