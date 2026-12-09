# PRD: statusline 下拉菜单在会话页不可见（dsh 0.2.2 头部裁剪）

## Goal / 用户价值

Trellis 状态药丸在「已开始对话」的页面里点开后，任务树/工作区任务下拉**完全看不到**（DOM 中存在、屏幕上没有）。本任务按 dsh 0.2.2 的槽契约把下拉移出宿主裁剪容器，让两个座位——会话头部 `conversation.session.header.actions` 与空白会话的 `conversation.input.dock`——都能正常弹出。

## Background / Confirmed Facts（含锚点）

1. **座位在裁剪容器内**（dsh 0.2.2-rc.5，`dsh-client-ui-conversation`）：`src/client/skeleton/ConversationSession.tsx:150` 的 `.titleCluster` 包住 `:205` 的 `.headerActions`，后者 `:206` `renderSlot('conversation.session.header.actions', {})`。
2. **裁剪 + 遮罩**：`src/client/skeleton/ConversationRoot.module.css:91-102` `.titleCluster{... overflow:clip; mask-image:linear-gradient(...)}`；`.header`(:23-31)、`.titleRow`(:65-82，`container-type:inline-size`) 本身不裁剪。
3. **平台契约明文要求 portal**：`lib/types/client/contract/slots.d.ts:261` — "Title-adjacent Session actions in ascending order; **overflow is clipped and faded before the utilities, so overlays must portal**."；dock 座位同规（`:341-343` "fixed overlays must portal to the document body because the docked composer contains them"）；lineage 座位同规（`:255`）。
4. **插件实现（问题所在）**：`lib/client.js:132` `.trellis-statusline{position:relative}`、`:165` `.trellis-statusline-menu{position:absolute;top:calc(100% + 6px);left:0;z-index:100}`；渲染点 `:589-599`（工作区列表）、`:636-640`（任务树）、根 span `:643-654`（`ref: rootRef`）。绝对定位后代落在第 2 条的裁剪框外 → 被裁掉、被 mask 抹掉，`z-index` 无效。
5. **平台既有做法（两个邻居）**：同一行的 `agent-preset` 用 `Menu … portal align="start" anchor={…}`（`dsh-client-ui-agent-preset/src/client/AgentPresetSeat.tsx:164-203`）；`job-list` 用 `createPortal` + `position:fixed; z-index:100`（`dsh-client-ui-jobs/src/client/JobListAction.tsx:596`、`JobListAction.module.css:83-101`，注释 "Portaled above the right sidebar (at most 40) and below modal overlays (1000)"）。
6. **`react-dom` 对插件 bundle 可用**：前端种子模块表在 `dsh-web-frontend/dist/assets/index-Ciz7DZxv.js` 的 `PLATFORM_MODULES` 字面量里，含 `react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`、`@deepseek-ai/dsh-client-ui-primitives` 等；loader 先查种子表（`dsh-client-modules/src/client/system.ts:328-339`）。因此加 `require('react-dom')` 不需要改 `dsh.client.inject`。
7. **（规划期假设，实施前已撤回）** 曾怀疑 `peerDependencies.@deepseek-ai/dsh = "^0.2.0-rc.1"` 不满足 0.2.2-rc.5。核实结论：dsh 的兼容性检查用 `semver.satisfies(runtime, range, { includePrerelease: true })`（`dsh-app-boot/src/plugin-compatibility.ts:51-53`、`:62-73`），实测该范围**接受** `0.2.2-rc.5`、拒绝 `0.3.0-rc.1`；`docs/design-notes.md` §7 早已记录这条规则。**清单无需改动**，R6/AC8 作废。

## Root Cause

dsh 0.2.2 起会话标题行新增 `.titleCluster{overflow:clip; mask-image}`，并同步在槽契约里写明「该座位内的浮层必须 portal」；插件仍用树内 `position:absolute` 定位下拉，于是被宿主裁剪/遮罩。药丸本身在裁剪框内，**只有下拉受影响**——这正好对应「已开始对话的页面里看不到菜单」。

## Requirements

- **R1** 下拉改由 `createPortal` 渲染到 `document.body`；药丸仍在原座位、原位置，两个座位共用同一实现（`useTaskPill`）。
- **R2** 定位：`position:fixed`，打开时按药丸 `getBoundingClientRect()` 计算；下方可用高度 < 240px 时向上弹；水平 12px 视口内边距，右侧按菜单最大宽度夹住；`max-height` 按可用空间收紧。
- **R3** 跟随与关闭：窗口 `scroll`/`resize` 重新定位（passive）；外部 `pointerdown` 关闭（菜单内部不算外部）；`Escape` 关闭；会话切换/座位失效关闭（沿用 `lib/client.js:514-543` 的既有规则）。
- **R4** 视觉与语义不变：`ul/li` 结构、`data-depth`/`data-current`/`title` 属性、行内 `[priority] title · state`、缩进、当前任务高亮、`aria-label`、`z-index:100`；药丸的 `aria-expanded`/`aria-haspopup` 保持。
- **R5** bundle 增加 `require('react-dom')`（种子模块，无需新增 inject）。
- **R6** 文档：`docs/design-notes.md` 增补「为什么必须 portal（含裁剪锚点）」、新的定位/关闭规则，以及一条「药丸在、下拉不显示」的排障条目。

## Acceptance Criteria

- [ ] **AC1** 两个座位点开药丸后，`.trellis-statusline-menu` 出现在 `document.body` 之下，且不在药丸祖先链内。
- [ ] **AC2** 打开后（无滚动/缩放）菜单完整可见：间距 6px、左右不越出 12px 内边距、不被裁剪或遮罩。
- [ ] **AC3** dock 座位（贴近视口底部）向上弹出，菜单不被视口底边截断。
- [ ] **AC4** 点击菜单内部不关闭；点击外部或按 Escape 关闭；关闭后 scroll/resize 监听计数归零。
- [ ] **AC5** 行内容、缩进、高亮、aria 与现状逐项一致（既有断言迁移后仍通过）。
- [ ] **AC6** 插件 `npm test`（host/client/cell/integration 四个 harness）全绿。
- [ ] **AC7** 手工验收：本机 dsh 0.2.2-rc.5 GUI，在有活动任务的会话里两个座位各打开一次，留修复前后截图。


## Out of Scope

- 不换座位、不动药丸位置与样式；不覆盖宿主的 `.titleCluster` CSS（裁剪是宿主刻意行为："The cluster clips them, hit testing included, so the next control keeps every click"）。
- 不改 Host 半（路由、扫描、信令、响应形状）。
- 不发版、不 commit/push（需用户另行明确同意）。

## Assumptions（被推翻则回到规划）

- **A1** 症状是「药丸可见、下拉不可见」，不是整个药丸消失。依据：用户点名的是 `.trellis-statusline-menu` 这个菜单元素；且静态分析显示药丸位于裁剪框内、下拉位于框外，`.headerActions` 是 `flex:none`、标题有 220px 省略上限，不会把药丸挤出去。
- **A2** 目标浏览器支持 `position:fixed` + `getBoundingClientRect`，不依赖 CSS anchor positioning（故不照抄平台 `anchor()` 写法）。

## Open Questions

（无。规划期的 peer 范围疑点已核实并撤回，见 Confirmed Facts 第 7 条。）
