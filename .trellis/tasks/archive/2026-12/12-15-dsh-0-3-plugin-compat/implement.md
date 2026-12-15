# 执行计划：dsh 0.3.0-rc.2 插件兼容升级

> 仅在用户批准本方案后执行；不自动 `task.py start`，不自动 git commit / push。

## 顺序（每步一条独立可验证的假设）

### 步骤 1 — 版本声明（R1，4 个插件，先解「装不上」）
1. `dsh-plugin-ollama-usage/package.json`、`dsh-plugin-suite/package.json`、`dsh-plugin-trellis-statusline/package.json`、`dsh-plugin-ptc-bash/package.json`：
   - `engines` 增加 `"dsh": "^0.3.0-rc.2"`（保留 `node`）。
   - `peerDependencies['@deepseek-ai/dsh']` 改 `"^0.3.0-rc.2"`。
   - 版本号：0.2.1→0.2.2 / 0.2.0→0.2.1 / 0.3.1→0.3.2 / 0.2.2→0.2.3。
2. 同步改断言旧范围的测试：
   - `dsh-plugin-ollama-usage/test/host.test.mjs:555-559`
   - `dsh-plugin-suite/test/host.test.mjs:158`、`test/client.test.mjs:161`
   - `dsh-plugin-trellis-statusline/test/client.test.mjs:496-505`
   - `dsh-plugin-ptc-bash/test/manifest.test.mjs:78`
3. 验证：`node .scratch/compat-check.mjs`（或等价脚本）对 4 个插件返回 `COMPATIBLE`。

### 步骤 2 — ollama-usage 路由准入（R2）
1. `lib/index.js`：删 `rejected()`（:619-632）；`routeHandler` 增收 `peer`，首部改 owner 校验；`:745-748` 注册加 `auth: 'required'` 并传 `peer`；`:592` `inject` 去掉 `connection`。
2. `test/host.test.mjs`：stub 从 `connection.requestRejection` 改为构造 `peer`；覆盖 owner 放行、非 owner 403、缺 peer 403。
3. 验证：`npm test` 全绿。

### 步骤 3 — suite 路由准入 + R4（R2+R4）
1. `lib/index.js:125-135` 删 fence 函数；`:166-169` 注册加 `auth: 'required'`；`handle(ctx, sources, req, res)` 改收 `peer` 并做 owner 校验；`ctx.get('connection')` 移除。
2. `lib/index.js:73` `agentPresets.list()` 改 await（含 `buildStatus` 调用链）。
3. `test/host.test.mjs` 同步 stub 与断言。
4. 验证：`npm test` 全绿。

### 步骤 4 — trellis-statusline 路由准入（R2）
1. `lib/index.js:505-518` 删 `rejected()`；`:686-695` 两条 exact 路由加 `auth: 'required'` 并把 `peer` 传进 `routeHandler`/`statusHandler`；两个 handler 首部改 owner 校验；`:676` `inject` 去掉 `connection`。
2. `test/host.test.mjs` 与 `test/cell.test.mjs` / `integration.test.mjs` 中涉及 fence 的 stub 同步改。
3. 验证：`npm test` 全绿。

### 步骤 5 — ptc-bash preset 行表（R3）
1. 先跑 `node tools/derive-preset.mjs`（指向临时目录 `PTC_BASH_PRESET_DIR=.scratch/preset-out` 看 diff），确认锚点是否仍匹配。
2. 按 `design.md` 表格改 `presets/ptc-bash/agent.cordis.yml`（或采用 derive 输出并补回注释）：
   - `tool-executor-ptc` → `tool-registry-ptc` / `@deepseek-ai/dsh-tool-registry-ptc`
   - `tool-office` → `tool-document` / `@deepseek-ai/dsh-tool-document`
   - `skill-filesystem` 补 `customSkillDirs`（照抄 0.3.0-rc.2 上游 `dsh-web-app/presets/ptc.patch.yml`）
   - `tool-plugin-manager.disabled` → `!!js "!ctx.get('profileContext')"`
   - `tool-fs` 删 `applyPatch: false`
   - 文件头注释里引用旧行名处同步改
3. `test/composition-health.test.mjs:118-120`：`entryListSchema` → `parseEntryYaml`。
4. `test/preset.test.mjs:23-36,75-78,109` 行 id 期望改新名。
5. `docs/design-notes.md` 同步（行表、版本说明）。
6. 验证：`node .scratch/preset-diff.mjs` 只剩 2 个新增行；`node --test` 全绿（含真机 harness 断言）。

### 步骤 6 — 总验证
1. 4 个插件各自 `npm test` 全绿。
2. compat 脚本对 4 个插件返回 COMPATIBLE。
3. 真机：刷新 Web UI，确认 4 个插件出现在 Plugins 页且未禁用；逐个功能点：
   - ollama-usage：composer dock 用量条出现；`/ollama-usage/*` 配置读取 200；设置页可保存。
   - suite：设置 → 插件配置页出现，子面板可见。
   - trellis-statusline：会话头部/输入区上方任务药丸出现并可点开任务树。
   - ptc-bash：新会话预设选择器出现 `PTC + Bash 模式`；选中后 `run_code` 可用、Git Bash 工具可用、AGENTS.md 只注入一次。
4. 记录每条结果与失败证据；未通过项不进入总结。

## 验证命令

```bash
# 版本闸
node .scratch/compat-check.mjs
# 各插件
cd dsh-plugin-ollama-usage && npm test
cd dsh-plugin-suite && npm test
cd dsh-plugin-trellis-statusline && npm test
cd dsh-plugin-ptc-bash && node --test && node ../../.scratch/preset-diff.mjs
```

## 风险文件 / 回滚点

- 高风险：`dsh-plugin-ptc-bash/presets/ptc-bash/agent.cordis.yml`（预设整份组合）、`presets/ptc-bash/workspace-instructions.mjs`（不改但被回归覆盖）。
- 中等：3 个插件的 `lib/index.js` 路由段与 `inject` 列表。
- 低：`package.json`、文档、测试。
- 回滚：各插件为独立 git 仓库且未提交；单文件 `git -C <plugin> checkout -- <file>` 即可还原。

## 执行前检查

- [ ] 用户已批准本方案（含 D1/D2/D3、A1/A2）。
- [ ] 每个插件的 `git status` 干净（或已知未提交改动），避免与既有改动混淆。
- [ ] 不执行 `task.py start` 之外的 Trellis 状态变更（除非用户要求），不 commit。
