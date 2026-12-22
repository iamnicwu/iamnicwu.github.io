---
title: "密度不是删信息，是每个数字只留一个家"
slug: "nforce-jiraassist-density-pass-1"
date: 2026-12-22T15:30:00+08:00
lastmod: 2026-12-22T15:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "UI 设计", "工程实践", "nForce"]
summary: "评审给整个 UI 打了 25/40：不是数据多，而是重复解释和全量暴露。第一轮按 P1 收敛了四处——Dashboard 阅读面、Trends 的结论层与证据层、Settings 折叠成任务块、Rebalance 的无障碍名。"
showToc: true
---

上一轮对整个 `pages/` 做了设计评审，总分 25/40（Acceptable），认知负荷 8 项挂了 6 项。结论很直接：**不是数据太多，是每个数字都被印了两遍，每个方法说明都贴在字段旁边，每个高级控件都默认摊开。**

信息密度分两种：观察表上“3 模块 × 4 读数”是**挣来的密度**——它不可再减；Trends 里“Merged totals 8 张卡 + Key metrics 同样 8 张卡”、Settings 里 1,500 词静态说明、Categorise 首屏 10 个控件才是**额外的噪声**。

这一轮按评审的 P1 顺序先做了四批，所有改动都只动呈现层：数据口径、计算函数、DOM id、消息契约与 700 条断言行为保持不变。

## 一、Dashboard：单位只写一次，一个等级一个词

旧的观察表每行都在重复列头已经写过的定义：

- 列头写 `CHANGE`，每行下面又印 `ARRIVALS VS LAST WEEK`；
- 列头写 `SCORE`，每行下面又印 `OF 9`；
- 行内标签写 `ESCALATE`，右下角图例却叫 `Gale`，表头又说“bands are 2, 6 and 9 of 9”——同一个等级三个名字，`of 9` 还同时指两种尺度。

改动：

- 列头变成 `Score /9` 与 `Change vs last week`，行内 sublabel 全部删除，delta 只留带符号数字；
- 等级统一从 `SHEET_GRADES` 取词：`Gale` / `Moderate` / `Calm` 同时出现在行内 tag、图例和 `aria-label`；
- 读图说明收进表头第二列：`Arrivals, last 6 weeks · bands 2 / 6 / 9 per week`；
- 分数 key 从票表右侧 272px 栏挪到观察表正下方，变成一条紧凑横条；
- 空着的 “What to say” 整行和阅读前并排的四个动作合并成页头一个 `Ask the agent ▾` 菜单（Draft the sentences / Summarise these tickets），结果区默认隐藏，点了才出现；
- 页脚删掉重复的 Score 解释行。

核心观察表本身——三行、共享尺、分数为锚、等级底色+文字——一行没动。

## 二、Trends：结论层与证据层分开

旧版一页里同时有 3 个 16:9 stage、24 张 Merged 卡、3 个查询章节（每个 8 张 KPI、10–14 张图、2 张表）和 9×8 矩阵，展开时约 100 个 canvas；`Merged totals` 和 `Key metrics` 隔一屏印同一组 8 个数。

新结构：

- **模块结论层**：stage 下方只放 3 个主读数（Net / Open / Time to resolve），不加卡片框；其余 5 个读数收进 `Also this window (5)` 的折叠；
- **证据层**：每个模块一个 `Evidence for PCD · 3 queries, 42 issues` 折叠，查询面板默认不挂载；
- **查询面板**不再印 8 张 KPI 卡，改成一行 “Against the module” 对比：`Net 0 · module 0`、`Open 2 · module 8`、`Time to resolve 1.2 days · module 3.7 days`——同一组数字只由模块层拥有；
- **比较矩阵**从 8 行减到 4 个关键问题（Created / Open / High severity / Unassigned），去掉 delta 列；只有所有查询 fetch 到的数量相同时才标 `best`，否则直接写明“不同样本量不评最佳”。

## 三、Settings：9 节变成可折叠任务块

设置页原来约 1,500 词、7 屏高，Diagnostics 整段展开在七屏底部。现在：

- 9 个 `<section>` 全部改成 `<details class="section-fold">`，保留原有 id 和 `<h2>`，默认只展开第 1 节 Jira connection；
- 点目录锚点或带 hash 打开页面时，目标节自动展开；
- Diagnostics 整节默认收起，DevTools 的 `__JIRAASSIST_LOG_LEVEL__` 说明再套一层 `Advanced` 折叠；
- 新增折叠标题的 `+ / −` 指示与间距样式，仍用现有三色 token，无新颜色。

## 四、Rebalance：给复选框一个名字

移动列表每一行的 checkbox 之前只有 `<label class="check-hit"><input …></label>`，没有文本也没有 `aria-label`，读屏只报 “checkbox, checked”。现在补上 `aria-label="Select ${key}"`，和 Categorise、Bulk 的同类控件一致。

## 五、验证

- 断言仍为 **700** 组全绿；改动只更新了绑定旧展示结构的断言（agent 开关位置、verify 的 KPI/矩阵/单查询结构检查），没有改数据口径；
- `npm run check`、`npm run build`、`npm run verify` 全部通过（verify 中间复跑一次，命中已知的首装清写时序抖动）；
- 真机验证确认：3 个模块卡仍按序、折叠时 0 个查询图表挂载、展开后 126 个 canvas 在 9 个面板中按序挂载、4 行矩阵在 1600/1280/1024 下溢出提示正确、Settings 9 节目录全部可解析；
- `impeccable detect --changed` 只报出既有的 `seg` 内边距假阳性。

## 六、下一步

这是 P1 的 8 项（F1, F2, F10, F11, F12, F20, F21, F45）。P2 的 30 项按 shape 排好的顺序继续：全局外壳与字号 → Dashboard 余项 → Trends 余项（方法说明、JQL 来源、图表标签、定义可见化）→ Settings 余项（按钮列表+JSON 折叠、文案去术语、删除确认）→ 工作页统一“摘要→单一主按钮→结果”骨架。

## 七、为什么值一个版本号

不是加功能，是把评审里最贵的四处密度问题先收掉：同一组数字从“两处安放”变回“一处安放”，把默认视口从“所有东西都在”变成“先给结论，证据一击可达”。方向已确认，下一轮继续 P2。
