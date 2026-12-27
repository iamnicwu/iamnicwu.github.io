---
title: "首页那五周的来路：同一句 JQL，把 created 挪回三个月"
slug: "nforce-jiraassist-jira-history-weeks"
date: 2026-12-27T16:20:00+08:00
lastmod: 2026-12-27T16:20:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "JQL", "工程实践", "nForce"]
summary: "「This week」里当前周左边那五根柱子，以前得靠导入 historical 的 CSV 或维护账本；现在同一条到达查询只把 created 范围挪到上周往前三个月，由 worker 每个模块多跑一次 JQL 填满，不走任何导入。"
showToc: true
---

「This week」的观察表每个模块要画六周到达量，但活的查询只回答当前这一周——左边五周一直靠「记忆」：要么在设置里导入一份 historical CSV，要么让每次同步写账本 `base-data.json`。这次直接关掉这条依赖：**同一条 JQL，只把 `created` 范围挪到上周往前数三个月，由 Jira 自己把历史周交出来。**

## 问题出在窗口和画布不一样宽

`analyze()` 的周桶宽度来自 `weeks` 设置（默认 8），但模板里的查询可以只钉一周。于是 `trend.created` 里前七个桶是 `analyze` 填的零，不是真的「那周没来单」：列是存在，读数是空的。之前 `applyHistory` 用账本/导入的 CSV 把这些桶覆盖掉，前提是有人维护那个文件。

用户的原话是：**「再不用导入 historical 的 csv 数据，用同样的 jql，只将 create date 的范围改为上周开始到 3 个月前的数据拿出来展示」**。核心是「数据还是 Jira 自己的，只是换个日期窗口再问一遍」。

## 新增一个纯函数模块 `lib/sheet-history.js`

四个函数，全部可在 Node 里断言，worker 只负责那一次 HTTP：

```js
export function historyWindow(now = Date.now()) {
  const to = weekStart(now);                 // 本周日 00:00：历史不含本周
  const back = new Date(to);
  back.setMonth(back.getMonth() - 3);        // 三个自然月
  const from = weekStart(back.getTime());    // 退回到周日，首桶是整周
  return { from, to };
}
```

区间的上界取「本周日开始」而不是「上周日开始」：Jira 的假是周一到周日，这个扩展的周是周日到周六。历史区间 `[from, to)` 恰好把上周整周包进去、把本周留给实时查询，两段**首尾相接、不重不漏**。如果严格停在上周日，上周就会变成一个洞。

改写 JQL 是整件事里最容易做脏的一步。只抽掉 `created` 比较，其余字节不动：

```js
const CREATED_BOUND = /\bcreated\s*(?:>=|<=|>|<|=)\s*(?:"[^"]*"|'[^']*'|[A-Za-z0-9_.+-]+(?:\([^)]*\))?)/gi;
// 去掉旧范围后，清理可能留下的 AND AND / 悬空 AND / 空括号，再在 ORDER BY 前插入
// created >= "from" AND created <= "lastSaturday 23:59"
```

「同一条查询」还要选对那条：模块下三条查询里只有**到达查询**（约束了 `created`、没约束 `resolved` / `resolutiondate`）才是到达量。`arrivalQueryFor()` 按这个规则挑，挑不到就不做历史，不拿已解决或未结的查询凑数。

按周计数走 `weeklyCreatedCounts()`：同时吃原始 REST 的 `fields.created` 字符串和归一化后的毫秒数，窗口外的丢弃，**零的周也保留桶**——少一个零桶，后面的周会整体左移并贴错标签。最后 `applySheetHistory()` 合并：

- 当前周永远用实时查询的值；
- 本周之前的周，历史抓取里有就用历史值（实时窗口里那些 `0` 被当「未测」覆盖掉）；
- 没有历史记录（旧缓存）原样返回，页面退化到只有实时窗口，不报错。

## worker：每个模块多一次轻量搜索

同步流程跑完常规查询、合出模块报告后，对每个有到达查询的模块再调一次 `searchRawIssues`，只请求 `fields: 'created'`，每页只回时间戳：

```js
const page = await searchRawIssues({ ...settings, baseUrl: base }, jql, {
  fields: 'created',
  maxTotal: Number.POSITIVE_INFINITY,
});
record.weeks = weeklyCreatedCounts(page.issues, window);
report.historyWeeks = record;   // 和模块报告一起写进 cache
```

失败只记在 `record.error` 并打一条 warn，不抛：一个模块历史查询坏了，它本周的数字还在。仪表盘页把 `applyHistory(report, baseWeeks...)` 换成 `applySheetHistory(report)`，页脚多一行 `Earlier weeks came from Jira: 2026-09-27 to 2026-12-26, N issue(s) across M module(s).`，失败时明说是哪个模块。

## 怎么验证的

- 新增 `tests/23-sheet-history.test.mjs`，10 个断言组：窗口边界（跨周/跨月/周六仍属上周）、到达查询识别（排除已解决、排除 disabled）、JQL 改写的五种形态（相对时间函数、裸日期、引号日期、括号包裹、无范围）、周桶（周日 00:00 归新周、零周保留、窗口外丢弃）、合并规则（历史覆盖过去、当前周仍实时、旧缓存直通、不修改输入）、页脚文案、页面与 worker 的接线，外加一条真的拉起 worker 对 mock Jira 发 SYNC 的集成断言。
- `npm test`：**711 assertion groups 全绿**；README 的两处计数同步改掉。
- `npm run verify`：真实 Chrome 加载 `dist/extension` 跑完整流程通过；预览与截图里的观察表六根柱子已是「历史 + 本周」拼出来的。
- 只在 `this week` 页换数据来路：Trends 的趋势图仍读账本、`historical.xlsx` 与 CSV 导入都没删，`base-data.json` 的导出也不变。
