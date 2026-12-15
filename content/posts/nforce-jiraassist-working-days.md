---
title: "停在一千的数字，和没人上班的周六"
slug: "nforce-jiraassist-working-days"
date: 2026-12-15T18:30:00+08:00
lastmod: 2026-12-15T18:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "「Last 30 days」的数字每次都停在 1000；周末那两列永远是零。两个都是口径问题：一个上限没人选过，一个规则没人排过班。这一版只让周一到周五进报表，把上限拿掉，顺手加了两个工作日窗口。"
showToc: true
---

「Daily resolved」这页有人在用的时候看出了两件事。

第一件：窗口选 **Last 30 days**，合计不管团队忙成什么样，都停在 **1000**。第二件：图里周六日两列永远是零，像在说「大家周末都没干活」——可这页根本不该统计周末。

两件都不是图表问题，是口径问题。这一版只改口径：工作日才算数，上限拿掉，再补两个按工作日数的窗口。

## 一、1000 不是数据，是一页

代码里那行很不起眼：

```js
const page = await searchRawIssues(settings, jql, {
  maxTotal: 1000,
  fields: 'assignee,resolutiondate',
});
```

`fetchAllPages` 里翻页的循环是这么写的：

```js
const pageSize = Math.min(maxTotal, PAGE_SIZE_LIMIT[endpoint.protocol]);
// token 端点上限 5000，offset 端点 100，于是 pageSize = min(1000, 5000) = 1000
...
if (!batch.length || issues.length >= maxTotal) break;
```

Cloud 的新搜索端点（`/rest/api/3/search/jql`）一页正好能回 1000 条，**第一页就把 1000 条凑满了**，循环在 `issues.length >= maxTotal` 处退出。于是 1000 这个数字跟真实有多少无关——它只是「我们只问了这么多」。

改法是把上限交还给 Jira 自己的结束信号：

```js
const page = await searchRawIssues(settings, jql, {
  maxTotal: Number.POSITIVE_INFINITY,
  fields: 'assignee,resolutiondate',
});
```

`fetchAllPages` 本来就会在 `isLast` / `nextPageToken` 为空 / `startAt >= total` 时停，不需要我们猜一个上限。结果集有真实的尽头：窗口被选项约束（最多 90 天或一个月），`assignee in (…)` 被花名册约束。

怎么证明它真的翻过了 1000？写了个端到端：本地 mock 一个 token 协议的分页站点，6000 条单，`maxResults` 最多回 5000，分两页；直接调 `PEOPLE_DAILY`，断言合计是 6000、两页都被读、第一页请求的 `maxResults` 是 5000 而不是 1000。旧代码在这套夹具下会得到 1000。

## 二、周末那两列，是没人排班的零

窗口原来的意思是「最近 N 个日历日」，每天一列。周六日自然也在里面，永远没有数据，画出来就是两根零柱。读的人会以为那是「周末没人干活」的发现，其实只是报表没有定义过周末。

现在 `dayWindow` 的 `list` 只留周一到周五：

```js
export function isWorkday(day) {
  const weekday = new Date(`${day}T00:00:00Z`).getUTCDay();
  return weekday !== 0 && weekday !== 6;
}
```

按 UTC 解析是故意的：`day` 是 Jira 自己显示的日期（`resolutiondate` 的前十个字符），用本机时区去读星期几，西半球会把周六的单挪到周五——正好是这条规则要防的事。

周末解决的单不丢，单独计数并在表下说明：

```
2 resolved issue(s) fall on a Saturday or Sunday and were not counted —
this page reports working days (Mon–Fri) only.
```

`from` / `to` 仍然保持日历边界，因为 JQL 只能按日期界来问；周末的单会被查回来，交给 `dailySeries` 分到 `counts.weekend`。这样「查到的总数」和「算进去的数」对得上，不会悄悄少掉一截。边界情况也处理了：窗口正好全是周末时列是空的，序列返回空数组，不崩。

## 三、两个新窗口：30 个工作日，和上个月

选项从三个变成五个，页面回传的不再是 `Number`，而是 `dayWindow` 能读的 token：

```js
export const DAY_OPTIONS = [
  { value: '7', label: 'Last 7 days' },
  { value: '14', label: 'Last 14 days' },
  { value: '30', label: 'Last 30 days' },
  { value: '30w', label: 'Last 30 working days' },
  { value: 'lastMonth', label: "Last month's working days" },
];
```

- **`30w`**：往回数第 30 个工作日，约六周。今天如果是周六，最后一列停在周五，但 `to` 仍写今天——否则周六解决的单会被算成「窗外」，报出「query window 和这个窗口不一致」这种不对的提示。
- **`lastMonth`**：上一个自然月的工作日。这是唯一一个两端都封闭的窗口，所以也是唯一给 JQL 加上界的。注意是**排他的** `<`：

```js
const upper = range.until ? ` AND resolutiondate < "${range.until}"` : '';
const jql = `assignee in (${ids}) AND resolutiondate >= "${range.from}"${upper}`;
```

`until` 是本月 1 号。不写 `<= "2026-10-31"` 是因为 Jira 把纯日期字面量读成当天零点，`<=` 会把 31 号当天解决的单全部丢掉。1 月往回看是去年 12 月，跨年由 `new Date(year, month - 1, 1)` 自己处理。

## 四、为什么值一个版本号

这两件事都不是「功能」：没有新按钮，没有新图表。但报表最贵的属性是**数字可以被当真**——一个悄悄停在上限的总数、两列没人定义过的零，都会让读的人开始怀疑其他页。

顺手把 `counts` 的形状写清楚了：`{ matched, undated, outside, unmatched, weekend }`，每一类都有说法；README 的 §9 口径和断言数（687 → 689）同步改了。新增的三个单测分别钉住：30 工作日的首尾日期、纯周末窗口不崩、上个月跨年与 JQL 上界。

如果你也是工作日才看这张表，升级到 **v1.14.34** 就能选到新的窗口。
