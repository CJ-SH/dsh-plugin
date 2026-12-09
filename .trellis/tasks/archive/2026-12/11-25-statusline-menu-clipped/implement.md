# Implement: statusline 下拉 portal 化

## 前置

- 依赖事实：`react-dom` 在平台种子表内（PRD 第 6 条）。
- 动手前读：`.trellis/spec/` 相关条目、`dsh-plugin-trellis-statusline/docs/design-notes.md` 第 4/5 节（座位与裁剪决策）。
- 备份：改 `lib/client.js` 前按工作区约定备份到 `backups/trellis-statusline-<日期>/`。

## 步骤（顺序执行，每步可单独验证）

1. **bundle 顶部**（`lib/client.js:29` 附近）：加 `const ReactDOM = require('react-dom')`，并同步注释"种子模块"。
2. **CSS 数组**（`:131-173`）：按 design 3.4 改 `.trellis-statusline-menu` 的定位与 `max-width`；新增 `.trellis-statusline-menu[data-placement="above"]` 不需要额外规则（坐标全内联），如需要仅加注释。
3. **`useTaskPill` 内**（`:404-655`）：
   a. 新增 `menuRef`、`placement`/`position`（`useState`）。
   b. 新增 `measure()`：读 rect + 视图尺寸、算 `{placement, style}`（design 3.2 公式），取不到就返回 `null`。
   c. `useLayoutEffect([menuOpen])`：打开时 `measure()`；打开期间挂 `scroll`/`resize`（`{passive:true}`），关闭时移除。
   d. 关闭判定（`:529-533`）：`inside = root.contains(target) || menuRef.current?.contains(target)`。
   e. 两个渲染点（`:589-599`、`:636-640`）：菜单元素加 `ref: menuRef`、`data-placement`、`style: position?.style`，并用 `ReactDOM.createPortal(menu, document.body)` 包裹（`menuOpen` 为假时不创建）。
4. **测试**：按 design 第 4 节改 `test/client.test.mjs`、`test/cell.test.mjs`、`test/integration.test.mjs`。
5. **文档**：`docs/design-notes.md` 增补一节「Why the dropdown portals (2026-11-25)」，记录裁剪锚点、契约原文、两个邻居的先例、以及"为什么不用平台 Menu"；`README*.md` 若描述了菜单行为则同步一句。

## 验证命令

```powershell
cd D:\project\dsh\dsh-plugin\dsh-plugin-trellis-statusline
node test/host.test.mjs; node test/client.test.mjs; node test/cell.test.mjs; node test/integration.test.mjs
```

手工（AC7）：本机 dsh 0.2.2-rc.5 的 GUI，在有活动任务的会话里点开头部药丸与空白会话 dock 药丸各一次；截图（修复前后同场景同视口），并确认 DevTools 里 `.trellis-statusline-menu` 的父节点是 `body`。

## 风险文件与回滚点

| 文件 | 风险 | 回滚 |
| --- | --- | --- |
| `lib/client.js` | 单文件承载两半渲染与样式；`require` 写错会让整半不加载 | 用 `backups/` 副本整文件还原 |
| `test/cell.test.mjs` | fake DOM 需新增 body/rect/视图尺寸，改错会让后续断言全红 | 单文件还原 |

## 实施结果（2026-11-25）

- `lib/client.js`：加 `require('react-dom')`；`.trellis-statusline-menu` 改 `position:fixed` + 视口夹取；
  `useTaskPill` 新增 `menuRef`/`position`、`measure()`、`dropdown()`（`createPortal(menu, document.body)`）
  与开合期的 `scroll`/`resize` 重定位；关闭判定同时检查药丸与菜单。
- 测试：三个 harness 补 `react-dom` 假实现、`document.body`、可量测节点、视口尺寸；新增「菜单在 body 的
  portal 里」「下方/上方两种 placement」「开关菜单时 0→2→0 的视口监听」断言；`client.test.mjs` 增一条
  「菜单规则必须是 fixed、不能是 absolute」。
- 结果：host 84/84、client 75/75、cell 98/98、integration 24/24。
- 实机验证：dsh 0.2.2-rc.5 GUI，工作区药丸点开，下拉正常绘制（截图在
  `backups/trellis-statusline-20261125/{before-menu-clipped,after-menu-visible}.png`）。
- 追加修复（同日）：portal 后菜单不再继承 `.trellis-statusline` 的 `12px/18px`，字号变大；
  `.trellis-statusline-menu` 上补 `font-size:12px;line-height:18px`，并加一条样式断言固定它。
  实机复看字号与药丸一致（`after-menu-type-fixed.png`）。
- 撤回项：peer 范围无需改动（见 PRD 第 7 条）。

## task.py start 前的检查

- PRD 无阻塞开放问题；design/implement 已评审通过。
- 用户已对最终规划摘要明确批准。
