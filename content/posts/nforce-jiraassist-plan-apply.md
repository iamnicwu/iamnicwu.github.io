---
title: "第三份就该抽了：计划页共用的三个函数"
slug: "nforce-jiraassist-plan-apply"
date: 2026-12-22T20:00:00+08:00
lastmod: 2026-12-22T20:00:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "Rebalance 和 Categorise 各自实现选中集合、取选中行、应用结果汇总；架构评审后只抽了三个纯函数到 lib/plan-apply.js，没有抽框架、没有动页面结构，700 → 701 条断言。"
showToc: true
---

架构 review 时记了一条：`Rebalance`（578 行 JS）和 `Categorise`（785 行 JS）都在各自实现同一套 plan/apply 管道——选中集合、只把勾选的行发给 worker、把 `{ results, summary }` 渲染成“N of M written + 失败列表”。代码里早就写过一句注释：“两份可以，三份抽”。Bulk 又有自己的选择层，第三份已经在了。

按计划只做最小的一刀：不抽框架，不抽 UI，只把真正重复的三个纯函数拿出来。

## 抽出来的三个函数（+1 个打包结果）

`lib/plan-apply.js`：

```js
export function toggleSelected(selected, key, on) { ... }      // 勾/取消一行
export function selectAllSelected(selected, keys, on) { ... }  // Select all
export function selectedPayloads(moves, selected, payloadFor) { ... } // 勾选行 → 请求体
export function applyOutcome(answer) { ... }                   // { total, succeeded, failed }
```

两个刻意的决定：

1. **不重新实现 Set 逻辑**：`toggleSelected` / `selectAllSelected` 内部直接用 `lib/bulk.js` 已有的 `setKeys`，保持“不可变 Set、以 issue key 为键”只有一份定义。Bulk 页的 `toggleKey` / `setKeys` 测试继续管着底层。
2. **失败项保留 `to` 和 `hint`**：`bulk.js` 的 `summarizeResults` 把失败压成 `{ key, error }`，但页面还要显示“要写到谁”和“下一步怎么办”；`applyOutcome` 自己从 `results` 里保留 `to` / `hint`，同时复用 worker 给的 `summary.total/succeeded`（缺了再从 results 推）。

## 两个页面怎么接的

- 勾选事件里原来的 `state.selected.add(key)` / `delete(key)` 改成 `state.selected = toggleSelected(state.selected, key, checked)`；
- Select all 从 `new Set(moves.map(...))` 改成 `selectAllSelected(...)`；
- `applyPlan` 的 `filter + map` 改成 `selectedPayloads(moves, selected, payloadFor)`；
- 结果渲染从各自读 `answer.results` / `result.summary` 改成先 `const outcome = applyOutcome(answer)`，拿 `outcome.total / succeeded / failed`。

页面文案仍是各自的：“assignment(s) written” vs “written.”，页面的状态、按钮禁用、toast 逻辑一行没挪；`rebalanceApply` 与 `categoriseApply` 返回结构本来就相同（都经 `reportBulk`），所以一个 helper 能对两边成立。

## 验证

- 新增 1 组单测（`tests/12-bulk.test.mjs`）：不可变勾选、全选/取消、只发勾选行且保持屏幕顺序、成功/失败结果与缺省错误文案；
- 断言 **701** 组全绿（README 里两处计数同步 700 → 701），`check` / `build` / `verify` 全过；
- 变异脚本里针对 `categorise.js` “计划默认全选”的锚点保持不变，仍能命中。

## 没做的

没有抽 `lib/plan/apply.js` 之类框架，没有把页面渲染收进公共层，没有动 `worker` 的单文件结构。worker 的规则仍是：纯逻辑进 `lib/<feature>.js`，worker 只留 adapter；等同一功能第三次被改再按块搬。

## 为什么值一个版本号

代码量几乎没变，但把两个计划页之间最容易漂移的三件事（选择口径、发送载荷、结果形状）收成了一份可单测的纯模块。下一次改 Rebalance 或 Categorise 的勾选/应用行为，不用再记得同步另一页。
