# Design: 把 statusline 下拉移出宿主裁剪容器

## 1. 问题定位（证据链）

```
header(不裁剪) > titleRow(container-type:inline-size) > titleCluster(overflow:clip + mask-image)
  > headerActions > [data-slot=conversation.session.header.actions] > span.trellis-statusline(position:relative)
    > ul.trellis-statusline-menu(position:absolute; top:calc(100% + 6px))
```

- 裁剪/遮罩来源：`dsh-client-ui-conversation/src/client/skeleton/ConversationRoot.module.css:91-102`。
- 契约要求：`.../lib/types/client/contract/slots.d.ts:261`、`:341-343`。
- 结论：任何留在树内的浮层都会被裁；`z-index` 无法解决；dock 座位规则相同，所以两处必须一起修（它们共用 `useTaskPill`，一处改完即可）。

## 2. 候选方案

| 方案 | 做法 | 判定 |
| --- | --- | --- |
| A. 自建 portal + `position:fixed` + JS 量测 | `createPortal` 到 `body`，按药丸 rect 算坐标，滚动/缩放重算 | **采用**：跨浏览器、可在现有 fake-DOM harness 里断言，保留 `ul/li` 语义 |
| B. 改用平台 `Menu`（`@deepseek-ai/dsh-client-ui-primitives`，`portal align="start" anchor`） | 与 `agent-preset` 邻居一致 | 否决：`Menu` 是"可选动作菜单"（`items/onSelect/selectedId`），本下拉是只读信息列表，语义不符；且把行结构塞进 `label` 节点、依赖未公开文档的第三方 API |
| C. 换到不裁剪的座位（`header.utilities` / `header.corner`） | 不动渲染代码 | 否决：改变 UX 位置（design-notes 记录标题旁才有宽度），且 dock 座位仍被裁剪 |
| D. 覆盖宿主 CSS（`:has()` 定位 `.titleCluster` 设 `overflow:visible;mask:none`） | 一行 CSS | 否决：与宿主刻意行为对抗（裁剪是为了不让动作溢出压到 "更多" 按钮），依赖 hashed 类名，且平台契约明确要求 portal |

## 3. 选定设计（A）

### 3.1 渲染形态

- 常量 `const ReactDOM = require('react-dom')`（种子模块，`PLATFORM_MODULES` 含 `react-dom`）。
- 菜单节点由 `ReactDOM.createPortal(menuElement, document.body)` 返回；`menuOpen` 为假时不创建 portal。
- 树内保留：药丸 + `.trellis-statusline` 根 span（持有 `ref: rootRef`，用于量测与点击判定）。

### 3.2 定位

打开时（`useLayoutEffect`，依赖 `menuOpen`）与 `scroll`/`resize` 时重算：

```
const rect = rootRef.current.getBoundingClientRect()
const vw = view.innerWidth, vh = view.innerHeight
const menuMax = Math.min(460, vw - 24)          // 与 CSS max-width 一致
const left = clamp(rect.left, 12, Math.max(12, vw - 12 - menuMax))
const below = vh - rect.bottom - 18             // 12px 边距 + 6px 间距
// 下方不足 240px 就向上弹（dock 座位贴近视口底部）
placement = below >= 240 ? 'below' : 'above'
below: style = { top: rect.bottom + 6, left, maxHeight: Math.min(420, Math.max(120, below)) }
above: style = { bottom: vh - rect.top + 6, left, maxHeight: Math.min(420, Math.max(120, rect.top - 18)) }
```

- `view` = `window`（浏览器）或 `document.defaultView`（harness）；取不到 rect 或视图尺寸时**不写内联坐标**，由 CSS 兜底 `top:12px;left:12px`（保证"至少可见"，便于 harness 断言"无布局时不抛错"）。
- `data-placement="below"|"above"` 写到菜单上，作为可断言、可调样式的钩子（`cell.test.mjs:570` 现有断言"无方向标记"随之更新）。

### 3.3 关闭规则

- 保持 `client.js:527-543` 的 document `pointerdown` + `Escape`，但"内部"判定改为 `rootRef.current?.contains(target) || menuRef.current?.contains(target)`（portal 后菜单已不在 `rootRef` 子树内）。
- 新增 `menuRef`，挂在 portal 出来的 `ul` 上。
- 滚动/缩放：重新定位，不关闭（下拉跟随药丸，行为更接近原生）。

### 3.4 CSS 变更（`lib/client.js` 的 `CSS` 数组）

- `.trellis-statusline-menu`：`position:absolute;top:calc(100% + 6px);left:0` → `position:fixed;top:12px;left:12px`（内联坐标覆盖），`max-width` 由 `min(460px,80vw)` → `min(460px,calc(100vw - 24px))`；其余（`z-index:100`、`overflow:auto`、圆角、阴影、token 颜色）不动。
- `.trellis-statusline` 的 `position:relative` 保留（无副作用，且是量测锚点）。

### 3.5 兼容与回滚

- 兼容：`react-dom` 是平台种子；老版 dsh 上 portal + fixed 同样成立（不依赖 0.2.2 的新 CSS）。
- 回滚：改动集中在 `lib/client.js` 的 CSS 数组、`useTaskPill` 内部与 bundle 顶部一行 require；回滚即还原这三处 + 三份测试。
- 风险点：若 `react-dom` 不是种子（已排除，见 PRD 第 6 条证据），bundle 会在 materialize 阶段整体报错——表现是"药丸彻底消失"，第一次加载即可发现，回滚成本一行。

## 4. 测试策略

- `test/client.test.mjs`：`requires only react` → `['react','react-dom']`；样式表断言保留。
- `test/cell.test.mjs`：fake `react-dom.createPortal(node, container)` 返回 `{ type:'portal', container, children }`；fake `document` 补 `body` 节点；fake 节点补 `getBoundingClientRect()`，`defaultView` 补 `innerWidth/innerHeight`；断言改为"菜单在 body 的 portal 里"、"下方/上方两种 placement"、"内部点击不关闭、外部关闭"、"关闭后监听归零"（替换现有"绝无 resize 监听"断言）。
- `test/integration.test.mjs`：`:360`、`:415` 的 `findByClass(opened, 'trellis-statusline-menu')` 改为从 portal 记录里取菜单。
- `test/host.test.mjs`：不动。
