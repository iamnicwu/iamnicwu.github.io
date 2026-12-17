---
title: "按钮没坏，是它根本没被解析：content script 不能是 ES 模块"
slug: "nforce-jiraassist-esm-content-script"
date: 2026-12-17T14:20:00+08:00
lastmod: 2026-12-17T14:20:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "Jira 页面上的悬浮按钮组整块不见，控制台报 Cannot use import statement outside a module。上一版查的是挂载顺序和 Trusted Types，方向全错：脚本在解析阶段就死了，一行都没跑。根因是仓库根目录也能被 Chrome 当作扩展加载，而那里的 content/jira-msg.js 是带 import 的 ES 模块。"
showToc: true
---

上一版（v1.14.38）修的是「按钮组为什么不见了」：把宿主先挂进页面、加 Trusted Types 策略、给启动流程包 try/catch，失败时写一行日志。逻辑没问题，但用户升级后回来说：

> 还是不行。控制台报 `Cannot use import statement outside a module`。

看到这句话就知道方向错了——**不是挂载失败，是脚本根本没被解析**。整段代码一行都没执行，自然也没有日志。

## 一、先排除了「产物坏了」

仓库里的代码、构建出的 `dist/extension`、线上 release zip，三处都查了一遍：

- `launcherHtml()` 里 `Assign · PCD · LTS · CVP7` 按钮组是无条件渲染的；
- `dist/extension/content/jira-msg.js` 是 Vite `format: 'iife'` 打出来的经典脚本，全文一个 `import` 都没有；
- 线上 `nforce-jiraassist-v1.14.38.zip` 解开看，同样是经典脚本（28 KB，含 `createPolicy` 和 `jl-steps`）；
- `npm run verify` 在真机 Chrome 里加载 dist，把脚本塞进页面，launcher 正常挂载。

产物没问题。那报错的那份 `content/jira-msg.js` 是谁？

## 二、根因：仓库根目录也能当扩展加载

这个仓库根目录有一份 `manifest.json`，它不是发布物，是构建的**输入**。但 Chrome 不管这个——点「加载已解压的扩展程序」选中仓库根目录，它能装上：

- `background.service_worker` 指向 `background/service-worker.js`，manifest 写了 `"type": "module"`，ESM 导入链在 worker 里完全合法；
- 页面是 `<script type="module" src="./popup.js">`，浏览器原生支持；
- 版本号每次发版都和 dist 一起 bump，`chrome://extensions` 里看着就是最新版。

**一切看起来正常，只有一处例外：content script。**

```js
// content/jira-msg.js —— 源文件开头
import {
  LAUNCHER_CSS, ASSIGN_MODULES, ..., launcherHtml,
} from '../lib/jira-page.js';
import { NAV_PAGES } from '../lib/nav.js';
import { api, call } from '../lib/ui.js';
```

打包后这些 `import` 会被折叠成一个自包含的 IIFE；但**直接加载仓库根目录时，worker 注册给 Chrome 的 `content/jira-msg.js` 就是上面这份源文件**。

Chrome 注入 content script 一律按经典脚本解析，遇到顶层 `import` 直接抛 SyntaxError：

```
Uncaught SyntaxError: Cannot use import statement outside a module
```

整个脚本一行都不跑，页面上既没有右下角圆钮，也没有那排 Assign 按钮，更没有任何日志——这就是我们前两次一直在错误的地方找原因。

我写了个小探针，用真机 Chrome 把仓库根目录 `loadUnpacked` 进去，在它的 service worker 里读两份文件：

```
src:   content/jira-msg.js                        → module
built: dist/extension/content/jira-msg.js         → classic
url:   chrome-extension://<id>/dist/extension/content/jira-msg.js
```

完全吻合。

## 三、修法：注册前先看它能不能被注入

改动只在 `background/service-worker.js` 的 `syncJiraContentScript()` 之前加一步：**fetch 自己即将注册的那个文件，判断它是不是 ES 模块**。

```js
async function contentScriptToRegister() {
  const kind = async (rel) => {
    try {
      const response = await fetch(chrome.runtime.getURL(rel));
      if (!response.ok) return 'unknown';
      const text = await response.text();
      return /^\s*(?:import|export)\s/m.test(text) ? 'module' : 'classic';
    } catch {
      return 'unknown';
    }
  };

  if ((await kind(PREVIEW_SCRIPT)) !== 'module') {
    return { path: PREVIEW_SCRIPT, builtFallback: false };
  }
  if ((await kind(PREVIEW_SCRIPT_BUILT)) === 'classic') {
    return { path: PREVIEW_SCRIPT_BUILT, builtFallback: true };
  }
  return { path: null, builtFallback: true };
}
```

几个刻意的地方：

- **嗅探文件本身**，不靠环境变量或构建标记判断。worker 既可能从 dist 里跑，也可能从源码跑；真正决定 Chrome 能不能解析的是字节内容。
- **读不到文件时保持原行为**（当作 unknown，注册原路径）：测试桩和异常环境不会因为这一步改变既有路径。
- 仓库根目录加载时，退回到它**旁边**的 `dist/extension/content/jira-msg.js`——构建产物在同一个目录树里，路径也落在扩展根内，Chrome 允许。按钮组立刻恢复，同时在日志里记一条 warning，写明「你加载的是仓库根目录」。
- 如果连构建产物都没有，不再注册一个注定解析失败的脚本，而是 `previewOff` 说清楚：`run npm run build and load dist/extension`。
- 判断「已注册且正确」的条件里补上了 `current.js[0] === script.path`：只比 `matches` 的话，旧的错误注册会被当成「已经是对的」，永远不重新注册。

## 四、上一版那些加固白做了吗？

没有。Trusted Types、先挂宿主、独立的 try/catch 和失败日志，针对的是另一类页面问题：脚本能跑但现在页面的策略下抛错。这类问题上一版确实堵住了。这次的问题是脚本**在解析前就死了**，两道防线各管一段。

只是教训要记下来：**报错文案就是证据**。上一版没拿到控制台原文，靠推测修了一套「挂载失败」的方案；一句 `Cannot use import statement outside a module` 就能把范围缩小到「文件形态」而不是「运行逻辑」。以后先要原文再动手。

## 五、测试怎么钉住的

在 `tests/16-jira-page.test.mjs` 加了两条，复用 mock Jira 服务器的 `handle` 来伪造扩展文件内容：

1. `/content/jira-msg.js` 返回 `import ...`，`/dist/extension/content/jira-msg.js` 返回 `(function(){})()` → 断言注册的是 `['dist/extension/content/jira-msg.js']`，且 matches 指向配置的站点。
2. 只提供 ESM 源码、没有构建产物 → 断言 `WORKER_SCRIPTS` 为空（不再注册一个 Uncaught SyntaxError 的脚本）。

断言数 692 → **694**，连同 `npm run check`、`npm run build`、真机 `npm run verify` 全过。

## 六、升级后你应该看到什么

- 如果你一直加载的是 **`dist/extension`**：什么都不变，行为与 v1.14.38 相同（那条 ESM 报错本不该出现在这里）。
- 如果你加载的是**仓库根目录**（很可能就是这次的情况）：右键扩展 →「重新加载」后，Jira 页面上的圆钮和 Assign 按钮排会回来；此时 `Settings → Diagnostics` 里会有一条 warning 告诉你实际注入的是 `dist/extension` 下的构建版，建议改加载 `dist/extension` 以运行最新源码。
- 如果两条路径都不对：Diagnostics 里会有明确的一句话说明是构建缺失还是 Host 权限没给。

## 七、为什么值一个版本号

同一组按钮前前后后修了三次。前两次都在改运行逻辑，这一次把「注入的文件能不能被解析」也放进了注册前的检查里——从「出问题等控制台报错」变成「注册前就先知道」。对一个要在别人页面上跑的 content script 来说，这道检查比再多一层 try/catch 都实在。
