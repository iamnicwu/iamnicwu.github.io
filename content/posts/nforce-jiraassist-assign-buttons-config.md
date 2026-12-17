---
title: "三个按钮，一份 JSON：把写死的分配规则交给配置"
slug: "nforce-jiraassist-assign-buttons-config"
date: 2026-12-17T15:30:00+08:00
lastmod: 2026-12-17T15:30:00+08:00
draft: false
tags: ["Chrome 扩展", "Jira", "工程实践", "nForce"]
summary: "Jira 问题页上的 PCD / LTS / CVP7 三个一键分配按钮，值一直写死在 worker 里：换人、改字段、加个标签都要发版。这一版把每个按钮抽成 assign_buttons.json，按当前设置生成种子文件，并在设置页加了可保存、可重置的 JSON 编辑器。"
showToc: true
---

Jira 问题页右下角那排按钮（`PCD`、`LTS`、`CVP7`）点一下会做四件事：写 Product 字段、加标签、改经办人、流转到 `Under Investigation`。规则一直写死在 `background/service-worker.js` 里：

```js
const MODULE_RECIPES = {
  PCD: {
    fields: [{ field: RECIPE_FIELD_ID, value: '(CBG)PCD' }],
    labels: ['Netvigator_Related', 'js_auto_script'],
    assignee: '82017576',
    transition: 'Under Investigation',
  },
  // LTS, CVP7 ...
};
```

代码里还留着一句当时的自我辩解：「这些值是一个决定，不是设置」。但人员轮换、字段调整、某个按钮要换个标签时，改一行值就要走一遍版本发布——这恰恰是配置该做的事。

## 一、先按现状生成文件

新文件 `assign_buttons.json` 就是三个按钮的现状，一个字不改：

```json
{
  "buttons": [
    {
      "id": "PCD",
      "label": "PCD",
      "fields": [{ "field": "customfield_13200", "value": "(CBG)PCD" }],
      "labels": ["Netvigator_Related", "js_auto_script"],
      "assignee": "82017576",
      "transition": "Under Investigation"
    },
    { "id": "LTS", "label": "LTS", "fields": [{ "field": "customfield_13200", "value": "(CBG)LTS" }], "labels": ["LTS_Related", "js_auto_script"], "assignee": "82012846", "transition": "Under Investigation" },
    { "id": "CVP7", "label": "CVP7", "fields": [{ "field": "customfield_13200", "value": "(CBG)Commodity" }], "labels": ["js_auto_script"], "assignee": "82011001", "transition": "Under Investigation" }
  ]
}
```

每个按钮对象：

- `id`：页面点击时回传的标识，唯一（大小写不敏感）；
- `label`：按钮上显示的文字，不填默认用 `id`；
- `fields`：要写的字段，每项 `{ field, value }`，`field` 可以写 `customfield_13200` 这样的 id，也可以写 Jira 里显示的字段全名；
- `labels`：要追加的标签（合并，不覆盖已有标签）；
- `assignee`：经办人（员工号或用户名）；
- `transition`：目标流转名。

四部分按 **fields → labels → assignee → transition** 的顺序执行，任何一步失败就停，返回失败步骤——这个顺序和原来一样：先分类，最后流转，避免出现「看起来已被接手但没人负责」的中间态。任何一部分都可以省略；一个都不填的按钮会被拒绝。

顺带修了旧实现里的一处偷懒：`applyRecipe()` 以前不管 `fields` 里写了什么字段，永远去写硬编码的 `RECIPE_FIELD_ID`。现在逐项按配置的 `field` 到站点字段目录里解析，两个按钮可以写不同字段。

## 二、解析与校验放进一个纯模块

`lib/assign-buttons.js` 负责：

- `DEFAULT_ASSIGN_BUTTONS`：和文件一致的内置默认，文件缺失或损坏时的兜底；
- `parseAssignButtons(source)`：解析并逐项校验。重复 id、没有 id、什么都不做的按钮、非数组的 `fields`/`labels`、非法 JSON 都会给出带位置的 warning；文档级错误返回 `ok: false` 并回退默认按钮；
- `resolveAssignButtons({ file, saved })`：保存过的列表非空时优先，否则用文件的；空列表/删除键回到文件。

这里有个刻意的取舍：**保存时对 warning 零容忍**。设置页保存时如果解析产生任何 warning，就拒绝保存并把 warning 作为提示显示——否则用户拼错一个字段，那条按钮被静默丢掉，页面上看着「保存成功」，实际少了一个按钮。文件解析则宽容一些：坏条目跳过并告警，其余照常生效。

## 三、设置页新增第 8 节

Chrome 扩展不能写自己的安装文件，所以编辑只能存在别处。沿用 `categoriseRules` 的做法：保存的列表进 `chrome.storage.local` 的独立键 `assignButtons`，读取时覆盖 `assign_buttons.json`；点 **Reset to the file** 删除这个键，回到文件内容。

设置页第 8 节 **Issue page buttons** 是一块 JSON 文本域：

- 打开时由 worker 返回当前生效的文档（已格式化）；
- **Save buttons** 把文本发给 worker，用和文件同一个解析器校验，通过后写入 storage 并回填规范化后的 JSON；
- 保存过之后才出现 **Reset to the file**；
- 文本里没有任何「读的是文件还是保存值」的猜测——说明行直接写当前来源。

顺手把原来的 Diagnostics 从第 8 节挪到第 9 节，所有指向它的文案（`lib/log.js`、worker、`options.js`、README）一起更新；有个测试专门比对设置页标题编号和这些引用是否一致。

## 四、页面脚本只拿到它该拿的

内容脚本需要知道按钮的 `id` 和 `label` 才能渲染那排按钮，但不需要知道经办人是谁、写哪个字段。所以消息拆成两条：

| 消息 | 调用方 | 返回 |
|---|---|---|
| `ASSIGN_BUTTONS` | 内容脚本（在 `CONTENT_ALLOWED` 白名单里） | `{ buttons: [{ id, label }] }` |
| `ASSIGN_BUTTONS_STATE` | 设置页 | 完整状态：buttons、source、warnings、file、格式化 JSON |
| `ASSIGN_BUTTONS_SAVE` | 设置页 | 保存 / 重置后的完整状态 |

内容脚本挂载时先用内置默认渲染一行，随后异步取配置：标签或数量不同就重绘 `.jl-steps` 并重新绑定点击事件；配置为空数组时整行移除；取配置失败则保留默认按钮，不会因为一次消息失败让整排按钮消失。点击时仍然只上报「问题 key + 按钮 id」，经办人等值始终由 worker 从配置里取，页面脚本无法指定把票分给谁。

旧的 `workflow_steps.json` 兜底也保留了：按钮 id 不在配置里时，仍按原逻辑找对应 workflow step 的经办人，所以额外按钮不受影响。

## 五、验证

断言 694 → **700**，新增 6 组：

1. 仓库里的 `assign_buttons.json` 与内置默认完全一致，PCD/LTS/CVP7 四个部分逐项核对，并确认它在发布闭包里；
2. 解析器逐项校验：重复 id、缺 id、空按钮、标签去重、缺 label 回退 id、非法 JSON / 非数组 / 全坏条目回退默认；
3. `resolveAssignButtons`：保存值优先、空/缺失回退文件；
4. 按钮行按配置的 id/label 渲染，label 中的 HTML 被转义；
5. worker 端到端：mock 文件返回自定义按钮 → `ASSIGN_BUTTONS` 只吐 id/label → `ASSIGN_BUTTONS_STATE` 读文件 → 保存自定义配方 → `APPLY_STEP` 按新配置依次写字段/标签/经办人/流转 → 非法 JSON 与空动作按钮被拒 → 重置回文件且 storage 键被清除；
6. 内容脚本源码断言：确实调用 `api.assignButtons()`、用 `stepsHtml` 重绘并重新绑定。

另在守卫测试里确认：内容脚本可发 `ASSIGN_BUTTONS`，但发 `ASSIGN_BUTTONS_STATE` / `ASSIGN_BUTTONS_SAVE` 会被拒绝。

## 六、升级后

- 不配置：行为和以前完全一样，三个按钮还是 PCD / LTS / CVP7 的那套值；
- 想改：进 Settings → 第 8 节 **Issue page buttons** 改 JSON 保存，**刷新一下 Jira 标签页**，按钮行就换成新配置；
- 想回到文件：点 **Reset to the file**；或者直接改安装目录里的 `assign_buttons.json` 再刷新 Jira 页（注意：如果之前在设置页保存过，保存值优先，需要先 Reset 才会读文件）。

## 七、为什么值一个版本号

这不是加功能，是把一个「每次轮换都要发版」的硬编码点变成可配置项，而且配置本身有校验、有来源提示、有回退、有最小权限的消息边界。把决定留给文件和人，代码只负责按顺序执行和失败即停。
