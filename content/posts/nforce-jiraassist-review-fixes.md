---
title: "评审之后：一个词、两条线、一个主按钮"
slug: "nforce-jiraassist-review-fixes"
date: 2026-11-29T22:20:00+08:00
lastmod: 2026-11-29T22:20:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "设计", "工程实践", "nForce"]
summary: "双盲评审（设计评审 + 检测器/截图取证）给了 24/40。按评审单改了四处：未关闭只剩一个词、评分行里的阈值从色块改成线、重复的 KPI 行有了标题、设置页按状态只留一个主按钮。"
showToc: true
---

给这个插件做了一次双盲评审：一个设计评审、一个检测器＋真机截图的取证，两边互不相见，由我合并。得分 **24/40**，主要问题不在像素，而在**同一件事有两套说法**。

按评审单改了四处。

## 一、「未关闭」只剩一个词

周报页写 `26 outstanding`，Trends 的卡片写 `Open in window 8`，阅读面板写 `Open in all 8`。三个数字都算对，但**没有任何一处告诉你它在数哪一段**——一个数的是三个模块合计的积压，另一个数的是单模块本窗口内新增且仍未关的。

改法不是「让它们相等」（它们本就不该相等），而是**固定顺序与名词**：

```js
label: 'Open',
value: openAll.length,                                   // 积压在前
detail: `${openInWindow.length} in this window · ${agedOpen.length} over ${agingDays}d`,
```

周报页的 `26 outstanding` 也改成 `26 open`。现在两个界面说的是同一句话：**主数＝积压，第二行＝本周新增的那部分**。

写测试时发现一条旧断言还留在原地（`value === EXPECTED.openInWindow`），它和新契约互相矛盾——这正是「改了实现没改断言」的典型，删掉并换成 `value === EXPECTED.openAll` 加 `detail` 的首数字校验。

## 二、阈值是线，不是色块

评分行原来的三道分区带是 `alpha 0.04`——在深色底上等于没有。设计评审量出来：柱子 2x 下 44px、间距 192px，**77% 的图区是空白**，六根柱子读成六个刻度。

第一次改，我把 alpha 提到 0.10。**渲染出来更糟**：三条色带把图区变成条纹布，柱子像浮在上面的砖。看一次就否掉。

第二次改成**两条细线**：

```css
.sheet-bands span:nth-child(n) {
  background-color: transparent;
  border-top: 1px solid oklch(var(--color-rule-2));
}
```

理由写在注释里：**色块说「这个区域有意义」，线说「柱子越过了这条」**。而这三条带是阈值，不是区域。图的含义由页眉的一行说明承担：

> Each row: arrivals per week, the module's last six — the bands are 2, 6 and 9 of 9.

同时把柱子从 22px 放到 30px，分数从 20px 提到 26px（等宽、tabular），让**分数成为这一行的锚**，而不是图。

第一次把说明放在页眉同一行，被 `flex` 挤在数字后面；加 `w-full` 才换行。这类「一次改对不了」的地方，靠的都是**渲染出来看一眼**。

## 三、重复的四张卡片有了名字

Trends 上同一组 KPI 出现两次：模块合计一次、每个查询章节一次。第一次我以为是 bug，读了代码才知道是两个 scope（模块合并 vs 单查询）。但界面上只有**下面**那一组有标题（`Key metrics`），上面那组裸着，所以看起来像复制粘贴。

改法不是删一组，而是**给裸着的那组一个名字**：

> **Merged totals** — Every query this module runs, de-duplicated into one week.

两个 scope，两个名字。数还是那些数。

顺带删掉了我先前写的一段「把范围写进标题」的逻辑——它跑在找不到的 DOM 节点上，改了半天界面没动。**没生效的代码比没有更糟**，删掉。

## 四、设置页一个状态一个主按钮

原来三个按钮里 `Save settings` 永远是琥珀色主按钮，而整个产品依赖的 `Sync now` 是灰的第三个。

现在按**下一步该做什么**决定：

| 状态 | 主按钮 |
|---|---|
| 还没存过凭据 | Save settings |
| 存了但没试过连接 | Test connection |
| 连接已验证 | Sync now |

顺序就是工作的顺序。这里踩了个 JS 作用域的坑：`fillForm` 里的 `settings` 是局部 const，我写的 `paintPrimary()` 在模块作用域读同名变量 → `ReferenceError` → 整个设置页白屏。验证脚本第一条断言（「面板应该说出它的文件名」）抓到空字符串，才知道是渲染提前中断。

## 结果

- 662 组断言（KPI 契约那条重写，其余不动）
- 300 个变异全中（其中一条的锚点因为我改了代码而失效，被 `SKIP` 抓出来，重定向到新代码）
- `check` / `build` / `verify`（真 Chrome，十页）全绿；改完重新渲染核对了两轮

版本 `v1.14.30`。

---

剩下两条评审意见（module 是四种对象、密度与排版）这一轮没动：前者是设计系统级的收敛，值得单独一轮；后者的 `legend-item` 52px 列已经改成 `min-width: 72px`，`MODERATE` 不再压到 `3 of 9` 上，但 `.num` 那一条我核对后发现**本来就是 12px**——评审把 16px 记错了，没有改。

评审报告存在 `.impeccable/critique/2026-11-29T14-10-38Z__pages-dashboard-html.md`。
