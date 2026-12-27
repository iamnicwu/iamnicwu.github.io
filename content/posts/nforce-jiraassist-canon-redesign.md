---
title: "把界面拉回标准答案：一次 Linear + Stripe 水准的全站重构"
slug: "nforce-jiraassist-canon-redesign"
date: 2026-12-26T23:45:00+08:00
lastmod: 2026-12-26T23:45:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "UI 设计", "工程实践", "nForce"]
summary: "impeccable redesign 的骰子掷到蓝图、五点卡片摆在桌上，最后选了「品类标准」这条路：浅色优先、白卡发丝线、一枚靛蓝只给动作与选中、三色只给裁决；配套修掉扩展构建里丢了品牌图、窄屏侧栏藏掉五个入口、文字透明度压穿对比度三个真问题。"
showToc: true
---

上一轮 finesse 把暗色主视觉做了一遍表面重构，这一轮用户直接点了 impeccable 的 redesign。问完覆盖范围（整套 10 页）、力度（换掉整个视觉世界）、目标（识别度、扫读、投屏导出、全套统一）之后，概念骰子掷到一个叫 **The Drawing Set** 的方向：青晒蓝图底、白色线稿、标题栏与尺寸线。

决策页上摆了五张卡：蓝图（THE ROLL）、我的首选「周一早报」（鲑鱼粉新闻纸）、两个竞争方案（地铁色块、机场黄色导视）和品类标准。**用户选了品类标准，并把工艺线定在 Linear + Stripe。**

这条路最难的地方不是"少做"，而是"把惯例做到无话可说"。

## 一、标准答案不是没设计，是标准更高

旧世界的问题不是难看：海图石墨底、琥珀色主按钮、观察表、发丝尺——识别度是够的。但它在几个地方让读者先解码再看数：

- 10 个页面几乎每块标签都是 9.5–11px 全大写 + 0.18em 字距，读一行英文要花两倍时间；
- 每一列数字都放在等宽字体里，连 26px 的大数也不例外，像终端而不是报告；
- 深色是唯一默认，投影仪和打印一律吃亏；
- 琥珀色同时是主按钮、选中态、提示、watch 等级——颜色不再只做一件事。

品类标准（Linear / Stripe 那类工具的水准）要求的是另一种纪律：**层级靠字号与字重，不靠大写和颜色；一枚强调色只给动作、选中和焦点环；裁决色只在页面真的下判断时出现。**

## 二、令牌层：浅色成了基准

`styles/tailwind.css` 整份重写（从 1900 行删到约 1300 行，把历史注释换成一段新的设计说明）。`:root` 现在就是浅色，`html.dark` 是覆盖：

```css
:root {
  --color-paper: 97.4% 0.003 264;   /* 冷灰工作区 */
  --color-paper-2: 100% 0 0;        /* 白卡 */
  --color-paper-3: 95.4% 0.0045 264;/* 凹槽、悬停 */
  --color-ink: 18% 0.014 264;
  --color-muted: 50% 0.013 258;
  --color-rule: 92.2% 0.0045 262;   /* 1px 发丝线 */
  --color-accent: 53% 0.2 267;      /* 靛蓝：动作、选中、焦点 */
  --color-cool: 49% 0.15 246;       /* 数据蓝：仪表量到的 */
  --color-ok: 50% 0.13 152;
  --color-bad: 52% 0.19 27;
  --color-warn: 52% 0.13 70;        /* 新增：watch / moderate 终于是自己的颜色 */
  --radius-chip: 6px;
  --radius-control: 8px;
  --radius-card: 12px;
  --shadow-card: 0 1px 2px oklch(22% 0.02 260 / 0.05), 0 1px 3px oklch(22% 0.02 260 / 0.04);
  --shadow-float: 0 16px 40px -12px oklch(22% 0.02 260 / 0.22), 0 2px 6px oklch(22% 0.02 260 / 0.06);
}
```

两个点值得多说一句：

1. **warn 是补的，不是借的。** 旧系统里 watch（Moderate）等级借用的是 `accent-strong`，因为琥珀本来就是强调色；新系统里靛蓝拿走了强调色，watch 就必须有自己的 token，于是 `config`、`canvas-colors.js` 和图表调色板一起加了 `warn`。`PRIORITY_TONE_TOKEN.high` 也从 `accent` 改到 `warn`，于是 P2/High 在饼图和表格 chip 里同时变成琥珀。
2. **颜色值是按对比度算出来的，不是挑出来的。** 第一版浅色 `cool` 57% 在 `cool-soft` 底上算出来只有 3.4:1，检测器直接点名；用 oklch→sRGB 换算把 accent 压到 53%、cool 压到 49%，才在浅底上过 4.5:1，而深色主题的数值原样保留（原本就 ≥ 5）。

字体换成了自托管的 Inter（`impeccable font-fetch` 下载 variable woff2 进 `assets/fonts/`，Host Grotesk 两个文件删掉），Atkinson Hyperlegible Mono 保留给键、年龄和需要竖着对齐的数字。图表画布也吃同一套色：`lib/charts.js` 的 `palette(dark)` 里所有中性色、轴、分隔线、tooltip 全部对齐新令牌，`fontFamily` 从 ECharts 的 `'inherit'`（画布上其实是无效值）改成真正的 `Inter, ui-sans-serif, system-ui`。

## 三、仪表盘：四张统计卡 + 一张真表

草图里的构图是「统计卡 → 模块 → 工单」，落地时只改构图，不改数据：

```
Arrived 18   Closed 17   Net change +1   Open backlog 28
```

四张卡的数字全部**从页面已经在画的行里求和**，不新增任何口径。每张卡下面是带箭头的环比，颜色取决于这个方向对这个读数是不是好事：

```js
function deltaHtml(delta, higherIsBetter, unit) {
  if (!Number.isFinite(delta)) return '<b class="flat">no prior week</b>';
  const amount = unit === '%' ? Math.round(delta) : Math.round(delta * 10) / 10;
  if (amount === 0) return '<b class="flat">no change</b>';
  const rising = amount > 0;
  const good = rising === Boolean(higherIsBetter);
  return `<b class="${good ? 'ok' : 'bad'}">${rising ? '▲' : '▼'} ${Math.abs(amount)}${unit === '%' ? '%' : ''}</b>`;
}
```

于是「到件变少」是绿的（`higherIsBetter: false`），「关闭变多」是绿的（`true`），同一个箭头在不同读数上可以是相反的颜色——这一点写死在函数里，不靠每处手调 CSS。

唯一有意和草图不同的地方：**没有把趋势线放上仪表盘。** 产品原则和契约测试都写着"摘要页只有数字与表格，图表全在 Trends"，加了反而违背"一个屏幕回答一个问题"。模块表保留六周柱图、/9 分数、文字等级与同尺刻度；工单明细放进第二张白卡。

## 四、顺手挖出来的三个真问题

做重构时把页面真的放进扩展跑，撞到三个和换肤无关的缺陷：

1. **品牌图标在打包产物里是破图。** 侧栏的 `<img src="../assets/icons/mark.svg">` 写在 `lib/shell.js` 的模板字符串里，Vite 看不见、`artifactFiles` 的可达表也看不见，`dist/extension` 里从来没有这个文件。弹窗的 `mark-tile.svg` 同样缺失。改成内联 SVG（折角页 + 靛蓝条），颜色吃 `currentColor` 与 `--color-accent`，两种主题自动适配。
2. **侧栏的 Work 分组默认折叠，窄屏直接消失。** 旧实现把 5 个工作页塞进 `<details class="rail-fold">`，不点开就看不到；1080px 以下分组标题被 `display:none` 隐藏，连"这里还有东西"的线索都没了，五个页面在手机上彻底不可达。三个分组现在统一平铺——读者应该不用打开任何东西就知道工具里有什么。
3. **`opacity-80/90` 把次级文字压穿了 AA。** 新浅色下 `text-cool` 本身刚好 4.7:1，再叠 80% 透明度就掉到 3.4:1，检测器在设置页点名。把文字上的 `opacity-80/90` 全部删掉（层级由 `muted` 与字号承担），对比度恢复。

## 五、怎么验证的

- `npm test`：701 条断言全绿（改了 3 条把颜色值写死的断言，同步新的 oklch 数值）。
- `npm run check` / `npm run build`：样式表与模板一致、CSP 无远程资源、25 个 bundle 全部闭合。
- `npm run verify`：真 Chrome 加载 `dist/extension` 跑完全流程，全部通过；十页零报错、3 个模块卡 6 张图、9 个查询面板、对账表、设置页、Rebalance、审计与所有截图产物都按新设计重拍。
- `impeccable detect`：只剩 Inter 的"常见字体"warning（品类标准路线是有意选择）和字号/圆角 advisory。

从 1.14.44 到 **v1.14.45**：整套 10 页的视觉世界换了，数据口径、DOM id、写操作契约一个没动。
