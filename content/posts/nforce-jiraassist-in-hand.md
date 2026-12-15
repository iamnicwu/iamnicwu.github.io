---
title: "关了多少之外，还得看手里压着多少"
slug: "nforce-jiraassist-in-hand"
date: 2026-12-15T20:40:00+08:00
lastmod: 2026-12-15T20:40:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "Daily resolved 只回答了「这一周每个人关了多少」，没回答「此刻每个人手里压着多少」。这一版在它下面加了一个 In hand 面板：复用 Rebalance 的 openJql 与 scopeJql，一人一根横条，最忙的在最上面。"
showToc: true
---

Daily resolved 之前只有一张表：每个人在工作日解决了多少张。

这只回答了一半。一个团队的队列有两个面——这一周关掉了多少，和此刻手上还压着多少。只报前者，等于只看发货量、不看库存。上一版刚把它的口径改成「只算工作日、不设上限」，这一版把另一半补上：**In hand**，每个人当前持有的未关闭单据数。

## 一、`open` 只允许有一个定义

Rebalance 页早就有「某人手里有多少」的算法，写在 `rebalance.json` 里：

```json
"scopeJql": "project = \"nova-X Production Support\" AND issuetype = Bug AND ...",
"openJql": "assignee = {person} AND resolution is EMPTY AND {scope}"
```

如果 people 页自己再写一条 `assignee in (...) AND resolution is EMPTY`，第一天是对的。等哪天有人去 `openJql` 里排掉一个 parked 状态，两页就悄悄对不上——同一句「open」，两个数。

所以 In hand 不发明口径：worker 直接取 `config.openJql` 和 `config.scopeJql`，和 Rebalance 读同一份配置。

## 二、把 per-person 查询变成一条

`openJql` 是按一个人写的，`{person}` 塞不进列表（`assignee = "a", "b"` 不是合法 JQL）。Rebalance 有个 `openJqlForAll` 专门干这件事：只改写它认得的那一个子句 `assignee = {person}` → `assignee in (…)`；认不出（有人把 `{person}` 写进 `was` 或函数调用里）就返回 `null`，调用方退回一人一条查询——慢，但不会错。

Daily 这页复用它，退回路径也保留并写明：

```js
const ids = people.map((person) => jqlPerson(person));
const batched = openJqlForAll(config.openJql, ids);
const jql = applyScope(batched, config.scopeJql);
const page = await searchRawIssues(settings, jql, {
  maxTotal: Number.POSITIVE_INFINITY,
  fields: 'assignee',
});
```

`maxTotal` 是 `Infinity`，和上一版的分辨率查询一样：不设上限，翻页到 Jira 自己的 `isLast` / `nextPageToken` 为止。

## 三、查不到，不能画成一排零

如果查询失败后直接让计数函数跑空数组，每个人都是 0——图表会画出一排零条，看起来像「大家都没活」。这比报错更糟：它是个看起来正常的谎。

所以 `openIssuesForRoster` 返回一个 `ok`：全部人的查询都失败时 `ok=false`，页面隐藏图表，只留一句「could not be read」和原因；部分失败则在提示里点名谁的数字为零是因为查询挂了。反过来，roster 里真的一张都没有的人，保留零行——「Ana 手上是空的」本来就是这张表要给人看的发现。

## 四、一人一根横条

```
function drawHandChart(inHand) {
  ...
  yAxis: { type: 'category', inverse: true, data: rows.map((row) => row.name) },
  series: [{
    type: 'bar',
    data: rows.map((row) => row.count),
    itemStyle: { color: p.backlog, borderRadius: [0, 2, 2, 0] },
    label: { show: true, position: 'right' },
  }],
}
```

- 横条而不是竖柱：名字放在 y 轴，不用图例，第一行就是最忙的人（行按数量倒序）。
- 每行 26px，图高随人数长（160–560px 之间夹住），六个人和二十个人都读得清名字。
- 条末直接标数字；零也有一条零长度、标着 0 的条。
- 图表 `aria-hidden`，旁边一句 `sr-only` 的文字替代：`Open tickets in hand: Alex Chen 6, Bo Chen 3.`
- 图下面印出实际跑的那条 JQL，和页面其他数字一样可溯源。

## 五、它不是窗口的数字

窗口选择器（7 / 14 / 30 天、30 个工作日、上个月）变的是上面的表；In hand 是**此刻的快照**，选什么都不变。标题右边直接写了：

> Open tickets held now — the window above does not change this

## 六、塞进同一个响应，而不是新开一个接口

新的数字搭在原来的 `PEOPLE_DAILY` 上：页面按一次 Refresh，worker 跑两次搜索（分辨率一次、在手一次），一次回复带两段数据回来。

这样选是因为两段数据共享同一个前提——**花名册**。同一个人组、同一批 `jqlPerson()` 引用、同一份 lookup；拆成两个接口，页面就要负责「组选的是 A、在手查的是 B」这种错位，而这类错位没人会发现。代价是每次刷新多一次搜索：对 `assignee in (…)` 这种走索引的查询，这笔账划得来。

```
reply.data   →  { days, rows, totals, total, counts, problems,   // 这一段的
                  inHand: { rows, total, counts, problems,        // 和这一段的
                            jql, ok, truncated, warnings } }
```

## 怎么钉住的

- `inHandByPerson` 的纯函数单测：按人计数、保留零行、最忙在前、组外的人进 `problems`；空 roster 返回零而不是空。
- 端到端：mock 服务器按 `fields=assignee` 把 open 查询与分辨率查询分开，open 返回三张归 u1 的、一张归组外 Zoe 的；断言 `total=3`、`unmatched=1`、JQL 里是 `assignee in ("u1")`、整组只发了一次 open 搜索。
- 断言数 689 → 691，README §9 的口径同步。

## 为什么值一个版本号

只报「这周关了 12 张」的时候，你看不出是谁正扛着 40 张没关的。吞吐和队列要放在一起看，才算一张能拿去做判断的表——而且这一半和 Rebalance 同源，不会长出第二个 `open`。

升级到 **v1.14.35**，打开 Daily resolved 就多出这一段。
