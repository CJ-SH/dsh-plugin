# Implement — ptc-bash 对齐上游 0.2.1-rc.2 的 ptc 行表

## 前置

- [x] 用户批准 PRD（2026-10-21「开始」）
- [x] `python ./.trellis/scripts/task.py start 10-21-ptc-bash-align-upstream-roster`（degraded：无会话身份）
- [x] `dsh-plugin-ptc-bash` 工作树干净（HEAD = `ac8d27e`，v0.2.1 已发布）

## 步骤

### 1. 取上游原文
- [x] 读取装机 `@deepseek-ai/dsh-web-app/presets/ptc.patch.yml` 的 `plugins:` 列表（只读）
- [x] 逐字拷贝 `planning/plan-mode` 的 `section` 全文

### 2. 行表编辑（`presets/ptc-bash/agent.cordis.yml`）
- [x] `agent-instructions` 之后、`workspace-instructions` 之前插入 `time-context`
- [x] `tool-jobs` 之后插入 `tool-schedule`
- [x] `tool-plugin-manager` 之后插入 `tool-plugin-market`（`disabled: true`）
- [x] 删除 `tool-subagent-codex`、`tool-subagent-claude-code`、`tool-ralph` 三行及其注释块
- [x] 改写 `workflow-ptc` 行注释（不再提 `tool-ralph`）
- [x] 删除两条 `backgroundMode: continuable`，并修正 fork 注释
- [x] 用上游原文替换 `plan-mode` 的 `section`（首句改为 "until the user approves your plan through exit_plan_mode"）

### 3. 测试同步
- [x] `test/preset.test.mjs`：`OFFICIAL_TOP_LEVEL_ROWS` 补 `time-context` / `tool-schedule` / `tool-plugin-market`
- [x] `expectedRoster()` 改为在 `time-context` 后插入 `workspace-instructions`（`dsh-bash-win` 仍在 `tool-pwsh` 后）
- [x] 编排行断言：删掉 ralph，补 `tool-plugin-market`，并断言三条被删行不再出现
- [x] `test/composition.test.mjs`：顶层行数 22 → 25；plan-mode 断言跟随新文案
- [x] `ADDED_ROWS` 未改（仍为两项）

### 4. 文档同步（`docs/design-notes.md`）
- [x] 预设行表补 `time-context` / `tool-schedule` / `tool-plugin-manager`+`tool-plugin-market`，删 `tool-ralph`
- [x] README 无「只差两行」表述，无需改动

### 5. 验证
- [x] `node --test test/preset.test.mjs test/composition.test.mjs test/composition-health.test.mjs` → 41/41
- [x] `npm test` → **70/70**
- [x] flatten 实测：only mine = `["dsh-bash-win","workspace-instructions"]`，only theirs = `[]`，row diffs = 0

### 6. 交付
- [x] 提交（行表 + 测试 + 文档）：子模块 `2777e62`
- [x] 版本保持 `0.2.1`；按用户指令把 `v0.2.1` tag 移到 `2777e62` 并更新同名 GitHub Release（不新增版本）

## 验证记录（2026-10-21）

```text
targeted tests 41/41 · npm test 70/70 · row diffs 0
top-level: persona, agent-instructions, time-context, workspace-instructions, tool-bash,
tool-pwsh, dsh-bash-win, tool-fs, tool-fs-search, tool-jobs, tool-schedule, skill-filesystem,
tool-skill, command-goal, tool-goal, planning, compaction, delegation, tool-ask-user,
tool-todo, tool-web, tool-presentation, present, tool-plugin-manager, tool-plugin-market
```

改动文件（4 个，已提交为 `2777e62`）：`presets/ptc-bash/agent.cordis.yml`、`test/preset.test.mjs`、
`test/composition.test.mjs`、`docs/design-notes.md`。

## 发布记录（2026-10-21，版本保持 0.2.1）

- 子模块提交：`2777e62 feat(ptc-bash): 对齐上游 0.2.1-rc.2 的 ptc 行表`
- tag：`v0.2.1` 从 `ac8d27e` 移动到 `2777e62`（用户要求版本号不变；tag 已 force-update）
- GitHub Release：<https://github.com/CJ-SH/dsh-plugin-ptc-bash/releases/tag/v0.2.1>，正文已更新并加入「Preset roster aligned」/「预设行表对齐」两节
- 父仓库：`b664633 chore(release): ptc-bash v0.2.1 行表对齐（子模块指针）`，已推送
- 三向核对：远端 `main` = peeled `v0.2.1` = 本地 HEAD = 父仓库 gitlink = `2777e62`；`package.json` = `0.2.1`

## 手工冒烟（用户，重启后新会话）

1. 会话里出现「Time sampled…」/「Browser time zone…」上下文（`time-context`）。
2. 工具列表出现 `schedule_create` / `schedule_list` / `schedule_update` / `schedule_delete`。
3. `bash` 的持久、沙箱门禁、结构化结果行为不变。
4. `subagent` / `subagent_fork` 仍在且可用（`backgroundMode` 删除无影响）。

## 风险文件与回滚

| 文件 | 风险 | 回滚 |
|---|---|---|
| `presets/ptc-bash/agent.cordis.yml` | 行表与长文案 | `git checkout --` |
| `test/preset.test.mjs` | 期望列表 | 同上 |
| `test/composition.test.mjs` | 行数与文案断言 | 同上 |
| `docs/design-notes.md` | 纯文档 | 同上 |

无数据/配置迁移；回滚后重启 `dsh web`。
