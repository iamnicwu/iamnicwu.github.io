---
title: "让 agent 留下东西，而不是说话"
slug: "nforce-jiraassist-agent-outputs"
date: 2026-12-13T09:40:00+08:00
lastmod: 2026-12-13T09:40:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "AI", "工程实践", "nForce"]
summary: "上周的 agent 只会给分类建议。这周它多了三种产出：一段能念的话（每句必须挂着某个数字）、五张最老票的一句话（只看标题）、以及把人的纠正变成规则——最后这条才是它的价值所在。"
showToc: true
---

上一版给 Categorise 加了一个 agent：读邮件、给类别、给理由。有用，但只在一个角落。

这一版按「**产出必须有归属**」重做了三处：一段能念的话、五张票的一句话、以及一条从纠正里长出来的规则。

## 一、能念的话，每句必须挂着某个数字

周报页把一周压成三行数字，但会上要说的是一句话。中间那一步过去发生在人脑里。

现在它有个按钮：「Draft the sentences」。一次调用，三句话，**每句下面印着它引用的那一行**：

```
PCD is at six of nine with two of three queries returning.
  ↳ PCD · 6 of 9 · PCD · 2 of 3 queries returned data
```

做法是把页面已知的东西先变成一张**事实表**（id + 人能核对的说法），模型只允许引用这张表：

```js
{ id: 'module.pcd.score', label: 'PCD · 6 of 9' }
```

然后逐句校验：

```js
const valid = refs.filter((ref) => known.has(ref));
if (!valid.length) {
  dropped.push({ text, why: 'cites nothing this sheet prints' });
  continue;
}
```

**引不到就丢，并且计数。** 这不是装饰——会议里流传出去的是那句话，不是那张表；一句「团队状态不错」比任何缺失的数字都危险。

三个细节是刻意的：

- **不自动跑**。刷新不是决策，调用要花钱。按钮，一次，一个提示词。
- **一句一个数**。三个数字挤进一句，就是一张加了连接词的表。
- **半失败的模块照实说**。`2 of 3 queries returned data` 本身是一条事实——少了它，一个只查到三分之二的分数会被念成结论。

## 二、五张最老的票，一句话各自在等什么

票表下面多了一个按钮：**Summarise these tickets**。每张票一句，印在它自己那行下面。

这里最要紧的是**提示词里说清它没有什么**：

> You are given subject lines only — no body, no comments. … If the subject does not say, answer "the subject does not say" rather than guessing a cause.

一封邮件正文能读出原因，标题不能。让模型从标题编原因，是最容易在客户名字旁边出丑的地方。**给它边界，比给它上下文更重要。**

## 三、纠正变成规则——这条才是重点

计划表里的类别原来是只读的 chip。现在它是一个下拉框：可以只改一行，保留其余；改过的那行会有一道描边。

一旦有人改了，页面就给出**本来能避免这次改动的规则**——不需要再问模型：

```js
// "Product: Coupon" → 一条字段规则
{ category: 'Coupon', mode: 'field', field: 'Product', values: 'Coupon' }
```

点「Add rule」就进规则列表（和手写规则同一条路，存在浏览器里、可回退到文件版本）。

为什么这一步值得单写一节：**模型答一次，只解决一张票；规则收下，解决这一类票，而且下次不花钱。** 三个月后能命中的票越来越多落在确定性的规则层，模型调用越来越少——这才是「agent 发挥更大作用」的正确形状。

它也解释了为什么候选规则的生成是**确定性的**：证据（邮件里的那个字段）已经在页面上，再调一次模型把它复述成规则，只增加成本和一种新的出错方式。

## 结果

- **677 组断言**（+5：事实表的 id 与标签、引用不到就丢且计数、部分伪造的引用只留真的、按 key 校验的旧票答案、纠正→规则只认证据）
- **304 个变异全中**（+2：无引用的句子放行、无证据也生成规则）
- `check` / `build` / `verify`（真 Chrome，十页）全绿

版本 `v1.14.32`。

---

版面上一共改了三轮才收住：「What to say」先放在表头（把三行票挤下去一点），挪到表格下方（读序对了），最后加一条分隔线和 13px 标题（否则它和 11px 的票表标题抢同一层）。第二次渲染才发现那句「a number above」在当时的版面上是假的。**文案里的方位词是版面的断言**，挪了元素就得回头改它。
