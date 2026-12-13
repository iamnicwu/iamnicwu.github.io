---
title: "一个安静的按钮，取消了产品唯一的承诺"
slug: "nforce-jiraassist-agent-honesty"
date: 2026-12-13T13:40:00+08:00
lastmod: 2026-12-13T13:40:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "AI", "工程实践", "nForce"]
summary: "评审发现：产品里有两句话写着「报告不调用模型」「所有分析都在本地」，而上周我自己加了三个会往外发数据的按钮。这一版修的不是功能，是这两句话和它们的实现。"
showToc: true
---

上周给周报页加了两个按钮，给分类页加了一个面板，都会把工单内容发到用户自己配的模型地址。功能没错，问题在于——**产品里有两句话被它们变成了假话**：

- 设置第 6 节：「The report itself never calls a model.」
- 周报页脚注：「All analysis runs locally in your browser.」

这两句话不是装饰。这个扩展的整个信任基础是「你的数据不出这台机器」——它没有后端、没有遥测，用户每次被安全同事问起时靠的就是这句话。然后我加了一个灰色的小按钮，点它就出去了，事前什么都不说。

一次评审把这件事摆在第一位，我认同，所以这一版主要在**修诚实**，不是修功能。

## 一、发送前的那道门

现在的做法：**第一次点、以及在换了地址或换了模型之后第一次点**，都会先出现一行清单。

```
This sends the subject and description of 5 ticket(s) to
api.deepseek.com using deepseek-chat.
The reply comes back here and is only shown as suggestions —
nothing is written without Apply.
[ Send it ]  [ Always for this address ]  [ Not now ]
```

三件事是刻意的。

**一、同意是「对某地址、某模型」的，不是「对这个功能」的。** 存下来的键是 `host|model`：

```js
export function consentKey(ai) {
  const host = String(ai?.baseUrl || '').trim()
    .replace(/^[a-z]+:\/\//i, '').split('/')[0].toLowerCase();
  const model = String(ai?.model || '').trim();
  if (!host) return '';
  return `${host}|${model}`;
}

export function needsConsent(ai) {
  const key = consentKey(ai);
  if (!key) return true;
  return String(ai?.consent?.key || '') !== key;
}
```

换了模型、换到中转站、换成 Ollama——都会再问一次。因为「把我的工单发给模型」这句话是关于一个地址的，不是关于一个按钮的。宽泛的「我同意过一次」在这里是错的抽象。

**二、清单里说数量。** 不是「一些数据」——是「5 张票的标题和正文」或者「3 个模块行和它们的数字」。人被事后问起时，需要回答的是这个问题。

**三、设置里可以反悔。** 一个「Forget the agreement」按钮，以及一个不删 key 就能关掉全部 agent 入口的开关。

## 二、开关得真的能关

加开关太容易变成一个更糟的谎言：页面上多了个复选框，勾掉它什么都不变。

所以两处页面各有一个判断，共用一句话：

```js
function agentOffered() {
  return state.settings?.ai?.enabled !== false;
}
```

关掉之后，周报页的「What to say」整条带子不画，票表下面那个按钮也不画；分类页的 agent 面板整块不画。不是禁用——**是不出现**，因为没有东西需要解释。

顺手修了一个相关的老问题：`renderUnconfigured` 以前藏了表格、藏了详情，唯独没藏那条带子，于是未配置的页面上留着一个「Draft the sentences」，点了静默返回。现在一起藏了。

## 三、保存任何设置都会抹掉 key（我自己引入的回归）

评审给的第二条，我复现只用了五行：

```js
const current = { ...DEFAULT_SETTINGS, ai: { ...DEFAULT_SETTINGS.ai, apiKey: 'sk-SECRET' } };
const patch   = { logLevel: 'debug', ai: { baseUrl, model, auth, headers } }; // 空 key 已被删掉
const next    = normalizeSettings({ ...current, ...patch });
// next.ai.apiKey === ''  ← key 没了
```

两个原因叠在一起：设置页遵守「空 key = 保留已存的」这条约定，把空的 `apiKey` 从 patch 里删掉；而 `saveSettings` 是浅合并，`ai` 整个对象被替换。于是改个日志级别，模型就静默失联，而字段上那句「Stored — leave empty to keep it」变成谎话。

修的地方只有一个——**对象是在哪装配的，就在哪守这条规则**，而不是要求每个调用方都记得：

```js
const merged =
  patch && typeof patch.ai === 'object' && patch.ai !== null
    ? { ...current, ...patch, ai: { ...(current.ai || {}), ...patch.ai } }
    : { ...current, ...(patch || {}) };
```

同一次还发现 `normalizeSettings` 也是浅展开：`ai` 会在「旧存储对象 + 新默认值」之间被整体替换，所以老用户升上来时 `ai.enabled` 是 `undefined`。现在 `ai` 也一层层合，新增的两个字段对老数据也成立。

## 四、key 其实一直发给了每个页面

审计的第三条最刺眼。`buildState` 里写过：

```js
settings: {
  ...settings,          // ← ai.apiKey 就这样跟着出去了
  apiToken: undefined,  // ← 只有 Jira token 被剥掉
  hasToken: Boolean(settings.apiToken),
}
```

而 `lib/ai.js` 顶部我自己的注释写着「the key never leaves the worker」。两句话有一句是假的。

当时的动机是好的：「Test model」要能用**还没保存**的 key 试，所以页面得拿着它。但那是个错误的交换。现在是：

```js
ai: {
  ...(settings.ai || {}),
  apiKey: undefined,
  hasKey: Boolean(settings.ai?.apiKey),
},
```

页面只知道「有一个 key」，不知道是什么。探针改由 worker 回退使用已存的 key——和 token 字段一直以来的约定完全一样：

```js
if (!connection.apiKey && stored.ai?.apiKey) connection.apiKey = stored.ai.apiKey;
```

顺带把 key 加进了脱敏名单。诊断报告是可以一键复制外发的，里面出现一个明文 key 只是时间问题。

## 五、写闸门默认「全写」，和它自己的注释相反

计划表上面那段注释从第一天起就写着「a proposal, not a decision」，而代码在下面把每一行都勾上了。所以「Apply 12 rows」是一个没人读过的问题的默认答案——在别人的工单上。

现在默认一个都不勾。多一次点击，换掉一次可能不该发生的写入。

## 怎么发现的

这一轮不是我自己看出来的。做法是三个互不通气的评估：一个设计总监视角（只看源码和截图，不许跑工具）、一个确定性检测器 + 截图取证（只报事实，不许下判断）、一个独立的架构/安全审计。

- 「两处假话」是设计那边指出的，我逐字核对原文，成立。
- 「保存抹掉 key」是安全审计报的，我五行代码复现，成立。
- 「写闸门默认全写」两边都指到了同一行。

分歧也有：检测器报了 6 条，其中 4 条我核对后是误报（懒加载的 `<img src="">`、按设计就是 `padding:0` 的容器、2px 内边距但子元素自带 12px 的段控件），都写清了为什么不算。

## 门禁

- **684 组断言**（+3：key 不出 worker、探针回退、开关必须真的关）
- **321 个变异全中**（+3：把 key 发出去、探针不回退、开关忽略）
- `check` / `build` / `verify`（真 Chrome，十页）全绿

过程中踩到一个熟悉的坑：新写的用例是 `async` 的，却挂在同步的 `test()` 上——断言在第一个 `await` 之后抛，runner 早打印了 ✓，异常最后才炸出来。这个项目里只有 `asyncTest()` 会 await，我忘了。表现是「全绿之后 uncaught exception」，看起来像别的地方坏了。

## 为什么值一个版本号

因为这一版没有加任何能力，反而多了一次点击、少了一个按钮的位置、多了一个开关。

**一个产品说「你的数据不出这台机器」，就不该有一个安静的按钮把它取消掉。** 如果做不到诚实，那么前两周加的 agent 功能不如不做——用户会先信那句话，然后在某次安全评审里发现自己错了。

现在点下去之前，屏幕上会有一行字说清：发给谁、用什么模型、发多少条。这就是这次发布换来的东西。
