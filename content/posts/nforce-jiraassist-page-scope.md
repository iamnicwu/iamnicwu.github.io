---
title: "这一页的范围，这一页自己定"
slug: "nforce-jiraassist-page-scope"
date: 2026-12-15T22:00:00+08:00
lastmod: 2026-12-15T22:00:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "上一版的 In hand 借的是 Rebalance 的 scopeJql，而解决数那条查询根本没有 scope——同一页的两半在说两个不同的 Jira 切片。这一版给 Daily resolved 一个自己的 scope：存在自己的 key 里，一个 scope 管两条查询。"
showToc: true
---

上一版给 Daily resolved 加了 In hand 面板，它用的是 Rebalance 的 `scopeJql`：

```json
"openJql": "assignee = {person} AND resolution is EMPTY AND {scope}"
```

但这一页的另一半——按工作日的解决数——那条查询**根本没有 scope**：

```js
assignee in (…) AND resolutiondate >= "2026-11-17"
```

同一页，上面是「全部 Jira」，下面是「incident 范围里的未关闭单」。两半在说两个不同的切片。README 里自己写过：三条查询「deliberately the same universe with only the date field changed」，不然图在悄悄拿苹果比橘子。这次就是把这句话补完：**Daily resolved 有了自己的 scope。**

## 一、它的 key 是独立的

存在 `chrome.storage.local` 的 `peopleScope` 下，`{ scopeJql: string }`。

不改 `rebalance.json`（那是 Rebalance 的），也不塞进 `settings`（那是设置页整包保存的对象）。理由和 `categoriseRules` 一样：一个页面保存自己的东西，不该和另一个表单保存 `settings` 抢同一个 key，也不该互相覆盖。

## 二、三种状态，空字符串也是选择

```
key 不存在          → 跟随 rebalance.json 的 scopeJql（升级上来就是这态，In hand 的数字不变）
{ scopeJql: '…' }   → 这一页自己的 scope
{ scopeJql: '' }    → 不要 scope：这个组碰过的单都算（显式选择，不是回退）
```

少见的坑在第三行：如果用 `if (override?.scopeJql)` 判断，空字符串会 falsy，于是悄悄回到文件的 scope——用户清空输入框想要「全量」，得到的却是「和之前一样」。所以查的是 `typeof override.scopeJql === 'string'`，空就是空。

界面也跟着这三种状态说话：

| 状态 | 输入框 | 说明行 | 重置按钮 |
|---|---|---|---|
| 跟随文件 | 显示文件的 scope | Following rebalance.json's scopeJql… | 不显示 |
| 本页自己的 | 显示已存的值 | This page's own scope… | 显示 |
| 无 scope | 空 | No scope — this roster… | 显示 |

「Follow rebalance.json」只在有东西可撤销时出现——正在跟随文件时，「跟随」不是一个待撤销的选择。

## 三、一个 scope，两条查询

解决数那条是拼上 `AND (<scope>)`：

```js
const scoped = scope.jql ? ` AND (${scope.jql})` : '';
const jql = `assignee in (${ids}) AND resolutiondate >= "${range.from}"${upper}${scoped}`;
```

括号不是装饰：scope 里可能有 `OR`，`A AND B OR C` 不是任何人心里的那个筛选。

In hand 那条走 `applyScope`，它把 `{scope}` 换掉，并在 scope 为空时**删掉整个子句**而不是留下一个悬空的 `AND`：

```js
const withScope = (text) => {
  const applied = applyScope(text, scope.jql);
  if (!scope.jql || String(text).includes('{scope}')) return applied;
  return `${applied} AND (${scope.jql})`;
};
```

最后那个分支是给改过 `openJql` 的人：默认模板里有 `{scope}`，但有人可能把它去掉。若不去兜底，去掉占位符就等于让未关闭单逃出 scope——而这一页别的数字都还在 scope 里。

## 四、说清楚默认会变什么

升级上来时 key 不存在 → 跟随 `rebalance.json` 的 `scopeJql`，In hand 和上一版一模一样。**但解决数现在也吃这个 scope**：按天的数字只算 scope 里的单，通常会比之前少。

这是有意的——两半要同一个切片。如果你要的是「解决数算全部」，把 Scope 留空保存即可；要恢复和 Rebalance 一致，点「Follow rebalance.json」。

## 五、保存时的两个小处理

- **折叠成一行**：从文件里复制出来的 scope 带换行，Jira 接受，但印在一行提示里读起来很难受。保存时 `replace(/\s+/g, ' ').trim()`，回填的是存下来的那条，不是打进去的那条。
- **4000 字符封顶**：scope 是筛选片段，不是第二条查询；超了直接抛错而不是悄悄截断。

## 怎么钉住的

同一套端到端 mock（按 `fields` 分流 open 查询）上补了这些断言：

- 默认：`scopeSource === 'rebalance'`，解决查询里出现 `AND (project = "nova-X Production Support"`，In hand 的 JQL 也带同一个 scope。
- 存 `'  project = OPS\nAND labels = oncall  '` → 回读是 `project = OPS AND labels = oncall`；`PEOPLE_STATE` 和 `PEOPLE_DAILY` 都报 `source: 'page'`；解决查询以 `AND (project = OPS AND labels = oncall)` 结尾，open 查询里同样带它。
- 存 `''` → `source: 'none'`；解决查询没有 `AND (project`；open 查询以 `AND resolution is EMPTY` 结尾——没有 `{scope}` 残留，没有悬空 `AND`。
- 存 `null` → 回到 `rebalance`。
- 4001 个字符 → 拒绝。

断言数没变（691），全是加在已有端到端用例里的断言。README §9 补了「A scope of this page's own」一段。

## 为什么值一个版本号

「这一页数的是哪些单」之前有一半藏在另一个页面的文件里，另一半根本没有。现在它是这一页自己的一个可见、可改、可撤销的设置，并且同时管住两半。口径先对，数字才值得看。

升级到 **v1.14.36**，Daily resolved 的第 1 段就多出一个 Scope (JQL) 输入框。
