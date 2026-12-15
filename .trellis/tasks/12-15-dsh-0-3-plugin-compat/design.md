# 设计：dsh 0.3.0-rc.2 插件兼容升级

## 范围与边界

| 插件 | 现版本 → 目标 | 版本声明 | 代码适配 |
|---|---|---|---|
| dsh-plugin-ollama-usage | 0.2.1 → 0.2.2 | R1 | R2（路由准入） |
| dsh-plugin-suite | 0.2.0 → 0.2.1 | R1 | R2（路由准入）+ R4（list 改 await） |
| dsh-plugin-trellis-statusline | 0.3.1 → 0.3.2 | R1 | R2（两条路由的准入） |
| dsh-plugin-ptc-bash | 0.2.2 → 0.2.3 | R1 | R3（preset 行表 + 测试方言入口） |
| dsh-plugin-web-search | 冻结 | —（不纳入） | — |

不触碰 DSH 安装目录、不写入 profile、不改 `cordis.patch.yml`。

## 1. 版本声明（R1）

每个被改插件的 `package.json`：

- 新增 `engines.dsh: "^0.3.0-rc.2"`（`engines` 对象保留既有 `node` 字段）。按 `dsh-version.md`，`engines.dsh` 一旦存在就单独裁决，DSH peer 不再参与闸门；仍把 `peerDependencies` 的值同步抬到 `^0.3.0-rc.2`，让安装器的 peer 解析与运行时一致。
- `peerDependencies['@deepseek-ai/schemastery']` 保持 `"*"`。
- 不改 `dsh.client`、`dsh.bundle`、`exports`、`files`。

## 2. 路由准入（R2）

### 现状（0.2 契约，已失效）

3 个插件各自实现同一段 `rejected(ctx, req, res)`：调用 `connection.requestRejection(req)`，返回 `undefined` 表示放行，否则写回拒绝码；函数不存在时 fail-closed 503。

### 新契约（0.3.0-rc.2）

- 注册：`ctx.webServer.register({ kind, path, auth: 'required', handler: (req, res, peer) => ... })`。`auth` 缺省即 `required`，但显式写出，避免语义靠默认值。
- 鉴权由 `webserver/authorize` 链路完成（web profile 已挂 `dsh-host-authentication-token`，`dsh-web-app/cordis.patch.yml:274`）；未通过时框架直接回 401/403/503，handler 不再承担。
- handler 第一个判断改为 owner 校验，与官方 `dsh-host-open-in-app`（`lib/index.js:1256-1265`）一致：`peer?.principal?.kind !== 'owner'` → 403。
- 删除各自的 `rejected()` 与其 `console.error('... trust fence unavailable')` 分支；`inject` 里的 `connection` 同步移除（确认该插件没有其它 `ctx.connection` 用法）。
- 既有测试中构造 `connection: { requestRejection }` 的 stub 与断言改为新契约：构造 `peer` 参数，覆盖 401/403 与 owner 放行。

### 逐插件落点

- **ollama-usage**：`lib/index.js:619-632`（`rejected`）、`:745-748`（注册）；`inject` 在 `:592`。调用点 `:691` 起的 `routeHandler(ctx, req, res, rowConfig)` 改收 `peer`。
- **suite**：`lib/index.js:125-135`（fence 函数）、`:166-169`（注册）；`inject` 在 `:25` 只含 `webServer`（`connection` 用 `ctx.get` 软取），确认后删掉。
- **trellis-statusline**：`lib/index.js:505-518`（`rejected`）、`:686-695`（两条 exact 路由循环注册）；`inject` 在 `:676`。两条路由共用同一段准入。

## 3. ptc-bash preset 行表（R3）

### 契约

`docs/design-notes.md:42-46` 已写明：「本预设跟随上游，只多 `dsh-bash-win`（shell）与 `workspace-instructions`（AGENTS.md 链）两行」。因此对齐上游漂移是执行既有契约，不是新决策。

### 行表变更（`presets/ptc-bash/agent.cordis.yml`）

| 我方现状 | 0.3.0-rc.2 上游 | 动作 |
|---|---|---|
| `tool-executor-ptc` / `@deepseek-ai/dsh-tool-executor-ptc` | `tool-registry-ptc` / `@deepseek-ai/dsh-tool-registry-ptc` | 改行 id 与包名；同步改文件头注释（`agent.cordis.yml:16`） |
| `tool-office` / `@deepseek-ai/dsh-tool-office` | `tool-document` / `@deepseek-ai/dsh-tool-document` | 改行 id 与包名 |
| `skill-filesystem` 无 config | 带 `customSkillDirs`（`!!js` 表达式指向 `dsh-agent-preset/skills`） | 补 config |
| `tool-plugin-manager.disabled: true` | `disabled: !!js "!ctx.get('profileContext')"` | 改为上游写法 |
| `tool-fs.config.applyPatch: false` | 无该字段 | 删字段（apply_patch 跟随 edit 默认开启） |

其余行与上游逐行一致（`.scratch/preset-diff.mjs` 已验证只剩上述 5 处差异 + 2 处新增）。

### 工具与测试

- `tools/derive-preset.mjs` 从安装目录的 `dsh-web-app/presets/ptc.patch.yml` 重新推导；若锚点仍匹配则用它生成，否则手工按上表改。
- `test/composition-health.test.mjs:118-120`：`entryListSchema` 改为 `parseEntryYaml`（`@deepseek-ai/cordis-plugin-include` 0.3.0-rc.2 已不再导出前者）。
- `test/preset.test.mjs:23-36,75-78,109`：行 id 期望改新名；`test/manifest.test.mjs:78` 的 peer 断言改 `^0.3.0-rc.2`。
- `docs/design-notes.md` 的版本说明与行表同步更新。

### 不改的部分

`presets/ptc-bash/dsh-bash-win.mjs`、`presets/ptc-bash/workspace-instructions.mjs` 的 API 已核对仍存在：`ctx.tools.register`、`ctx.systemPrompt.section/getSectionOrder('TOOL_BASH')`、`ctx.subprocess`、`ctx.shellEnv`、`ctx.jobs`；事件 `system-prompt/assemble`、`tools/result`、`agent/pre-step`、`session/event` 仍在。`system-prompt/assemble` 的插值发生在 waterfall 之后（`dsh-system-prompt/lib/index.js:685-700`），追加 section + variables 的写法继续成立。

## 4. suite 名册读取（R4）

`lib/index.js:73` 改为 `await agentPresets.list()`（函数改为 async 或把调用点移到 async 语境，读 `.presets` 或数组，二者兼容）；`buildStatus` 的调用链相应等待。因状态板 UI 已砍，只改这一处，不做新展示。

## 5. 兼容性、风险与回滚

- 每个插件是独立 git 仓库且未提交；改动前不需要额外备份，回滚 = `git checkout -- <file>`（不自动提交）。
- 风险点 1：`auth: 'required'` 依赖 Token provider；web profile 已挂载。若某个 profile 不挂 Token，路由回到 503（框架行为，不再由插件兜底）。
- 风险点 2：客户端 0.2.3-alpha.2 的 React 19 / list item 根 / Factory 根 / 标准 props。已核实 4 个客户端 bundle 只用 `React.createElement`、对象 ref 与带块体的回调 ref，CSS 只对 `[data-slot="conversation.input.dock"]` 出口设样式（无 `>` 直接子选择器）——无已知硬断点，列为真机回归项。
- 风险点 3：`workspace-instructions` 的消息过滤依赖 `source.kind === 'agent-instructions'` 与 `source.baseline === true`；0.3.0-rc.2 仍产出该标记，但需真机确认不重复注入。
- 风险点 4：`tool-fs.applyPatch` 跟随上游后 `apply_patch` 工具会出现在该预设中；这是契约要求的对齐，若用户不接受需在审核时推翻 D3。
