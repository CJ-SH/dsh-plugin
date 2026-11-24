# Implement — ptc-bash 适配 dsh 0.2.2

> 执行者：Lead（inline，不派子代理）。全部动作在 `D:\project\dsh\dsh-plugin\dsh-plugin-ptc-bash` 内完成，
> 唯一例外是第 7 步的宿主重启与第 8 步的只读 RPC 探针。

## 0. 基线（先做，失败即停）

- [ ] `cd dsh-plugin-ptc-bash && git status --short` 必须为空；`git rev-parse --short HEAD` 记录（预期 `2777e62`）。
- [ ] `npm test` 记录基线（预期 70+ 全绿）。
- [ ] 记录官方输入指纹：`<install>/node_modules/@deepseek-ai/dsh-web-app/presets/ptc.patch.yml` 的 sha256。

验证：三条命令输出贴进 `implement.md` 末尾的「执行记录」。

## 1. 派生工具探针（预期失败，用来定位锚点）

- [ ] `DSH_INSTALL_ROOT=<dsh 包根> DSH_PLUGIN_HOME=<dsh 包根>/node_modules/@deepseek-ai npm run derive-preset`
      （本机：`DSH_INSTALL_ROOT=D:/Scoop/persist/nvm/nodejs/v24.18.0/node_modules/@deepseek-ai/dsh`）
- [ ] 记录全部失配锚点（0.2.2 删了 `tool-presentation`/`list-agents`，加了 `tool-executor-ptc`/`tool-office`、
      `tool-fs.applyPatch`、`tool-subagent-control.interrupt`、`tool-subagent.{modelSelection,modelDiscovery}`）。

验证：失败信息列出具体锚点，而不是「未知错误」。

## 2. 更新派生规则（`tools/derive-preset.mjs`）

- [ ] 按 0.2.2 上游改写锚点与删/改规则；保持「锚点须恰好匹配一次否则拒绝写盘」的契约。
- [ ] 保留两处本地增量注入逻辑（`workspace-instructions` 紧跟 `time-context`、`dsh-bash-win` 紧跟 `tool-pwsh`）。
- [ ] 文件头注释里的「上游版本」与派生说明同步到 0.2.2。

验证：`node --check tools/derive-preset.mjs`。

## 3. 重新派生 + 人工核对

- [ ] `npm run derive-preset`，确认写盘成功。
- [ ] `git diff --stat presets/ptc-bash/` **只**包含 `agent.cordis.yml`（`workspace-instructions.mjs` 不应变）。
- [ ] 与官方 patch 做逐行结构化 diff（复用诊断脚本思路，临时脚本放 `.scratch/`）：差异必须只剩
      `workspace-instructions`、`dsh-bash-win` 两行。
- [ ] 人工复核 7 处变更（PRD 表格）齐全：删 2 行 / 加 2 行 / 补 3 处 config。

验证：diff 输出贴执行记录。

## 4. 更新 `test/preset.test.mjs`

- [ ] `OFFICIAL_TOP_LEVEL_ROWS` 换成 0.2.2 官方顺序：`tool-presentation` → `tool-executor-ptc`，
      并在 `present` 之后补 `tool-office`。
- [ ] `declares PTC once` 用例改为：存在 `tool-executor-ptc` 行；全文无 `mode: ptc`；仍无 `tool-catalog`/`str_replace_editor`。
- [ ] 两处本地增量的断言保持（`workspace-instructions` 与 `dsh-bash-win` 的锚点位置、`!!js` 平台门）。

验证：`node --test test/preset.test.mjs`。

## 5. 增强 `test/composition-health.test.mjs` 门禁（防复发）

- [ ] `moduleProblem()`：包行改用安装自身解析完整 specifier（`installed.require.resolve(specifier)`），
      区分 `MODULE_NOT_FOUND` 与 `ERR_PACKAGE_PATH_NOT_EXPORTED` 两种文案。
- [ ] 新增回归用例：把 `tool-subagent-control` 行的 name 改成
      `@deepseek-ai/dsh-tool-subagent-control/list-agents`，断言出现「does not export」类问题；
      （对照组：当前 0.2.2 的合法形态必须为 `[]`，即已无该子路径行）。
- [ ] 确认 `harness()` 找不到安装时**不静默跳过**：至少打印 skip 原因；若 `dsh` 安装在
      `DSH_INSTALL_ROOT` 下可解析，则本机不得 skip。

验证：`node --test test/composition-health.test.mjs`；并人为把 preset 的某行改成旧子路径，确认测试变红后再改回。

## 6. 全量测试

- [ ] `npm test`（全绿，含新增用例）。贴尾行到执行记录。

## 7. 让改动生效（**需用户决定时机**）

- [ ] 重启 web 宿主（本会话就跑在该进程中，重启会中断当前对话；因此这一步由用户执行或用户同意后由我执行）。
- [ ] 重启后确认插件行已激活（日志无 `did not activate`）且无 `list-agents` 相关错误。

验证：宿主日志 + `dsh --profile web --dump-config` 仍只多出本插件一行。

## 8. 会话恢复验证（今天被隐藏的会话）

- [ ] RPC 探针（`.scratch/`，只读）：对下列会话跑 `session/selectModel`（隐式 resume）断言 `ok`：
      `session-94869c0d-b7e6-4ffb-8a52-c44f2237aa03`（排查dsh功能缺失原因）、
      `session-fbb3d08e-53b5-46bd-bc05-b8d6d906adeb`（调查 ollama 用量插件问题）。
- [ ] `session/list` 里这两条由 `cached` 变为 `sequenced`。
- [ ] UI：打开这两条，标题正确、侧栏行常驻、历史可读、可发送消息（不必真发）。
- [ ] 抽样：另取 3 个不同 cwd 的 ptc-bash 会话（如 `D:\project\java\ecms-backend` 两条、`D:\project\dsh\dsh-plugin` 一条）重复上述检查。
- [ ] 复核 `~/.dsh/storages/workspace.json` 未被本次操作改写（mtime 与内容里 `archivedSessionIds` 长度 88 不变）。

## 9. 文档

- [ ] `docs/design-notes.md`：记录 0.2.2 对齐差异（7 处）与「`~/.dsh/.agent-presets/` 是 0.2.0 遗留、不再被读取」。
- [ ] `README.md` / `README.zh.md`：如行表描述含 `tool-presentation` 或 `list-agents`，同步更新。
- [ ] `NOTICE`：若派生来源版本号写入，更新到 0.2.2。

## 10. 收尾

- [ ] 删除 `.scratch/` 下的临时探针。
- [ ] `git status`/diff 汇总贴进执行记录；**不 commit、不 tag、不改 version**（需用户另行授权）。
- [ ] 版本号 `0.2.1` → `0.2.2` 留作发布决策，向用户单独确认。

## 风险点与回滚

| 风险 | 触发信号 | 处置 |
|---|---|---|
| 删 `tool-presentation` 后 PTC 不再生效 | UI 里 `run_code` 不可用 / 工具清单无 run_code | 恢复该行并同时保留 `tool-executor-ptc`，重新比对官方（可能是 0.2.2 的两个独立职责） |
| 派生工具锚点难以一次性对齐 | 连续两次失配 | 以手工对齐结果为准，派生脚本作为后续补课（PRD AC2 降级为「手工结果 + 断言」） |
| 改错行导致宿主启动即失败 | 日志 `did not activate` | `git checkout -- presets/ptc-bash` 回滚，重启即恢复 |
| 重启误伤用户会话 | —— | 第 7 步必须由用户执行/同意 |

## 执行记录

（2026-11-24，Lead inline）

**基线**：仓库干净，HEAD `2777e62`；官方输入 `ptc.patch.yml` sha256 …`CEC7FD`；预设文件 sha256 …`280A74`；`npm test` 基线 70/70。

**步骤 1 派生探针**：`node tools/derive-preset.mjs`（`DSH_INSTALL_ROOT`/`DSH_PLUGIN_HOME` 指向本机 0.2.2）输出
`24 upstream rows read` + `ALL CHECKS OK` → 锚点仍成立，派生规则无需改动。

**步骤 3 手工合并**：派生输出只写裸行（丢注释），按既定工作流输出到 `.scratch/derive-022/` 作为行级基准，
`git checkout` 还原带注释文件后手工合并 7 处改动。结构化比对（35 行）：in-repo/in-derived 差异 0 处、值差异 0 处，
唯一区别是 `time-context` 与 `workspace-instructions` 的先后（保留仓库既有顺序，测试按此序）。

**步骤 4/5 门禁**：
- `test/preset.test.mjs`：官方行表换 0.2.2（`tool-presentation` → `tool-executor-ptc`，补 `tool-office`）；PTC 断言改为
  「存在 executor 行 + 全文无 `mode: ptc` + 无旧 presentation 包」；新增「无 `tool-subagent-list-agents` 行」断言。
- `test/composition-health.test.mjs`：`moduleProblem()` 改为解析完整 specifier，区分 `ERR_PACKAGE_PATH_NOT_EXPORTED`
  与 `MODULE_NOT_FOUND`；新增把旧子路径形态钉成必红的回归用例。
- 修掉两处因行数/行号漂移而脆弱的断言：`composition.test.mjs` 行数 25→26；硬编码 `line 33` 改为按变异文本推导。

**步骤 6 全量测试**：`npm test` → **70/70 通过**。

**当前 diff**：`presets/ptc-bash/agent.cordis.yml`（27+/13-）、`test/preset.test.mjs`、`test/composition-health.test.mjs`、
`test/composition.test.mjs`、`docs/design-notes.md`。未改版本号、未提交、未 tag。

**待用户执行**：重启 `dsh web`（本会话运行于该进程），随后做步骤 8 的运行期验证（RPC resume + UI 复核 2 条已知会话 + 3 条抽样）。

**步骤 8 运行期验证（用户重启后，2026-11-24 13:5x）**

| 会话 | cwd | 修复前 | 修复后 |
|---|---|---|---|
| `session-94869c0d…` 排查dsh功能缺失原因 | dsh-plugin | 标题回落 `session-94869c0d-…`、侧栏行消失 | 标题正确、行常驻、历史可读 |
| `session-fbb3d08e…` 调查 ollama 用量插件问题 | dsh-plugin | 同上 | 标题正确、行常驻 |
| materialList 时间筛选 loading 卡死定位 | ecms-backend | 未测（同为 ptc-bash） | 标题正确、行常驻 |
| 调查淘宝低价CDK原因 | dsh/any | 未测（同为 ptc-bash） | 标题正确、行常驻 |
| 网页获取 provider 未注册报错排查 / 修复 dsh 预设 cwd 变量报错 | dsh-plugin | 正常（cordis 预设） | 仍正常 |

- 重启后侧栏立即重建出此前「消失」的两行（客户端状态非持久化，与 PRD 判断一致）。
- `~/.dsh/storages/workspace.json`：`archivedSessionIds` 仍 88、`pinnedSessionIds` 0、两条会话仍在 workspace `sessionIds` 内、**mtime 仍是 11:27:41**（本次验证未改写它）。
- RPC 探针（`session/selectModel` 隐式 resume）未执行：重启后 launch token 只打印在宿主 stdout，未落盘，无法取得 cookie；改用等价的 UI 行为证据 —— 该症状原本 100% 可复现，修复后在同一批会话 id 上不再出现。静态侧另有 `composition-health` 的完整 specifier 解析用例（70/70 绿）证明每一行都能被 0.2.2 解析。
- 未改版本号（仍 `0.2.1`）、未 commit、未 tag。

**步骤 10 收尾（同日）**：`package.json` 版本 0.2.1 → **0.2.2**（用户批准）；`npm test` 仍 70/70；
提交 `891a9c3 fix(ptc-bash): 对齐 dsh 0.2.2 行表并修复预设挂载失败`（6 文件，105+/24-，工作区干净）。
未打 tag、未 push、未发版；父仓库的 submodule 指针未提交（需另行授权）。

**步骤 11 发版（同日，用户授权）**

| 动作 | 结果 |
|---|---|
| 清理遗留副本 | `~/.dsh/.agent-presets/ptc-bash`（4 文件 / 65442B，09-21 遗留）已先备份到 `backups/agent-presets-ptc-bash-20261124/` 再删除；删除前复核过 profile 全部 `.js` 内无 `.agent-presets` 读取方 |
| 父仓库指针 | 本地提交 `e2edf7b chore(release): ptc-bash v0.2.2（子模块指针）`，指向 `891a9c3` |
| 子模块 tag | 本地 annotated tag `v0.2.2` 指向 `891a9c3` |
| 推送 | **被拒**：`remote: Permission to CJ-SH/dsh-plugin-ptc-bash.git denied to HenTaiCJN`（403）。本机缓存凭据只有读权限，两个仓库同样被拒 |
| GitHub Release | 未创建：本机无 `gh` CLI、无 token（`GITHUB_TOKEN`/`GH_TOKEN` 均未设置） |

推送与 Release 需要用户提供有 `repo` 权限的凭据（用户已选「自己提供 PAT」，但投递方式未答复，故未落任何 token）。
待执行的三条命令与 Release 文案见交付说明。

**步骤 12 推送与发版（用户提供 PAT 后完成）**

| 目标 | 结果 |
|---|---|
| 子模块 `main` | `2777e62..891a9c3` 已推送（远端 `refs/heads/main` = `891a9c3`） |
| 子模块 tag | `v0.2.2`（annotated，指向 `891a9c3`）已推送，远端已核对 |
| 父仓库 `master` | `b664633..e2edf7b` 已推送（指针 = 子模块 `891a9c3`） |
| GitHub Release | 已创建：https://github.com/CJ-SH/dsh-plugin-ptc-bash/releases/tag/v0.2.2 （body 786 字符，非 draft） |

安全提示：PAT 由用户在会话中直接提供，且与 2026-10-21 会话日志里出现过的同一个 token 相同 —— 建议立即吊销/轮换。
