# CSS 语言基础：Web3 dApp 样式工程化

## 背景与痛点

CSS 是 Web 视觉呈现的基石。在 Web3 dApp 开发中，CSS 不只是"让界面好看"——它直接影响用户体验、品牌可信度和转化率：

- **dApp 的"信任感"设计**：传统金融 App 花费数十年打磨 UI 以建立用户信任，DeFi dApp 只有几秒——颜色、间距、动画的精致度直接影响用户是否敢"连接钱包"
- **暗黑模式是刚需不是偏好**：加密社区的暗黑模式使用率远高于传统应用——DeFi 用户深夜交易频繁，暗黑模式减少眼疲劳。但实现不当的暗黑模式会破坏品牌一致性
- **多设备适配挑战**：dApp 用户从 4K 桌面到 375px 手机都可能在操作——MetaMask Mobile 的内置浏览器、Telegram Mini App、Twitter 内嵌预览，每个都有独特的视口约束
- **CSS 工程化的滞后**：Tailwind CSS 解决了原子化样式的痛点，但 dApp 中频繁的状态切换（连接中/已连接/交易确认中/失败）需要合理的 CSS 架构，否则会变成 class 地狱

本文按照**背景 → 模块 → 原理 → 面试**的结构，覆盖选择器、盒模型、布局系统、响应式、动画、CSS 变量与暗黑模式，以及浏览器渲染原理。

## 学习路线图

```mermaid
graph TD
    A["选择器与优先级<br/>权重计算"] --> B["盒模型<br/>content-box vs border-box"]
    B --> C["布局系统<br/>Flexbox + Grid"]
    C --> D["响应式设计<br/>媒体查询/移动优先"]
    D --> E["CSS 变量<br/>暗黑模式"]
    E --> F["动画与过渡<br/>微交互"]
    F --> G["工程化<br/>Tailwind/Modules"]
    
    B --> B1["margin 塌陷"]
    B --> B2["BFC"]
    C --> C1["一维 vs 二维"]
    C --> C2["dApp 场景"]
    D --> D1["prefers-color-scheme"]
    E --> E1["设计令牌"]
    G --> G1["浏览器渲染流水线"]
    
    style A fill:#7c3aed,color:#fff
    style C fill:#f59e0b,color:#000
    style G fill:#4ade80,color:#000
```

> 学习路线：选择器/优先级 → 盒模型（content-box/border-box/margin 塌陷）→ 布局系统（Flexbox 一维 / Grid 二维）→ 响应式设计（媒体查询/移动优先）→ CSS 变量/暗黑模式 → 动画/微交互 → 工程化（浏览器渲染流水线/Tailwind）。

## 核心模块

### 1. 选择器与优先级 — 权重计算法则

```css
/* CSS 选择器优先级用 4 位数权重（a, b, c, d）表示 */

/* (0, 0, 0, 0) — 通配符 */
* { box-sizing: border-box; }

/* (0, 0, 0, 1) — 元素选择器 / 伪元素 */
button { cursor: pointer; }
.wallet-status::before { content: "●"; }

/* (0, 0, 1, 0) — 类选择器 / 属性选择器 / 伪类 */
.btn-primary { background: #7c3aed; }
[data-chain="ethereum"] { color: #627eea; }
.wallet-btn:hover { opacity: 0.9; }

/* (0, 1, 0, 0) — ID 选择器 */
#app-root { min-height: 100vh; }

/* (1, 0, 0, 0) — 内联样式（style 属性） */
/* <button style="background: red"> */

/* ── 权重计算示例 ── */
/* .token-list li.active        → (0, 0, 2, 1) → 权重 21 */
/* .token-list .token-item      → (0, 0, 2, 0) → 权重 20 */
/* #wallet-panel .balance       → (0, 1, 1, 0) → 权重 110 */
/* #wallet-panel > .balance     → (0, 1, 1, 0) → 权重 110（> 不增加权重）*/

/* ── !important — 核武器级别 ── */
/* 破坏级联规则，优先级高于一切（包括内联样式） */
.error-message {
  color: #ef4444 !important; /* 慎用！ */
}
/* !important 使用原则：
   1. 只在覆盖第三方库样式时使用
   2. 永远不用在自定义组件中
   3. 如果用了 !important，考虑重构选择器结构 */
```

#### 权重速查表

| 选择器 | 权重 (a,b,c,d) | 数值表示 | 示例 |
|--------|---------------|---------|------|
| `!important` | — | ∞ | `color: red !important` |
| 内联样式 | (1,0,0,0) | 1000 | `<div style="...">` |
| ID | (0,1,0,0) | 100 | `#container` |
| 类/属性/伪类 | (0,0,1,0) | 10 | `.btn`, `[type]`, `:hover` |
| 元素/伪元素 | (0,0,0,1) | 1 | `div`, `::before` |
| 通配符 | (0,0,0,0) | 0 | `*` |
| 继承 | — | 低于一切 | `color` from parent |

### 2. 盒模型 — content-box vs border-box

```css
/* ── content-box（默认）── */
/* width/height 只包含内容区，padding 和 border 额外计算 */
.content-box-demo {
  box-sizing: content-box; /* 默认值 */
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
  /* 实际占用宽度：200 + 20*2 + 5*2 = 250px */
}

/* ── border-box（推荐）── */
/* width/height 包含 content + padding + border */
.border-box-demo {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
  /* 实际占用宽度：200px（内容区自动缩小为 150px） */
}

/* ── 全局重置（几乎所有项目都应该做）── */
*, *::before, *::after {
  box-sizing: border-box;
}
/* 这样 100% 宽度就是 100%，不需要心算 padding 和 border */
```

#### Margin 塌陷（Margin Collapse）

```css
/* 垂直方向相邻元素的 margin 会塌陷（取较大值而非相加） */
.card-1 { margin-bottom: 30px; }
.card-2 { margin-top: 20px; }
/* 两者间距 = max(30px, 20px) = 30px，不是 50px */

/* 父元素和第一个/最后一个子元素也会塌陷 */
.parent {
  margin-top: 40px;
  /* 没有 padding/border 隔离 */
}
.child {
  margin-top: 20px;
}
/* .child 的 margin-top 会"穿透"到 .parent 外面 */
/* 最终顶部间距 = max(40px, 20px) = 40px */

/* ── 防止 margin 塌陷的方法 ── */
/* 1. 使用 padding 代替 margin */
.parent-safe { padding-top: 40px; }

/* 2. 触发 BFC（块级格式化上下文）*/
.parent-bfc {
  overflow: hidden; /* 或 display: flow-root */
  /* margin 不会穿透 BFC 边界 */
}

/* 3. 添加透明边框 */
.parent-border {
  border-top: 1px solid transparent;
}

/* 4. 使用 Flexbox/Grid（子元素 margin 不塌陷）*/
.parent-flex {
  display: flex;
  flex-direction: column;
}
```

### 3. Flexbox 与 Grid — 布局系统对比

#### Flexbox —— 一维布局

```css
/* Flexbox：沿主轴（row/column）排列，适合组件内部布局 */
.wallet-connector {
  display: flex;
  flex-direction: column;   /* 主轴方向 */
  align-items: center;       /* 交叉轴对齐 */
  gap: 16px;                 /* 子元素间距（替代 margin 的现代方案）*/
}

/* ── flex 属性速查 ── */
.token-row {
  display: flex;
  justify-content: space-between; /* 两端对齐 */
  align-items: center;            /* 垂直居中 */
}

.token-icon {
  flex: 0 0 32px; /* flex-grow: 0, flex-shrink: 0, flex-basis: 32px */
  /* 固定宽度，不伸缩 */
}

.token-name {
  flex: 1; /* flex-grow: 1, flex-shrink: 1, flex-basis: 0% */
  /* 占据剩余空间 */
}

.token-balance {
  flex: 0 0 auto; /* 不伸缩，根据内容宽度 */
}

/* ── flex-wrap：多行处理 ── */
.chain-selector {
  display: flex;
  flex-wrap: wrap;   /* 超出宽度时换行 */
  gap: 8px;
}
```

#### Grid —— 二维布局

```css
/* Grid：同时控制行和列，适合页面级布局 */
.dapp-layout {
  display: grid;
  grid-template-columns: 240px 1fr 320px; /* 左侧栏 | 主内容 | 右侧面板 */
  grid-template-rows: 64px 1fr;           /* 顶栏 | 内容区 */
  grid-template-areas:
    "header  header  header"
    "sidebar main    panel";
  height: 100vh;
}

.dapp-header  { grid-area: header; }
.dapp-sidebar { grid-area: sidebar; }
.dapp-main    { grid-area: main; overflow-y: auto; }
.dapp-panel   { grid-area: panel; }

/* ── Grid 高级技巧 ── */
/* 响应式网格（自动填充，无需媒体查询）*/
.token-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}
/* 每个卡片最小 280px，自动填充列数，剩余空间均分 */

/* 隐式行控制 */
.token-grid {
  grid-auto-rows: minmax(120px, auto);
  /* 自动创建的行最小 120px，内容多时自动扩展 */
}

/* 子元素跨列/行 */
.hero-banner {
  grid-column: 1 / -1; /* 从第 1 列到最后一列（占满整行）*/
}

/* 不用指定具体行/列的自动放置 */
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  /* 子元素自动从左到右、从上到下排列 */
}
```

#### Flexbox vs Grid 选择决策

| 维度 | Flexbox | CSS Grid |
|------|---------|----------|
| 布局方向 | **一维**（行或列） | **二维**（行与列同时） |
| 使用场景 | 导航栏、卡片内部、按钮组 | 页面布局、仪表盘、表单网格 |
| 内容优先 vs 布局优先 | 内容优先（内容尺寸驱动布局） | 布局优先（先定义网格，内容填入） |
| 对齐控制 | `justify-content`（主轴）<br/>`align-items`（交叉轴） | `justify-content` + `align-content`（网格整体）<br/>`justify-items` + `align-items`（网格单元内） |
| 响应式 | 需 `flex-wrap` + 媒体查询 | `auto-fill`/`auto-fit` 天然响应式 |
| 浏览器支持 | IE11+（部分前缀） | IE11 仅 `-ms-` 前缀，现代浏览器全支持 |
| dApp 典型场景 | Token 列表行、钱包按钮组、Chain 选择器 | dApp 整体布局、Swap 表单、仪表盘卡片网格 |

### 4. 响应式设计 — 移动端优先

```css
/* ── 移动端优先（Mobile First）策略 ── */
/* 基础样式 = 移动端样式 → min-width 向上覆盖 */

/* 基础：移动端（< 768px） */
.dapp-container {
  padding: 16px;
  max-width: 100%;
}

.swap-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* 平板（≥ 768px） */
@media (min-width: 768px) {
  .dapp-container {
    padding: 24px;
    max-width: 720px;
    margin: 0 auto;
  }
}

/* 桌面（≥ 1024px） */
@media (min-width: 1024px) {
  .dapp-container {
    padding: 32px;
    max-width: 960px;
  }

  .swap-form {
    flex-direction: row;
    align-items: flex-start;
  }
}

/* 大屏（≥ 1440px） */
@media (min-width: 1440px) {
  .dapp-container {
    max-width: 1200px;
  }
}

/* ── dApp 特殊适配 ── */

/* 1. MetaMask Mobile 内置浏览器：100vh 不等于可见区域 */
.dapp-page {
  min-height: 100vh;
  min-height: 100dvh; /* dvh = dynamic viewport height，跟随浏览器工具栏变化 */
}

/* 2. 移动端安全区域（iPhone 刘海屏） */
.dapp-bottom-nav {
  padding-bottom: env(safe-area-inset-bottom, 16px);
}

/* 3. 小屏设备的交易确认弹窗 */
@media (max-width: 480px) {
  .transaction-confirm {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    border-radius: 16px 16px 0 0;
    /* 底部抽屉式，手势友好 */
  }
}

/* 4. 触摸目标最小 44x44px（Apple HIG） */
.connect-wallet-btn {
  min-height: 44px;
  min-width: 44px;
  padding: 12px 24px;
}
```

### 5. CSS 变量与暗黑模式

```css
/* ── 设计令牌（Design Tokens）体系 ── */
:root {
  /* 颜色令牌 */
  --color-primary: #7c3aed;
  --color-primary-hover: #6d28d9;
  --color-success: #22c55e;
  --color-warning: #f59e0b;
  --color-error: #ef4444;

  /* 语义颜色 */
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-tertiary: #f1f5f9;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-tertiary: #94a3b8;
  --border-color: #e2e8f0;

  /* 间距令牌 */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;

  /* 圆角令牌 */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* 阴影令牌 */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);

  /* 过渡令牌 */
  --transition-fast: 150ms ease;
  --transition-normal: 250ms ease;
}

/* ── 暗黑模式 ── */
/* 方式 1：prefers-color-scheme（跟随系统） */
@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #0f172a;
    --bg-secondary: #1e293b;
    --bg-tertiary: #334155;
    --text-primary: #f1f5f9;
    --text-secondary: #94a3b8;
    --text-tertiary: #64748b;
    --border-color: #334155;

    --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
  }
}

/* 方式 2：手动切换（data 属性）—— 用户可以主动选择 */
[data-theme="dark"] {
  --bg-primary: #0f172a;
  --bg-secondary: #1e293b;
  --bg-tertiary: #334155;
  --text-primary: #f1f5f9;
  --text-secondary: #94a3b8;
  --text-tertiary: #64748b;
  --border-color: #334155;
}

[data-theme="light"] {
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --text-primary: #0f172a;
  /* ... */
}

/* ── 使用变量 ── */
.dapp-card {
  background: var(--bg-primary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: var(--space-lg);
  box-shadow: var(--shadow-sm);
  transition: box-shadow var(--transition-fast);
}

.dapp-card:hover {
  box-shadow: var(--shadow-md);
}

.btn-primary {
  background: var(--color-primary);
  color: white;
  padding: var(--space-sm) var(--space-lg);
  border-radius: var(--radius-full);
  transition: background var(--transition-fast);
}

.btn-primary:hover {
  background: var(--color-primary-hover);
}
```

#### 暗黑模式的链上特殊考虑

```css
/* 链 Logo 在暗黑模式下的处理 */
.chain-logo {
  /* SVG 图标需要适配——用 CSS filter 反色 */
}

@media (prefers-color-scheme: dark) {
  /* 方式 1：用 filter 反色（简单粗暴，适合单色图标）*/
  .chain-logo--invertible {
    filter: invert(1) brightness(2);
  }

  /* 方式 2：切换不同颜色的 SVG（最佳方案）*/
  .chain-logo {
    background-image: var(--chain-logo-url);
    /* 暗黑模式变量覆盖时指向不同 SVG 资源 */
  }
}

/* 交易状态指示（需要高对比度） */
.tx-pending { color: var(--color-warning); }  /* 暗黑下黄色需要更亮 */
.tx-confirmed { color: var(--color-success); } /* 暗黑下绿色需要更亮 */
.tx-failed { color: var(--color-error); }      /* 暗黑下红色需要更亮 */

/* ⚠️ 避免纯黑/纯白背景 */
@media (prefers-color-scheme: dark) {
  :root {
    --bg-primary: #0f172a; /* 不是 #000000 — 纯黑对比度过高伤眼 */
    --text-primary: #f1f5f9; /* 不是 #ffffff — 纯白文字在暗黑下刺眼 */
  }
}
```

### 6. 动画与过渡 — dApp 中的微交互

```css
/* ── transition：属性变化的平滑过渡 ── */

/* 按钮悬停 */
.wallet-btn {
  background: var(--color-primary);
  transform: scale(1);
  transition: transform 150ms ease, background 200ms ease, box-shadow 200ms ease;
}
.wallet-btn:hover {
  transform: scale(1.02);
  box-shadow: 0 4px 12px rgba(124, 58, 237, 0.3);
}
.wallet-btn:active {
  transform: scale(0.98); /* 按下反馈 */
}

/* 交易状态脉冲 */
@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 0 0 rgba(245, 158, 11, 0.4); }
  50%      { box-shadow: 0 0 0 8px rgba(245, 158, 11, 0); }
}

.tx-pending-indicator {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--color-warning);
  animation: pulse-glow 2s ease-in-out infinite;
}

/* 加载骨架屏 */
@keyframes shimmer {
  0%   { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

.skeleton {
  background: linear-gradient(
    90deg,
    var(--bg-secondary) 25%,
    var(--bg-tertiary) 50%,
    var(--bg-secondary) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}

/* ── 入场/出场动画 ── */
@keyframes slide-up {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-overlay {
  animation: fade-in 200ms ease;
}

.modal-content {
  animation: slide-up 300ms ease;
}

/* ── 性能优化：只动画 transform 和 opacity ── */
/* ✅ 高性能属性（只触发 composite，不触发 reflow/repaint）*/
.performant-animation {
  transition: transform 300ms ease, opacity 300ms ease;
}

/* ❌ 低性能属性（触发 reflow） */
.slow-animation {
  /* transition: width 300ms, height 300ms, left 300ms; — 全部触发 reflow */
  /* 替代方案：用 transform: scale() 代替 width/height 变化 */
}
```

### 7. 浏览器渲染流水线与 BFC

#### 渲染流水线

```mermaid
graph LR
    A["DOM + CSSOM<br/>解析"] --> B["Render Tree<br/>渲染树构建"]
    B --> C["Layout<br/>布局（Reflow）"]
    C --> D["Paint<br/>绘制（Repaint）"]
    D --> E["Composite<br/>合成"]

    style C fill:#f59e0b,color:#000
    style D fill:#f59e0b,color:#000
    style E fill:#4ade80,color:#000
```

> 浏览器渲染流水线：DOM + CSSOM → 渲染树 → Layout（计算位置和尺寸）→ Paint（填充像素）→ Composite（分层合并）。`transform` 和 `opacity` 只触发 Composite 阶段，是高性能动画的关键。

```css
/* 三个阶段的开销对比 */

/* ❌ Layout（Reflow）：改变几何属性，开销最大 */
/* width, height, padding, margin, left, top, font-size ... */
.element { width: 200px; } /* → 触发 reflow → repaint → composite */

/* ⚠️ Paint Only：改变颜色/阴影，不改变布局 */
/* color, background, box-shadow, border-color ... */
.element { color: red; } /* → 跳过 reflow → repaint → composite */

/* ✅ Composite Only：只改变合成属性，GPU 加速 */
/* transform, opacity */
.element { transform: translateX(10px); } /* → 跳过 reflow/repaint → composite */

/* ── 强制 GPU 加速 ── */
.gpu-accelerated {
  will-change: transform; /* 提前告知浏览器，创建独立合成层 */
  /* ⚠️ 不要滥用 will-change — 每个合成层都消耗 GPU 内存 */
}
```

#### BFC（Block Formatting Context，块级格式化上下文）

BFC 是 CSS 布局中的一个独立渲染区域，它决定了块级盒子的布局以及浮动元素的交互方式。

```css
/* BFC 的创建方式（任一条即可）： */
/* 1. 根元素 <html> */
/* 2. float 不为 none */
/* 3. position: absolute / fixed */
/* 4. display: inline-block / flex / grid / flow-root */
/* 5. overflow 不为 visible（hidden / auto / scroll）*/

/* ── BFC 三大作用 ── */

/* 1. 清除浮动（Clearfix 的现代替代） */
.float-container {
  /* overflow: hidden;  旧方法——可能裁切内容 */
  display: flow-root;  /* 现代方法——纯粹触发 BFC，无副作用 */
}
.float-container .floated-child {
  float: left;
  /* 父容器会包裹浮动子元素 */
}

/* 2. 防止 margin 塌陷 */
.bfc-parent {
  display: flow-root;
  /* 子元素的 margin 不会穿透到外部 */
}

/* 3. 阻止浮动元素覆盖 */
.aside {
  float: left;
  width: 200px;
}
.main-content {
  overflow: hidden; /* 触发 BFC——不会被 .aside 覆盖 */
  /* 不使用 BFC 时，.main-content 的文字会环绕 .aside */
}
```

## 面试痛点与核心逻辑

### Q1：什么场景用 Flexbox，什么场景用 Grid？

**核心逻辑**：Flexbox 是一维布局（单行或单列），适合**组件级别**：导航栏、按钮组、Token 行、表单项。Grid 是二维布局（同时控制行和列），适合**页面级别**：整体布局、仪表盘、Swap 表单的网格排列。判断方法：如果你在纠结"这一行怎么排列"，用 Flexbox；如果你在纠结"整个页面的行和列怎么划分"，用 Grid。两者可以嵌套——页面用 Grid 划分区域，每个区域内部用 Flexbox 排列内容。

### Q2：解释 BFC 是什么，以及它的三个主要用途

**核心逻辑**：BFC（块级格式化上下文）是一个独立的布局环境——BFC 内的元素布局不会影响外部元素，外部的浮动也不会穿透 BFC。三个主要用途：(1) **包裹浮动子元素**——父容器触发 BFC 后能计算浮动子元素的高度（替代 clearfix）；(2) **防止 margin 塌陷**——BFC 边界阻止子元素的 margin 穿透到父元素外面；(3) **自适应两栏布局**——左侧固定宽度的浮动元素 + 右侧 `overflow:hidden` 的 BFC 块，实现右侧自动填满剩余空间。现代最佳实践：用 `display: flow-root` 创建 BFC——它只触发 BFC 而无其他副作用（不像 `overflow: hidden` 可能裁切内容）。

### Q3：`rem`、`em`、`px` 的区别和各自使用场景？

**核心逻辑**：`px` 是绝对单位，固定像素，适合边框（`border: 1px`）、精确间距。`em` 相对于**父元素**的 `font-size`，会级联放大——嵌套元素层层叠加，适合组件内部与文本流相关的间距（图标与文字对齐）。`rem` 相对于**根元素 `<html>`** 的 `font-size`，不会级联——适合全局间距、字体大小，响应式缩放只需修改一次根字体大小。Web3 dApp 推荐：间距用 `rem`（全局一致性），字体用 `rem`（可访问性——用户调整浏览器默认字体大小时自动适配），边框用 `px`（保持清晰）。

```css
html { font-size: 16px; }          /* 1rem = 16px */
h1 { font-size: 2rem; }            /* 32px */
.card { padding: 1.5rem; }         /* 24px */
.card .title { font-size: 0.875em; } /* 父元素(.card)继承根大小 → 14px */
.border { border: 1px solid; }     /* px 精确，不变 */
```

### Q4：如何实现 dApp 的暗黑模式？`prefers-color-scheme` vs 手动切换？

**核心逻辑**：三种方案递进：(1) **纯 `prefers-color-scheme`**：CSS 媒体查询自动跟随系统，最简单但用户无法在 dApp 内切换；(2) **纯手动切换**：`<html data-theme="dark|light">` + JS toggle，用户可控但不跟随系统初始偏好；(3) **三态切换（推荐）**：`"system" | "light" | "dark"`。默认读取 `prefers-color-scheme` 作为初始值，`localStorage` 存储用户选择。`"system"` 时跟随 `matchMedia('(prefers-color-scheme: dark)')` 的 change 事件实时响应。实现技巧：所有颜色用 CSS 变量（`--bg-primary` 等），暗黑/明亮模式只修改变量值。避免在组件中写死颜色——那会让暗黑模式变成噩梦级的重构。链上 Logo 在暗黑下需要独立适配：用 CSS `filter: invert()` 或切换 SVG 资源 URL。

## 参考资料

- [MDN: CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) — CSS 官方文档，包含所有属性和选择器参考
- [CSS Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) — Flexbox 图解指南
- [CSS Tricks: A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) — Grid 图解指南
- [web.dev: Responsive Design](https://web.dev/learn/design/) — Google 响应式设计教程
- [prefers-color-scheme Spec](https://drafts.csswg.org/mediaqueries-5/#prefers-color-scheme) — CSS 媒体查询第 5 级规范
- [CSS Custom Properties (Variables)](https://drafts.csswg.org/css-variables/) — CSS 变量规范
- [BFC — MDN](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Block_formatting_context) — 块级格式化上下文详解
- [Rendering Performance](https://web.dev/rendering-performance/) — Google 浏览器渲染性能指南
- [Can I Use](https://caniuse.com/) — CSS 特性浏览器兼容性查询
- [Tailwind CSS](https://tailwindcss.com/) — 原子化 CSS 框架（Web3 dApp 最主流选择）
