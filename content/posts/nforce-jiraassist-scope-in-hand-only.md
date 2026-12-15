---
title: "一个 scope，只管它该管的那半个问题"
slug: "nforce-jiraassist-scope-in-hand-only"
date: 2026-12-15T23:30:00+08:00
lastmod: 2026-12-15T23:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "上一版为了让 Daily resolved 上下两半说同一个切片，把页面 scope 也套到了解决数查询上。但这两半问的根本不是一个问题：一个是「每个人关了多少」（吞吐），一个是「这条队列现在压着多少」（库存）。这一版把 scope 收回到 In hand 自己的查询里。"
showToc: true
---

上一版给 Daily resolved 加了自己的 scope 设置，同时把它套到了两条查询上——理由是两半页面应该描述同一批单：

```js
// 上一版：解决数也带 scope
const jql = `assignee in (${ids}) AND resolutiondate >= "${range.from}"${upper}${scoped}`;
```

用了不到一天就发现这条「对仗」不成立。

## 一、两半问的不是同一个问题

- **按工作日的解决数**回答的是「每个同事这段时间关了多少」——是**吞吐量**。这个组的人在别的项目、别的单型上关掉的单也是真实产出，把它按 incident 队列一筛，数字变小了，但那不是「更精确」，是换了问题。
- **In hand** 回答的是「这条队列里现在压着多少」——是**库存**。它天然就该是某个切片的：只看这个团队真正要管的那些单，不然一个 `assignee in (...)` 会把全公司所有项目的未关闭单都算进来。

吞吐看全量、库存看切片，两者本来就不必同宇宙。上一版 README 里「三条查询同一个 universe」说的是同一个模块的 created / resolved / outstanding——三条都在回答同一个队列的同一周。这里混用了这句原则。

## 二、所以：解决数回到原样，scope 只进 In hand

```js
// 现在：解决数不加 scope
const upper = range.until ? ` AND resolutiondate < "${range.until}"` : '';
const jql = `assignee in (${ids}) AND resolutiondate >= "${range.from}"${upper}`;
```

`scope` 只传给 `openIssuesForRoster(settings, people, config, scope)`，由 `withScope()` 填进 `openJql` 的 `{scope}`，或（自定义 `openJql` 没写占位符时）显式追加 `AND (<scope>)`。`readPeopleScope` 的注释也改成只讲 In hand：之前写的是「governs both searches」，现在写清它只属于这一个面板。

响应里的 `scope` / `scopeSource` 保留——只不过描述的是 In hand 用的那个。

## 三、界面上也别再说错话

改口径最怕的不是改代码，是页面文案还留着旧说法，读的人按旧说法理解新数字。三处一起改：

| 位置 | 改成 |
|---|---|
| 第 1 段说明 | “In hand — and only In hand — counts the open tickets its scope matches… The resolved numbers are never narrowed by it.” |
| 输入框标签 | `Scope (JQL)` → `In hand scope (JQL)` |
| `renderScope()` 四条说明 | 每条都带 In hand；page 态明确写 “the resolved numbers stay over everything the roster closed”；reset 按钮的提示仍是 “rebalance.json's scopeJql” |

第 3 段标题右侧也补了一句：`Open tickets held now, narrowed by the scope above — the window does not change this`。

## 四、没动的部分：三种状态仍然归这一页

scope 存在哪、怎么回退，上一版定的规则一行没改：

```
key 不存在          → 跟随 rebalance.json 的 scopeJql
{ scopeJql: '…' }   → In hand 用这一页自己的
{ scopeJql: '' }    → 显式无 scope：这个组持有的未关闭单都算
保存 null           → 删 key，回到跟随
```

判空仍然是 `typeof override.scopeJql === 'string'` 而不是看真值——清空输入框是「全量」，不能因为空字符串 falsy 又悄悄回退到文件。保存时折叠空白、限 4000 字符、回读存下的那条，也都保留。

## 五、输入框留在第 1 段，是有意的

scope 只管 In hand，为什么还放在第 1 段（Group / Window 下面）而不是搬进第 3 段？

- 第 1 段是「选谁、看多久、筛哪些」的输入区；第 3 段的结果要等选好组、查一次 Jira 才出现，把它放进去意味着第一次打开时这个输入框根本不在页面上。
- 「窗口」和「scope」是两个容易混的概念：窗口切的是解决数的时间跨度，scope 切的是 In hand 的单据范围。把它们分开放，只会更让人以为 scope 也会改上面那张按天表。

所以位置不动，靠标签 `In hand scope (JQL)` 和说明行把边界说清楚。

## 六、测试怎么改的

还是那套 6000 条 / 两条查询的端到端 mock（按 `fields=assignee` 分流 open 查询）：

- **未保存过 scope**（跟随 `rebalance.json`）：解决查询里 `!includes('project =')`——没有任何 scope 子句；In hand 的 JQL 里有 `AND project = "nova-X Production Support"…`。
- **保存 `project = OPS AND labels = oncall` 后**：解决查询仍 `!includes('labels = oncall')`（不被缩小）；In hand 里是 `assignee in ("u1")` 加上了这个 scope；`scopeSource` 为 `page`。
- **清空保存**：In hand 的 JQL 以 `AND resolution is EMPTY` 结尾，没有悬空 `AND`、没有 `{scope}` 残留；解决查询照样不受影响。
- **lastMonth 上界**：scope 不再追加在末尾，于是把上次放宽的锚点恢复成严格的 `AND resolutiondate < "YYYY-MM-01"$`——顺便证明问题查询后面什么都没有。

断言数仍是 691（全改在同一个端到端用例里）。README §9 的条目改成「The In hand panel has a scope of its own」，写清解决数不设 scope 以及为什么。

两条看起来吹毛求疵、实际各钉一个回归的断言：

- `!reply.data.jql.includes('project =')`：默认状态若有人再把 scope 拼回解决查询，这里立刻红；它对两种 scope 来源都成立（文件来的、页面保存的）。
- In hand 里断言的是 `AND project = "nova-X Production Support"` 而不是带括号的 `AND (project …`：`applyScope` 是直接把 `{scope}` 替换进 `openJql`（原句里已带 `AND`），只有「自定义 `openJql` 没写占位符、被追加」那条路径才会生成括号形式。

## 七、为什么值一个版本号

口径不是「越统一越好」，而是**每个数字要对得上它回答的问题**。把 scope 从解决数上撤下来，看着是回退了一次「统一」，实际是把吞吐和库存各归各位——上一版正是因为怕两半不一致才硬套，结果两半都不准。

升级到 **v1.14.37**，Daily resolved 的数字恢复为全量解决数；Scope 仍可设置，只管 In hand。

## 八、升级后你会看到什么

- 按天的解决数、Totals 行：和 v1.14.34 之前完全一致（全量），不再被 scope 缩小。
- In hand：和 v1.14.36 一致——默认跟 `rebalance.json` 的 scope；保存过本页 scope 的继续用本页的。
- 第 1 段的输入框改名为 **In hand scope (JQL)**，说明行只会提 In hand。
