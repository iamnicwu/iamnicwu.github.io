---
title: "nForce Translate v1.13.0：给 AI 模型加自定义代理"
slug: nforce-translate-v1130
date: 2027-01-01T19:47:31+08:00
lastmod: 2027-01-01T19:47:31+08:00
draft: false
tags: ["Chrome 扩展", "翻译工具", "效率工具"]
repo: "https://github.com/iamnicwu/nForce-translate"
version: "v1.13.0"
summary: "AI 接口被防火墙挡住、必须走指定代理时，在设置页填一条 socks5 / http 代理就行。只代理 AI 接口的域名，其它网站照常直连。"
showToc: true
---

有些网络环境里普通网站能开，但 AI 接口（OpenAI / DeepSeek / 中转站）被挡，必须经由指定的 HTTP 或 SOCKS5 代理才能出网。这一版加了「AI 代理」，做法和 nforce-tools 一致。

## 为什么是 PAC，不是一个 proxy 参数

浏览器扩展里的 `fetch()` 不能像 Node 那样给单个请求传 proxy。Chrome 扩展唯一能改代理的入口是 `chrome.proxy` API —— 那会把**整个浏览器**的流量都指过去，显然不行。

所以这里用一份 PAC 脚本，**只把两个 AI 接口地址的域名**（翻译模型一个、润色模型一个）指到自定义代理，其余一律 `DIRECT`：

```
if (target === "api.deepseek.com" || target === "relay.example.com") return "SOCKS5 127.0.0.1:1080";
return "DIRECT";
```

普通网页、腾讯 / 微软这些免费引擎完全不受影响。

## 怎么填

- `socks5://127.0.0.1:1080`、`http://proxy.corp:8080`，或省略协议的 `127.0.0.1:7890`（按 http）
- 带账号密码：`http://user:pass@proxy:8080`（密码里的特殊字符可 URL 编码，如 `p%40ss`）
- 留空 = 不使用代理

状态行会直接告诉你结果：`已生效：api.deepseek.com → SOCKS5 127.0.0.1:1080`，或者写错的原因。

## 几个考虑到的细节

- **账号密码不写进 PAC**。PAC 返回值没有凭据语法，带认证的代理走 `chrome.webRequest.onAuthRequired` 在后台补 407 的凭据，并且只补给出挑战的代理主机 / 端口。
- **不抢别人的代理**：如果代理已被其它扩展或系统策略接管，会明确报错而不是硬写。
- **清空只清自己的**：只有当前代理是「本插件设的」才撤销，不会误清系统代理或其它扩展的设置。
- **不重复写**：每次后台唤醒都会同步一遍，但 PAC 一模一样就只读不写。

## 权限

清单新增 `proxy`、`webRequest`、`webRequestAuthProvider` 三个权限（更新扩展时 Chrome 会提示新权限）。
不填代理地址就不会碰这些 API。

## 一个要说清的副作用

启用自定义代理后，Chrome 的代理设置会由本插件接管一份 PAC：**只有两个 AI 域名走你填的代理，其它一律直连**。
如果你平时靠系统代理上网（比如 Clash 系统代理），启用期间其它网站会绕开它 —— 不需要时把代理地址清空即可恢复。

## 验证

- 单测 118 项：代理串解析（协议 / 账号密码 / IPv6 / 各种写错）、PAC 只命中 AI 域名且不含凭据、`applyAiProxy` 的 set / 幂等 / clear / 被接管 / 无 API、407 监听只对匹配的 challenger 补凭据
- 真机新增 8 条断言，全部通过：
  - 权限恰好是 storage + contextMenus + 代理三项
  - 配了代理 → `chrome.proxy.settings` 真的是 `pac_script`，PAC 含 `target === "api.deepseek.com"` 与 `SOCKS5 127.0.0.1:1080`、`return "DIRECT"`
  - 清空 → PAC 撤销，控制权回到 `controllable_by_this_extension`
  - 设置页写错代理 → 拦住不存并说清哪里不对；写对 → 自动保存并显示 `已生效：api.deepseek.com → SOCKS5 127.0.0.1:1080`
  - **端到端**：本地起一个假代理，AI 请求真的被送进去了（代理收到 `CONNECT api.deepseek.com:443`）
  - **端到端 407**：假代理要求账号密码，后台 `onAuthRequired` 补上凭据后重试成功
- 说明：同一次真机里另有 14 条依赖外网的翻译断言失败（腾讯接口当前连不上、有道演示接口改成要登录、MyMemory 返回 429），是外部服务状态问题，与本次改动无关；默认引擎微软与海词、Bing 通道均正常。
