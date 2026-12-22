---
title: "nMail v0.3.1：UI 评审优化与自动发布"
slug: nmail-v0-3-1
date: 2026-12-22T15:02:15+08:00
lastmod: 2026-12-22T15:02:15+08:00
draft: false
tags: ["Android", "邮件客户端", "AI 助手", "nForce"]
summary: "UI 评审优化与自动发布。开发流程：接入 PR CI 校验、全绿自动合并、幂等 tag/Release（APK + 源码 zip）与博客自动投稿；新增 tools/ship.mjs 一键发布与版本真源校验。"
showToc: true
cover:
  image: "/post-images/nmail/01-inbox.png"
  alt: "nMail v0.3.1"
  relative: false
---

这一版的主题是 **UI 评审优化与自动发布**。代码与安装包归档在私有仓库的 GitHub Release `v0.3.1`，这里记录更新内容与实际效果。

## 这一版改了什么

- **开发流程**：接入 PR CI 校验、全绿自动合并、幂等 tag/Release（APK + 源码 zip）与博客自动投稿；新增 `tools/ship.mjs` 一键发布与版本真源校验。
- **阅读体验**：修复 HTML 正文段落间距与列表缩进（`MailContent.forTextView`），详情页增加发件人头像与信息分组，安全提示改为带锁图标的圆角提示面。
- **视觉一致性**：输入框统一 12dp 圆角，整理确认页文本按钮对齐正文，主界面提示条改为圆角 tonal 提示面；单账号视图隐藏重复邮箱类型标签、未读主题加粗，设置页操作顺序对齐且删除操作使用危险色。
- **可访问性**：次要文字对比度提升到 WCAG AA；授权行整行可切换、账户类型使用 Radio 语义、动态错误/提示补充 liveRegion；1.3× 字体缩放下按钮与表单不裁切。
- **发布资产**：每个版本附带可安装 APK 与源码 zip，版本文章与中英文、深色模式截图同步发布到 blog.nickwu.fun。

## 界面

![收件箱](/post-images/nmail/01-inbox.png "单账号视图隐藏重复的邮箱类型标签，主题层级与未读状态更清晰")

*单账号视图隐藏重复的邮箱类型标签，主题层级与未读状态更清晰*

![邮件详情](/post-images/nmail/02-detail.png "安全 HTML 排版、发件人信息分组与附件区")

*安全 HTML 排版、发件人信息分组与附件区*

![设置与模型](/post-images/nmail/03-settings.png "多邮箱、默认模型与连接测试，危险操作独立着色")

*多邮箱、默认模型与连接测试，危险操作独立着色*

![深色模式](/post-images/nmail/04-dark.png "深墨色背景下的正文、链接与安全提示对比度")

*深墨色背景下的正文、链接与安全提示对比度*

![整理确认](/post-images/nmail/05-review.png "AI 整理前逐项确认，按钮与正文左对齐")

*AI 整理前逐项确认，按钮与正文左对齐*

## 安装与升级

1. 在私有仓库的 Release 页面下载 `nMail-v0.3.1.apk`
2. Android 8.0（API 26）及以上可直接安装；已有版本覆盖安装会保留本机配置与缓存
3. 在设置里添加邮箱与模型，Gmail / Microsoft OAuth 客户端 ID 需在构建时通过 Gradle 属性注入

## 关于 nMail

nMail 是一个原生 Android 邮件客户端：支持通用 IMAP/SMTP、Gmail 与 Outlook / Microsoft 365，多厂商 AI 模型按邮箱绑定；只在手动选信并确认后整理主题与正文，不包含附件。界面采用深墨、象牙白与钴蓝的克制配色，支持中英文。

更多版本记录可在 <https://blog.nickwu.fun/> 查看。
