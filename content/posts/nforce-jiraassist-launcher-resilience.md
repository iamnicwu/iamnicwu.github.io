---
title: "一个 try/catch 救不回不存在的按钮：悬浮按钮为什么整块消失"
slug: "nforce-jiraassist-launcher-resilience"
date: 2026-12-16T00:30:00+08:00
lastmod: 2026-12-16T00:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "Jira 详情页上整个悬浮按钮（连同一键分配的按钮组）不见了。代码里渲染路径没删、单测也绿——问题在挂载顺序：宿主是最后一行才进页面的，任何一步抛错都让按钮从未存在，连两秒一次的看门狗也一起被跳过。这版把顺序反过来，并给失败留一行日志。"
showToc: true
---

有人在 Jira 问题详情页上发现：整个悬浮按钮都没了——不只是「Assign · PCD · LTS · CVP7」那排按钮组，连右下角的 JR 圆钮和菜单都不见了。

先确认它不是被删掉了：`launcherHtml()` 里 `.jl-steps` 一直是无条件渲染的，691 条断言全绿，构建产物里也有那段 CSS。所以问题不是「渲染了但藏起来」，而是**根本没挂上来**。

## 一、挂载顺序把一次抛错放大成「从来没有过」

看 `mountLauncher()` 的结尾，最后一行才是把宿主放进页面：

```js
  const root = host.attachShadow({ mode: 'open' });
  const sheet = new CSSStyleSheet();
  sheet.replaceSync(LAUNCHER_CSS);
  root.adoptedStyleSheets = [sheet];
  root.innerHTML = launcherHtml(entries, { modules: ASSIGN_MODULES });
  // …六十行事件绑定、拖拽、位置恢复…
  document.documentElement.appendChild(host);   // ← 最后一行
```

而 `start()` 是这么写的：

```js
function start() {
  scan(document);
  mountLauncher();
  // …这时才 armWatchdog：包 history、挂 popstate、起 setInterval(ensureLauncher, 2000)
}
```

把这两段放一起看，结论很刺眼：**上面「六十行」里任何一行抛错，或者 `scan(document)` 抛错**，都会让 `start()` 在第一句就中断——宿主没进页面，看门狗也没挂牌。两秒一次的重试从没存在过，于是这一页的表现不是「按钮坏了」，是「这个扩展像没装」。

会抛错的东西不少，而且往往是页面特定的：

- **Trusted Types**：有些页面对 `innerHTML` 要求 `TrustedHTML`，传字符串直接 `TypeError`，不渲染也不提示；
- `new CSSStyleSheet()` / `adoptedStyleSheets` 被拒；
- 扫描附件锚点时碰到奇怪节点；
- `Promise.resolve(api.launcherPosition())` 里同步抛错（这一行在 `appendChild` 之前）。

这也解释了为什么它只在「某些页面」消失：`scan()` 的输入、页面的策略、浏览器的状态，都跟着页面走。

## 二、这次改了什么

**1. 宿主先进页面，再接线。**

```js
  const root = host.attachShadow({ mode: 'open' });
  document.documentElement.appendChild(host);   // ← 先到
  const sheet = new CSSStyleSheet();
  sheet.replaceSync(LAUNCHER_CSS);
  root.adoptedStyleSheets = [sheet];
  setShadowHtml(root, launcherHtml(entries, { modules: ASSIGN_MODULES }));
```

哪怕后面某一步失败，角落里至少是一个按钮而不是空气；失败的那一半由 `tryMount()` 兜底：移除半截宿主、记一条日志、两秒后看门狗再试。

**2. Trusted Types 政策。**

```js
function setShadowHtml(root, markup) {
  if (!policyPicked) {
    policyPicked = true;
    try {
      htmlPolicy = globalThis.trustedTypes?.createPolicy?.('jiraassist', { createHTML: (t) => t });
    } catch { htmlPolicy = undefined; }
    if (!htmlPolicy) {
      try { htmlPolicy = globalThis.trustedTypes?.createPolicy?.('', { createHTML: (t) => t }); } catch {}
    }
  }
  if (htmlPolicy) { root.innerHTML = htmlPolicy.createHTML(markup); return; }
  root.innerHTML = markup;
}
```

拉起的 `launcherHtml` 和预览面板的 `render()` 都改走它。页面若限制 policy 名字，先试默认策略；实在没有才退回原始赋值——那也是我们自己的字符串。

**3. `start()` 先挂牌，再一步步来。**

```js
function start() {
  armWatchdog();                       // 先挂牌：后面的失败都属于它管
  try { scan(document); } catch (err) { report('the attachment scan failed', err); }
  tryMount();                          // 内部 try/catch，失败移除宿主并报告
  try { observer.observe(…); } catch { /* 点击监听仍按需扫描 */ }
}
```

`history.pushState` 的包装也进了 `try`：遇到冻结的 `history` 还有 `popstate` 和两秒定时器兜着。

**4. 给失败一行去处。**

`report()` 通过 `chrome.runtime.sendMessage({type:'LOG'})` 写进扩展日志（**Settings → Diagnostics**）：

- 成功挂载 → `debug`：「the corner launcher is mounted」，默认级别看不到，排查时调 `debug` 才出现；
- 失败 → `error`：「the corner launcher could not be mounted」+ `TypeError: …` 原文 + 页面路径，同一句只记一次，不会刷满 400 条缓冲。

`LOG` 原本对内容脚本是拒绝的（白名单只放 `ATTACHMENT_MSG`、位置读写、`APPLY_STEP`、四个开页）。这次把 `LOG` 也加进了 `CONTENT_ALLOWED`——一条面包屑：它只往被 worker 统一脱敏的缓冲追加一行，是页面脚本除悬浮按钮位置外唯一能写的扩展状态。

## 三、如果换到你的页面上还是没按钮

这次修复让脚本在遇到抛错时**要么有按钮、要么有一行日志**，不再无声无息。所以升级后如果仍不见：

1. 打开 Settings → Diagnostics，把日志级别调到 `debug`，刷新那张详情页；
2. 搜 `jira-page`：
   - 有 `could not be mounted` 的 error 行 → 把 `TypeError` 那句发我，我按它修；
   - 只有 `is mounted` 的 debug 行、但页面没按钮 → 被页面盖住或裁掉了，另一类问题；
3. 两行都没有 → 内容脚本压根没注入：检查设置页站点地址是否与现用地址同源、对应 host 权限是否还在（重新保存一次站点地址会重新注册）。

之前「按钮组要刷新才出现」修了两次——一次补路由事件，一次让它不依赖条件。这次的教训更靠底层：**一个用来兜底的看门狗，本身必须先于可能失败的一切挂上**。

## 怎么钉住的

`tests/18` 新增一条源码级断言，把这次的三件事钉成不变量：

- `appendChild(host)` 的源码位置必须早于 `api.launcherPosition()` 与 `root.querySelector('.jl-menu')`（先入页，后接线）；
- 存在 `trustedTypes?.createPolicy('jiraassist'` 且 `setShadowHtml(root, launcherHtml(` 被用上；
- `start()` 中 `armWatchdog()` 在 `scan(document)` 之前，`scan` 有独立 try/catch，失败路径调用 `report` 且发的是 `LOG`。

`tests/21` 的白名单用例里加了一条：内容脚本发 `LOG` 必须被放行（以前是拒绝的）。断言数 691 → 692，全绿；`check`、`build`、`pack`、真机 `verify` 均过。

## 为什么值一个版本号

「配置坏了」与「按钮从没挂上」在用户眼里长得一模一样，一个报错都没有。把挂载顺序反过来、把异常写进日志、让看门狗先挂牌——这是让下一份「不见了」从猜测变成两分钟的定位。

升级到 **v1.14.38** 就是这一版。
