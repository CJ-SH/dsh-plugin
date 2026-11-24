# PRD — ptc-bash 适配 dsh 0.2.2 并对齐官方行表

## 目标 / 用户价值

dsh 0.2.2 下，凡是「最后选择的预设 = `ptc-bash`」的会话都无法恢复（打开），表现为标签页标题回落成 `session-<uuid>`
并从侧边栏消失。本任务让 ptc-bash 预设重新可组合（compose），行表与官方 0.2.2 的 `ptc` 预设逐行对齐（只保留本插件
有意的两处本地增量），并确认今天被隐藏的会话全部恢复可打开。

## 背景与已确认事实

### 故障链（已复现，两次）

1. 0.2.2 取消了 `@deepseek-ai/dsh-tool-subagent-control/list-agents` 子路径：
   - `<install>/node_modules/@deepseek-ai/dsh-tool-subagent-control/package.json` 的 `exports` 只有
     `.`、`./src/*`、`./package.json`、`./locale/*.json`；
   - 0.2.2 把该工具并进主入口：`src/index.ts:17,41`（`registerListAgents(ctx)`）。
2. 本插件的预设仍在引用旧子路径：`dsh-plugin-ptc-bash/presets/ptc-bash/agent.cordis.yml:215-216`
   （`- id: tool-subagent-list-agents` / `name: '@deepseek-ai/dsh-tool-subagent-control/list-agents'`）。
   `~/.dsh/profiles/web/node_modules/dsh-plugin-ptc-bash` 是指向仓库的 Junction（link: 依赖），因此仓库内该文件就是**运行中的**预设。
3. 该行在 0.2.2 永远起不来 → 整个预设 compose 失败 → `agents.resume()` 失败。对 Host RPC 强制 resume 得到原文错误：
   ```
   resume failed for session "session-fbb3d08e-53b5-46bd-bc05-b8d6d906adeb": RemoteError:
     tool-subagent-list-agents (@deepseek-ai/dsh-tool-subagent-control/list-agents): never started
   resume failed for session "session-94869c0d-b7e6-4ffb-8a52-c44f2237aa03": （同上）
   ```
4. UI 症状由 3 派生：resume 失败 → 无 live 会话 → 客户端拿不到 `title`/`sessionListMetadata` 投影 →
   标签页回落 `session-<uuid>`、列表行被移除。**非持久化**：`~/.dsh/storages/workspace.json` 的
   `archivedSessionIds`（88 项）不含这两个会话，其所在 workspace 的 `sessionIds`（23 项）仍包含它们。

### 受影响面

| 会话所选预设 | 非空白会话数 | 0.2.2 下能否打开（已实测） |
|---|---|---|
| `ptc-bash`（本插件） | 191（另 8 个空白） | ❌ resume 失败 |
| `cordis` | 17 | ✅ |
| `liangshen` | 19 | ✅ |
| `ptc`（官方） | 4 | ✅ |
| `standard` / `minimal` | 2 / 1 | 未实测，但行表不含失效项 |

会话数据本身完好：10 个项目目录 244 个 `session.v4.jsonl.zstd` 全部解压为合法 JSONL；被「消失」的会话在 UI 中历史可完整渲染。

### 与官方 0.2.2 行表的差异（结构化 diff 结果）

官方来源：`<install>/node_modules/@deepseek-ai/dsh-web-app/presets/ptc.patch.yml`（`insert[0].config.plugins`）。

| 类别 | 行 / 配置 | 处理 |
|---|---|---|
| 缺行 | `tool-executor-ptc`（`@deepseek-ai/dsh-tool-executor-ptc`） | 补 |
| 缺行 | `tool-office`（`@deepseek-ai/dsh-tool-office`） | 补 |
| 缺配置 | `tool-fs`: `applyPatch: false` | 补 |
| 缺配置 | `delegation/tool-subagent-control`: `interrupt: false` | 补 |
| 配置过期 | `delegation/tool-subagent`: `modelSelectionSettings: true` → `modelSelection: true` + `modelDiscovery: true` | 改 |
| 多余行（致命） | `delegation/tool-subagent-list-agents` | 删 |
| 多余行（官方已移除） | `tool-presentation`（`@deepseek-ai/dsh-agent-tool-presentation`, `mode: ptc`） | 删，PTC 声明交给 `tool-executor-ptc` |
| 本地增量（保留） | `workspace-instructions`（`./workspace-instructions.mjs`） | 保留 |
| 本地增量（保留） | `dsh-bash-win`（`./dsh-bash-win.mjs`） | 保留 |

注：`backgroundMode` 不在 0.2.2 的 `dsh-tool-subagent` Config 中，但 Schemastery 会**静默忽略**未知键
（已用 0.2.2 自带 Config 实测），故不是本次故障原因；对齐后该键自然消失。

### 门禁为何没拦住

- `test/composition-health.test.mjs:147-160` 的 `moduleProblem()` 只校验「包目录里存在 package.json」，**不校验子路径**，
  因此 `@deepseek-ai/dsh-tool-subagent-control/list-agents` 通过。
- `test/preset.test.mjs:13-37` 硬编码官方行表（仍含 `tool-presentation`），`73-78` 断言 `tool-presentation ... mode: ptc`。

## 需求

**R1 预设适配 0.2.2（对齐官方）**
`presets/ptc-bash/agent.cordis.yml` 按上表完成增/删/改，最终与官方 `ptc` 预设的差异**只剩**两处本地增量。
必须可通过 `npm run derive-preset`（`tools/derive-preset.mjs`）从官方 patch 重新派生得到同一结果（锚点失效则更新锚点）。

**R2 门禁增强**
`composition-health.test.mjs` 的解析检查升级为「完整 specifier 可解析」：包名 + 子路径都要按目标包的 `exports`/文件
实际解析（用安装内的解析器），使「上游删掉一个子路径」在 CI 变红；`preset.test.mjs` 的官方行表与 PTC 断言按 0.2.2 更新。

**R3 会话恢复（不改会话数据）**
修复后：今天被隐藏的 `session-94869c0d…`（排查dsh功能缺失原因）、`session-fbb3d08e…`（调查 ollama 用量插件问题）
以及抽样其它 ptc-bash 会话，打开后标题正确、侧栏行常驻、可继续对话。不修改任何会话日志、不修改 `workspace.json`。

**R4 陈旧副本说明**
`~/.dsh/.agent-presets/ptc-bash/`（2026-09-21，15297B）是旧版本遗留副本；0.2.2 内**没有任何包读取 `.agent-presets`**
（全量 grep 证实）。本次不动它，但以「修复后 resume 成功」反证运行期读取的确实是仓库内那份；在 design-notes 记一条说明。

## 验收标准

- **AC1** `dsh-plugin-ptc-bash` 下 `npm test` 全绿（含新增的子路径解析门禁）。
- **AC2** `npm run derive-preset` 在 0.2.2 输入下成功；其输出与仓库文件**逐行逐值一致**（35 行、0 处差异）。
  派生产物按工具设计不含注释，仓库里带注释的版本由人工合并保留，一致性由结构化比对与 `differs from the shipped ptc preset only by the rows this package adds` 用例共同保证。
- **AC3** 对 `session-94869c0d-b7e6-4ffb-8a52-c44f2237aa03`、`session-fbb3d08e-53b5-46bd-bc05-b8d6d906adeb` 触发 resume
  返回 `ok`（不再出现 `never started`）。
- **AC4** UI 实测：上述会话打开后标题为会话标题、侧栏行不再消失；另抽样 3 个不同项目的 ptc-bash 会话同样正常。
- **AC5** 对齐证据：与 `ptc.patch.yml` 的逐行 diff 只剩 `workspace-instructions`、`dsh-bash-win` 两处。
- **AC6** 未修改任何 `session.v4.jsonl.zstd`、未修改 `workspace.json`、未执行 git commit/tag。

## 范围外

- 0.2.2 的其它升级问题（`.agent-presets` 陈旧副本清理、web-search 残留配置等）。
- 版本号、git commit / tag / release（需另行明确授权）。
- 其它预设（cordis / liangshen / ptc / standard / minimal）的适配。

## 决策记录（本次由代理决定，可推翻）

1. 保留两处本地增量为预设的立身之本，其余严格跟随官方。
2. 删除 `tool-presentation` 行（跟随官方），PTC 由 `tool-executor-ptc` 声明 —— 以 AC4 的实测作为回归证据。
3. 会话恢复不触碰数据：`workspace.json` 未归档、`sessionIds` 仍含、日志完好，修复预设即可恢复。
4. 不删 `~/.dsh/.agent-presets/ptc-bash`（只记录），避免动仓库外文件。

## 阻塞问题

无。
