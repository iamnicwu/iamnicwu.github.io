---
title: "把默认视口还给结论：密度改造 P2"
slug: "nforce-jiraassist-density-pass-2"
date: 2026-12-22T17:00:00+08:00
lastmod: 2026-12-22T17:00:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "UI 设计", "工程实践", "nForce"]
summary: "P1 收掉了最贵的四处重复；P2 把同一原则推到整个外壳与工作页：导航顶层收成 5 项、Settings 目录收成 4 个任务组、按钮配置先列表后 JSON、定义改成可聚焦的 details、工作页默认先给摘要与唯一主按钮。"
showToc: true
---

P1 发了之后，剩下的 P2 三十项按 shape 排好的顺序继续：全局外壳 → Trends 余项 → Settings 余项 → 工作页骨架，最后顺手做掉几项 P3 快修。原则没变：**每个数字、每个解释、每个高级控件只留一个默认可见的位置。**

## 一、全局外壳：从 9 个入口到 5 个

旧 rail 直接铺开 9 个目的地，Work 一组就有 5 项。现在：

- 顶层是 **This week / Trends / Daily resolved / Work ▾ / Settings**；Work 是一个原生 `<details>`，里面仍是原来那 5 个 `data-open` 按钮，顺序与行为不变；
- 当前页在 Work 组时该组自动展开；
- 窄屏 rail 横向滚动时，`mountShell` 会把 `[aria-current="page"]` 滚入视野，不再出现“当前页在屏幕外”的情况；
- 七个页头里重复的 36px 品牌图块移除，页头标题左对齐，与 This week / Trends 一致（品牌已经由 rail 承担）。

字号体系也按评审收口：正文 15px、卡片标题 15px、section 标题 18px、标签 12px、micro 11px 上限；`text-[10px]` / `text-[11px]` 全部换成 `text-xs`，`DESIGN.md` 的 typography 块同步成实际值（之前文档写 13px、CSS 是 15px，两套说法）。

主按钮纪律：Categorise 的 `Add rule` / `Ask the agent`、Rebalance 的 `Apply the selected moves` 改为 ghost，一屏只保留 `Build the plan` 一个实心主按钮。

## 二、Trends：证据、来源与定义各自归位

- **图表副标题**从整句方法说明缩成单位/分组（`Issues per week · line: cumulative net`、`Days to resolve, by resolution week`），方法说明统一收进页脚 `How to read these charts ▾`；
- **面板来源**：查询名旁的 JQL 隐藏，窗口/来源/JQL/ms 全部收进面板脚部的 `Source and JQL ▾`；查询自身的 caveats 改用与模块一致的脚注 `caveatNote`，不再是一条展开的琥珀横幅；
- **定义可见化**：KPI 读数与比较矩阵行的 `hint` 从 `title` 悬浮改成原生 `<details class="hint"><summary>?</summary>…</details>`——可键盘聚焦、可打印、截图里也在；
- **评论象限去重**：16:9 stage 左下角不再重复 Net / Open / MTTR 三个数字，只保留一句从 `net.detail` 取来的定性读数 + 查询数/问题数/周数；
- **饼图标签避让**：给饼图 series 加 `labelLayout: { hideOverlap: true }`，避免 Priority 标签压到扇区上。

## 三、Settings：目录 4 项、按钮先列表后 JSON、删除要确认

- 目录从 9 条 rail 链接改成 **4 个任务组**（Connect / Data & queries / Automation / Diagnostics），并改用纸面配色的 `.toc-link`（原 `.rail-link` 在浅色主题只有约 3.05:1 对比度）；点任务组会展开该组内所有 section；
- 第 8 节先渲染**按钮列表**（id / label → assignee · transition · labels），原始 JSON 编辑器收进 `Edit as JSON ▾`，保存与重置按钮随编辑器一起折叠；
- 三处破坏性操作（移除数据集、清本地缓存、清日志）加 `confirm()` 二次确认，文案写明后果；
- 文案去术语：`sliceBy` 标注为“saved queries file 里的 pie 维度”等。

## 四、工作页：先摘要，编辑项收起

- **Categorise**：规则表与添加规则表单收进 `Category rules · edit ▾`；Agent 面板变成 `Agent · criteria & skills ▾`，首屏只剩 Query + 一个主按钮；
- **Rebalance**：`Tickets to consider` 的 6 子句 JQL 收进 `edit query ▾`，选组与 Build the plan 留在首屏；把 `rebalance.json asks for …` 这类实现话改成“saved table / import”；
- **People**：60 词说明缩成两句；`In hand scope (JQL)` 收进折叠，表单控件与 id 不变；
- **Incidents**：文件读入后的 4 个映射下拉收进 `Check the match ▾`，摘要行与 `Read from Jira` 留在首屏；
- **Bulk**：Query 卡片增加两个预设 chips（`Assigned to me`、`Updated in last 7 days`），点一下填入 JQL 并聚焦输入框；
- **Schedule**：去掉“与 Python 脚本同一份”的脚本术语，改成步骤自上而下执行的直白说明。

## 五、顺手做的 P3 快修

- 票表表头从 9.5px 大写 tracking 改回 `.table` 的 12px sentence-case 配方；
- 三处嵌套 `<label>`（Bulk / Rebalance / Categorise 的 Select all）修成合法的单层 label + `span.check-hit`；
- Schedule 的 16px 圆角、Categorise Agent 的 8px 圆角改回 4px 体系；
- People / Rebalance / Categorise 的 checkbox 都已有可访问名（F45 已在 P1 完成）。

## 六、验证

- 700 条断言全绿；`check` / `build` / `verify` 全过（verify 的 Settings 目录检查同步为 4 个任务组、打开折叠节后读取字段、Trends 面板脚部用 `textContent` 读折叠里的来源）；
- 真机验证截图重新生成：Trends / Settings / Rebalance / Categorise / Preview 全部通过；
- `impeccable detect --changed` 仍只报既有的 `seg` 内边距假阳性。

## 七、还没做的与为什么值一个版本号

P3 里还剩几项低影响的 polish：Dashboard 图的阈值刻度（F9）、Trends 趋势图柱标签避让（F19）、Popup 导航从 `NAV_PAGES` 分组渲染（F43）、跨页快捷键（F47）、共享空状态组件（F44）。它们不影响密度主线，留到下一轮 polish。

这一版把“默认先给结论、解释和编辑一击可达”从 P1 的四个页面推广到了整个外壳、Trends、Settings 和五个工作页。密度不是把信息删掉，是把第二份收起来、把该藏的折起来、把唯一的词统一起来。
