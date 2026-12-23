---
title: "暗色主视觉的表面重构：把纸边换成有层次的石墨"
slug: "nforce-jiraassist-dark-surface-redesign"
date: 2026-12-23T15:30:00+08:00
lastmod: 2026-12-23T15:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "UI 设计", "工程实践", "nForce"]
summary: "finesse-ui 的 Design Read 被选了「暗色主视觉、只重构表面」后做了第一轮 surface redesign：保留观察表与三色纪律，重排表面层级、圆角、柔和阴影、rail、控件与表格，并记录了 finesse 的构建坐标。"
showToc: true
---

上一轮按 impeccable 收掉了信息密度；这次换了 finesse-ui 重新做一次 UI redesign。Design Read 里给了两条「Not right?」：浅色暖纸工作区或暗色主视觉只重构表面。用户选了后者：**暗色不动，只重做表面语言。**

所以没有改页面结构、没有动任何 id、数据口径或交互行为，只重写了 `styles/tailwind.css` 的表面层和 10 个页面的标题字号/少量文案。

## 一、新的表面层级：page → card → well/field

旧版的暗色是「同一张近黑纸 + 4px 硬边 + 无阴影」。新版按 product register 的暗色规则重排：

| 层 | 旧 | 新 |
|---|---|---|
| page 底色 | 17.5% / hue 205 | **13.5% / hue 210**（更深的海军黑） |
| card / section | 21.5% | **17.5%**，比 page 亮一档，加 14px 圆角和细描边 |
| well / field | 13.5%（比卡片更暗） | **21.5%**（比卡片更亮一档，符合暗色「越靠前越亮」） |
| 边框 | 实色 rule | `rule` 约 75% 透明度的细线 |
| 阴影 | 无 | `--shadow-card`：两层很轻的墨色阴影；浮层/Toast 用 `--shadow-float` |
| 圆角 | 3 / 4 / 6px | **10px 控件 / 14px 卡片 / 999px pill** |

页面背景加了两团非常轻的径向色温（右上 cool、左下 accent 的 3.5% 透明度），只在深色底上形成一点氛围，不抢内容。正文 15px、标题 24px、section 20px、卡片标题 15px；Host Grotesk + Atkinson Mono 没换。

## 二、组件逐个过一遍

- **卡片 / section**：`.card`、`.section-bleed` 14px 圆角、18–24px 内边距、细描边、轻阴影；`.well`、`.cell` 是凹进去的一块浅一档的底层，不再是硬边矩形。
- **左 rail**：宽 208→216px；链接去掉左侧 3px 色条，改成 10px 圆角的独立行；选中态是 accent 14% 的淡底 + 淡描边，hover 是 `rail-2` 底色。窄屏横向 rail 同步换成圆角块。
- **观察表**：`.sheet` 从「上下两条线」变成一张真正的卡片（14px 圆角、纸色底、轻阴影）；表头加了一点底色，行悬停统一（修正了旧版只对 `a.sheet-row:hover` 生效的 bug），选中行改成 cool 淡底 + 内描边而不是外圈 2px。
- **按钮**：主按钮高 34→36px、10px 圆角、底部一层很轻的琥珀色投影；ghost 从透明改为浅一档的纸面 + 细边，hover 提到 `paper-3`；quiet 按钮内边距加大。
- **输入框**：高 38px、10px 圆角、底色用 inset 的 `paper-3` 半透明、边框换新 token `--color-field`；聚焦保留 2px outline 并补一圈 4px 的 accent 淡环。
- **分段控件 / chip / 表格 / Toast**：分段控件选中项从「amber 淡字」变成「纸面浮起 + 琥珀细内框」；chip 加描边和 2/9px 内边距；表格行支持整行 hover；Toast 用浮层阴影。
- **标题与文案**：10 个页面的 `h1` 从 22px 调到 24px；清掉 finesse 检测器报出的 7 处破折号「—」改成冒号/分号/句号（`categorise.html`、`options.html`、`people.html`、`rebalance.html`）。

## 三、finesse 记录与验证

- 在 `styles/tailwind.css` 第一行写入 finesse 构建戳（product register、deep-marine+amber、grotesk+mono、sheet-ledger、CSS-only、tinted-graphite、SOUL=6 SPECTACLE=2 DENSITY=7），并在每个页面 `<head>` 放同一份戳；`.finesse/log.json` 按约定写了一条并加入 `.gitignore`（本地记忆不入库，戳随 CSS 入库）。
- `finesse-ui/scripts/detect.mjs --json pages/*.html`：**P0 = 0，P2 清零**（包括新加戳后消失的 `missing-stamp` 与清理后的 `em-dash`）。
- `DESIGN.md` 同步更新了 color token、typography、rounded、elevation、surface/button 描述，旧文档里的「无阴影、4px 圆角、22px 标题」已过时。
- 701 条断言全绿；`check` / `build` / `verify` 全部通过（verify 命中一次已知的注入时序抖动，复跑通过）。截图已用新样式重新生成，Dashboard 与 Settings 都已用肉眼过了一遍：观察表核心结构、三行布局和分数锚点未动。

## 四、没动的与为什么值一个版本号

没动页面结构、数据逻辑、DOM id、消息契约；没换字体，没改三个临床色（`accent`/`cool`/`ok`/`bad`/`muted` 的暗色值保持测试里的 Console 常量）。这是一次「表面重构」而不是重写——所有改动集中在 CSS 表面层与少量标题/文案，风险和 review 成本都可控，但视觉上从「平面近黑纸」升级成了有层级、有柔和深度的暗色产品界面。
