# dsh 0.3.0-rc.2 插件兼容升级

## Goal

让工作区里仍在用的 4 个自制插件重新兼容 DSH 0.3.0-rc.2：全部修复被版本闸拒绝的问题，并针对已删除/已变更的接口做适配，使插件能重新加载且原有功能（路由、面板、预设）可用。`dsh-plugin-web-search` 按用户决定不纳入、冻结在 0.2.x。

## Background（已核实的事实）

### 运行环境与加载闸
- 运行版本 0.3.0-rc.2（`@deepseek-ai/dsh/package.json:4`、`dsh-app-boot/package.json:4`；`getDshRuntimeVersion()` 实测 `0.3.0-rc.2`）。
- 兼容闸在 `dsh-app-boot/lib/index.js:1458`（`evaluatePluginCompatibility`）：bundle 在 `loadProfileDirectory`（:3054）不满足即被整包跳过；行在 `preflight`（:3566）被 disabled。匹配用 `semver.satisfies(..., { includePrerelease: true })`（:1423）。
- 实测 4+1 个插件全部被拒：`peerDependencies['@deepseek-ai/dsh'] = ^0.2.0-rc.1` 不接受 `0.3.0-rc.2`（脚本 `.scratch/compat-check.mjs`）。
- `~/.dsh/profiles/web/package.json` 用 `link:` 安装：ollama-usage、ptc-bash、suite、trellis-statusline；web-search 未安装。

### 硬断点（必须改代码）
1. **`connection.requestRejection` 已删除**：`docs/upgrade-guide/v0.2.2-rc.2/connection-page-peer/guide.md`；`dsh-client-connection/lib/index.js:419` 现为 `admit(request)`。影响 3 个已装插件：`ollama-usage/lib/index.js:621,627`、`suite/lib/index.js:129,130`、`trellis-statusline/lib/index.js:507,513` —— 缺该函数时主动 fail-closed 返回 503，路由全死。
2. **`webServer.register` 新增路由准入 `auth`**（缺省 `required`），handler 签名变为 `(req, res, peer)`：`dsh-host-webserver/lib/index.js:653-680`、`:501-505`；参考实现 `dsh-host-open-in-app/lib/index.js:1256-1265`（`auth: 'required'` + `peer?.principal.kind !== 'owner'` → 403）。
3. **ptc-bash 的 preset 行表停留在 0.2.2**（`node --test` 5 项失败；与 0.3.0-rc.2 自带 `dsh-web-app/presets/ptc.patch.yml` 逐行深比对 `.scratch/preset-diff.mjs`）：
   - `tool-executor-ptc`（`@deepseek-ai/dsh-tool-executor-ptc`）→ 上游 `tool-registry-ptc`（`@deepseek-ai/dsh-tool-registry-ptc`）；指南 `v0.2.3-alpha.2/tool-registry-roots`。
   - `tool-office`（`@deepseek-ai/dsh-tool-office`）→ 上游 `tool-document`（`@deepseek-ai/dsh-tool-document`）；指南 `v0.2.3-alpha.2/office-tools-renamed-document`。
   - `skill-filesystem` 缺 `customSkillDirs`（上游指向 `dsh-agent-preset/skills`，即内置 dsh-doc 技能）。
   - `tool-plugin-manager.disabled`：我方 `true`，上游 `!!js "!ctx.get('profileContext')"`。
   - `tool-fs.applyPatch`：我方显式 `false`，上游已删（指南 `v0.2.3-alpha.2/apply-patch-default-on`：apply_patch 跟随 edit 默认值）。
   - `test/composition-health.test.mjs:119` 使用 `@deepseek-ai/cordis-plugin-include` 的 `entryListSchema`，0.3.0-rc.2 已不再导出（现为 `parseEntryYaml`）。
4. **suite 的 preset 名册读取**：`suite/lib/index.js:73` 按同步数组判断 `agentPresets.list()`，0.3.0-rc.2 的 `list()` 是 async（`dsh-agent-preset-registry/lib/index.js:649`）→ `/plugin-suite/status` 恒为 unknown（状态板 UI 已砍，低优先级）。

### 已核对未变、无需改的接口
- 宿主：`ctx.settings.describe/update`（`dsh-settings/lib/index.js:415,472`）、`ctx.credentials.describe/set/unset/resolve`（`dsh-credentials-local/lib/index.js:492-538`）、`ctx.web.searchProviders/fetchProviders` 与 `WebError`（`dsh-web/lib/index.js:323`）、`ctx.sessions.get`（`dsh-session-store/lib/index.js:1379`）、`ctx.agentPresets.register`（async，返回 disposer）、`ctx.tools.register`、`ctx.systemPrompt.section/getSectionOrder('TOOL_BASH')`、`ctx.shellEnv`、`$DSH_HOME/cordis.patch.yml` 仍生效（`dsh-app-boot/lib/index.js:3161`）。
- 客户端：槽位 `conversation.composer.dock`、`conversation.input.dock`、`conversation.session.header.actions`、`settings.section` 全部仍在；标准 props `sessionId`/`t`/`useSessions` 仍在；客户端 `timer` 服务仍在（`dsh-cordis-client-runner/lib/client.js`）。
- 4 个 UI 插件的自包含测试目前全绿，但 stub 的是旧契约（`connection.requestRejection`），不能证明 0.3.0-rc.2 可用。

## Requirements

### R1 版本需求（4 个插件）
按官方 `dsh-version.md`：新增 `engines.dsh: "^0.3.0-rc.2"`（存在时单独裁决），同时把 `peerDependencies` 的 `@deepseek-ai/dsh` 抬到 `^0.3.0-rc.2`；`@deepseek-ai/schemastery: "*"` 不变。同步更新断言旧范围的测试。

### R2 路由准入迁移（ollama-usage / suite / trellis-statusline）
以 `webServer.register({ ..., auth: 'required' })` + `peer?.principal.kind === 'owner'` 校验替换 `connection.requestRejection`；相应调整 `inject` 与测试 stub。

### R3 ptc-bash preset 行表对齐 0.3.0-rc.2 上游
按 `docs/design-notes.md` 既有契约（跟随上游 + 只保留 `dsh-bash-win`、`workspace-instructions` 两处新增）重推导行表：改 2 个行/包名、补 `skill-filesystem` 配置、`tool-plugin-manager` 改条件禁用、`tool-fs.applyPatch` 跟随上游；修 `composition-health` 测试的 YAML 方言入口；同步更新 `test/preset.test.mjs` 期望与 `docs/design-notes.md`。

### R4 suite 的 `agentPresets.list()` 改 await（低优先级）

### R5 回归验证
每个插件 `npm test` 全绿；4 个 manifest 过 `evaluatePluginCompatibility`；ptc-bash `node --test` 全绿（真机 harness 断言）；安装态回归：Web UI 加载后逐个功能点验证。

## Acceptance Criteria

- [x] 4 个插件 `package.json` 的 `engines.dsh` 与 DSH peer 范围均为 `^0.3.0-rc.2`，`evaluatePluginCompatibility` 返回 undefined。
- [x] ollama-usage / suite / trellis-statusline 的 HTTP 路由注册为 `auth: 'required'` 并在 handler 首部做 owner 校验（owner 200、非 owner/缺 peer 403，由单测覆盖）；框架 401/403/503 不再进 handler。
- [x] ptc-bash 的 `presets/ptc-bash/agent.cordis.yml` 与 0.3.0-rc.2 自带 `ptc` 预设只差 `workspace-instructions`、`dsh-bash-win` 两行（`.scratch/preset-diff.mjs`：两处 only 列表均为空、无 DIFF row）；`node --test` 70/70 全绿。
- [x] 4 个插件测试全绿：ollama 84/41/11/6、suite 45/25、trellis 83/77/98/24、ptc-bash 70；测试不再依赖 `requestRejection` 或 `^0.2.0-rc.1`。
- [x] suite 的 `presetStatus`/`buildStatus` 改 async 并 await `agentPresets.list()`，同步/异步实现均有用例覆盖。
- [x] 未执行 git commit / push（4 个插件工作树均为未提交改动态）。

## 验收记录

- 已由 Lead 复核 4 个插件的最终 diff 并独立重跑测试与 compat/preset 检查（全部通过，见上）。
- 未做：真机 Web UI 回归（需要用户在重启/刷新 DSH 后的新会话里确认插件加载与各功能点）。
- 临时脚本 `.scratch/compat-check.mjs`、`.scratch/preset-diff.mjs` 仍留在 `.scratch/`（可丢弃）。

## Out of Scope

- `dsh-plugin-web-search`：用户决定**不纳入、冻结在 0.2.x**（不再改它的版本声明、路由或测试；如需重新启用另行开任务）。
- 不把任何插件重新安装/重链到 profile；不新增功能、不重构架构、不动 DSH 安装目录。
- 不自动 `task.py start`、不自动提交 git。

## 已定决策
- D1（用户）：web-search 不纳入，冻结在 0.2.x。
- D2（依据官方 `dsh-version.md`）：用 `engines.dsh: ^0.3.0-rc.2` 单独裁决 + 同步抬 DSH peer 范围。
- D3（依据 ptc-bash `docs/design-notes.md` 的「跟随上游」契约）：preset 行表整体对齐 0.3.0-rc.2 上游，包括 `tool-fs.applyPatch` 跟随上游默认、`tool-plugin-manager` 改条件禁用、`skill-filesystem` 补 `dsh-doc` 技能目录。

## 假设（若不同意可在审核时推翻）
- A1 版本号：每个被改插件各 +1 patch（ollama-usage 0.2.1→0.2.2、ptc-bash 0.2.2→0.2.3、suite 0.2.0→0.2.1、trellis-statusline 0.3.1→0.3.2）。
- A2 路由保留「owner 可访问」语义（与旧 `requestRejection` 的本地单用户栅栏等价）。

## 风险 / 待真机验证
- workspace-instructions 依赖 `agent-instructions` 的 `source.kind === 'agent-instructions'` + `baseline: true`（`presets/ptc-bash/workspace-instructions.mjs:553,578`）；0.3.0-rc.2 仍产出（`dsh-agent-instructions/lib/index.js:1845-1881`），但过滤逻辑需真机回归。
- 客户端 0.2.3-alpha.2 四项变更（React 19、list `[data-slot-item]`、Factory 根、标准 props）对 4 个手写 bundle 无已证实硬断点，靠真机验证。
- 每个插件的既有测试断言旧契约，须随代码同步改测试，不能简单放宽断言。
