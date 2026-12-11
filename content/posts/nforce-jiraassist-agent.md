---
title: "给分类页请一个会读邮件的同事"
slug: "nforce-jiraassist-agent"
date: 2026-12-11T22:40:00+08:00
lastmod: 2026-12-11T22:40:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "AI", "工程实践", "nForce"]
summary: "Categorise 的规则是精确的，也是瞎的：它读字段和关键词，读不懂信里在说什么。现在它多了一个 agent——模型配置从 nforce-translate 搬过来，判据是用户自己写的 skill，答案仍然要过一遍 Apply。"
showToc: true
---

分类页（Categorise）干的事很窄：读一张票的邮件，判断它属于哪个类别，写进一个字段。

规则只有两种——邮件里的某个字段、或者某个关键词。它们精确、便宜、可审计，但**读不懂信**。一封写「昨天还好，今天输入优惠码提示无效，客户说这个月第三次了」的邮件，规则只能看见「优惠码」三个字。

这一版给它加了一个会读信的同事。

## 一、模型配置从 nforce-translate 搬过来

不重新发明。那个插件的 AI 连接已经踩过三个坑，这次原样搬来：

```js
export function resolveChatEndpoint(baseUrl) {
  const path = url.pathname.replace(/\/+$/, '');
  url.pathname = /\/chat\/completions$/.test(path) ? path : `${path}/chat/completions`;
  url.hash = '';
  return url.toString();
}
```

三个坑各自对应一行：

- **地址写全了**（`.../chat/completions`）不能拼成 `.../chat/completions/chat/completions`
- **Azure 的 `?api-version=`** 必须留在 URL 上，丢了就是一个看起来像 key 错的 404
- **中转站**要的可能不是 `Authorization`，而是 `api-key` 头，甚至自带的 `X-Title`

所以设置里多了第六节「AI model」：地址、模型、key、认证方式，加一个「高级：自定义请求头」。**key 存在这个浏览器里，只发给你填的那个地址**——这个扩展没有服务器可发。

## 二、判据是 skill，不是提示词

如果判据写死在代码里，第二天就会有人问「能不能让优惠券优先于账单」。所以判据是**一份用户能写的文档**：

| 字段 | 作用 |
|---|---|
| 名字 | 人读的，也是回答里「From」的来源 |
| 什么时候适用 | 一句话，帮模型知道这条什么时候该用 |
| 指示 | 真正的判据：怎么取舍、什么算证据不足 |

内置一条（这个页面就是按它设计的），**不能删、但能关**——关掉它，换上你团队的判据，这是我们和「我们说了算」之间的区别。

## 三、它不能做的事，比它能做的更重要

一样是那个老规矩：**先给我看，我再决定写什么**。

- **不能编类别**：可选类别由页面的规则给死，回来的答案逐条校验；不在列表里的（`"Billing "` 多一个空格、或者干脆回 `"Refund"`）被丢掉，并在状态行里报数。
- **不能编票**：没问过的 key 一律丢；同一张票答两次，保留第一次。
- **不能写**：`null` 是合法答案（信里没有依据），建议落进计划表，**来源写「the agent · stated in the mail」，理由印在票号下面**——然后仍然要按「Apply the selected rows」。

```js
// 校验的三个维度，各自都是一个能被写坏的形状
if (!wanted.has(key)) dropped.push({ key, why: 'not one of the tickets that was sent' });
if (category && !allowed.has(category.toLowerCase())) dropped.push({ key, why: `"${category}" is not one of the allowed categories` });
if (!category && !reason) dropped.push({ key, why: 'no category and no reason — nothing to show' });
```

被丢掉的东西**计数并说出来**，不是静默删除。一个静默丢掉的建议会让计划和判断对不上，而没人知道为什么。

## 四、答案里带「几分确信」

提示词要求每条答案附带 `confidence: 0|1|2`：

- `2` —— 信里明说了
- `1` —— 强推断
- `0` —— 猜的

表里印成「the agent · stated in the mail / an inference / a guess」。**一个猜的类别和一封明说的类别，在表里必须长得不一样**——因为点 Apply 的人只有一个动作，而这个动作会写进别人的票。

## 五、过程中真正花时间的两件事

**第一件：我删掉了自己的一个函数。** 一次切片重构时算错了结束位置，把 `paintPrimary` 和 `baseUrlPatch` 的定义一起删了。`node --check` 不会报——调用一个不存在的函数是合法的语法。表现是设置页白屏，验证脚本只给一句「面板没说它的文件名是空字符串」。

排查路径最后靠一个静态小脚本：把文件里所有「被调用的名字」和「定义的名字」比对，剩下的就是缺失的那个。这比再猜三轮快得多。

**第二件：装载的种子晚于第一次绘制。** 「全新安装应带自带名单」这条验证又红了——但这次不是竞态，是**页面不会自己刷新**：安装时的种子在页面画完之后才写完，而 `#dataset-list` 只在初始化时渲染一次。上一版能过，是恰好赢了。

修法在页面侧，而且对产品有真实价值：

```js
chrome.storage.onChanged.addListener((changes, area) => {
  if (area !== 'local' || !('datasets' in changes)) return;
  renderDatasets().catch(...);
});
```

**导入列表现在会自己更新**——包括在另一个标签页里导入的情况。之前它要等你按 F5。

## 结果

- **672 组断言**（+10：地址拼接、两种鉴权、自定义头、错误文案、围栏 JSON、skill 归一化、提示词封闭类别、答案校验、以及一条端到端的 `AGENT_SUGGEST`）
- **302 个变异全中**（+2：地址拼成两遍、接受不在列表里的类别）
- `check` / `build` / `verify`（真 Chrome，十页）全绿

版本 `v1.14.31`。

---

没做的：**多轮对话**。现在是一次问答，不问就不答。要不要让它能追问（「你说 0 分，是信里没写 Product 字段吗」）取决于你们怎么用它——如果大多数人只是点一下看看建议，追问只是多一次请求。
