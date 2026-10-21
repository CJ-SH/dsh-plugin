# ptc-bash 对齐上游 0.2.1-rc.2 的 ptc 行表

## Goal

让 `ptc-bash` 预设的行表与装机 dsh 0.2.1-rc.2 的官方 `ptc` 预设**逐行一致**（只保留本包的两个新增行），使仓库自带的「只差新增行」契约测试转绿，并把上游新增的 `time-context` / `tool-schedule` 能力带给用户。

用户价值：ptc-bash 会话重新拿到「当前时间 + 浏览器时区」上下文与四个定时提醒工具；预设不再落后上游一条版本，后续升级不会被同一项测试反复拦下。

## Background（已确认事实）

### F1 上游 0.2.1-rc.2 的 `ptc` 行表（顺序即 `ptc.patch.yml` 原文）

```
persona, agent-instructions, time-context, tool-bash, tool-pwsh, tool-fs,
tool-fs-search, tool-jobs, tool-schedule, skill-filesystem, tool-skill,
command-goal, tool-goal, planning, compaction, delegation, tool-ask-user,
tool-todo, tool-web, tool-presentation, present, tool-plugin-manager,
tool-plugin-market
```

与本预设（v0.2.1）的差异，逐项实测（flatten 后按 id 比较）：

| 类别 | 行 | 说明 |
|---|---|---|
| 仅有本包 | `dsh-bash-win`、`workspace-instructions` | 本包的两个新增行，必须保留 |
| 仅有上游 | `time-context`、`tool-schedule`、`tool-plugin-market`（disabled） | 本次要吸收 |
| 仅有本包（上游已删） | `delegation/tool-ralph`、`delegation/tool-subagent-codex`、`delegation/tool-subagent-claude-code`（三者均 disabled） | 本次要删除 |
| 行内容不同 | `planning/plan-mode` 的 `section` 文案 | 上游改写过 |
| 行内容不同 | `delegation/tool-subagent`、`delegation/tool-subagent-fork` 的 `backgroundMode: continuable` | 上游已不传该键 |

### F2 `backgroundMode` 在本版本已是死配置

`@deepseek-ai/dsh-tool-subagent` 的 `Config`（`lib/index.js:311-324`）只有 `provider` / `toolName` / `modelSelectionSettings` / `agentOptions` / `agentPreset` / `allowedAgentPresets` / `maxDepth`，没有 `backgroundMode`。实测 Schemastery 接受并原样保留未知键，插件从不读取 → 删掉它**不改变行为**。

### F3 两个新增插件的挂载依赖

- `tool-schedule`（`dsh-tool-schedule`）：`inject = ['tools']`，再 `ctx.inject(['schedule'], …)` 注册 4 个工具；宿主 `schedule` 服务由 `dsh-web-app/cordis.patch.yml:139-140` 挂载，本部署具备。
- `time-context`（`dsh-time-context`）：`inject = ['agents', 'sessionProjections']`，把时间与浏览器时区作为 durable 消息注入，无需额外配置。
- `tool-plugin-market`：上游默认 `disabled: true`，不引入任何行为。

### F4 测试契约

- `test/composition-health.test.mjs` 的 `differs from the shipped ptc preset only by the rows this package adds`：flatten 后要求「本包 − 上游 == `['dsh-bash-win','workspace-instructions']`」「上游 − 本包 == []」，且同 id 行 **deep-equal**。对齐后该项转绿。
- `test/preset.test.mjs` 的 `OFFICIAL_TOP_LEVEL_ROWS` 是手维护的顶层行顺序表，`expectedRoster()` 在 `agent-instructions` 后插入 `workspace-instructions`、在 `tool-pwsh` 后插入 `dsh-bash-win`；行表变化后必须同步，否则「roster 只差两行」断言失败。

### F5 不要用 `derive-preset.mjs` 直接覆盖

`tools/derive-preset.mjs` 会从装机 patch 重新生成行表，但会**丢掉本文件所有说明性注释**（其头部已警告）。本次手工编辑 + 测试兜底，避免注释与历史理由丢失。

## Requirements

### R1 行表同步（必须）

- 删除 `delegation/tool-ralph`、`tool-subagent-codex`、`tool-subagent-claude-code` 三行及其说明性注释。
- `delegation` 组内 `workflow-ptc` 的注释同步改写（不再引用已删除的 `tool-ralph`）。
- 新增 `time-context`（紧随 `agent-instructions` 之后、`workspace-instructions` 之前）、`tool-schedule`（紧随 `tool-jobs`）、`tool-plugin-market`（`disabled: true`，末尾、`tool-plugin-manager` 之后）。
- `planning/plan-mode` 的 `section` 文案替换为装机上游原文（逐字）。
- 删除 `tool-subagent` / `tool-subagent-fork` 的 `backgroundMode: continuable`。

### R2 测试同步（必须）

- `test/preset.test.mjs` 的 `OFFICIAL_TOP_LEVEL_ROWS` 与 `expectedRoster()` 按下列顺序更新：
  `persona, agent-instructions, time-context, workspace-instructions, tool-bash, tool-pwsh, dsh-bash-win, tool-fs, tool-fs-search, tool-jobs, tool-schedule, skill-filesystem, tool-skill, command-goal, tool-goal, planning, compaction, delegation, tool-ask-user, tool-todo, tool-web, tool-presentation, present, tool-plugin-manager, tool-plugin-market`
  （`workspace-instructions` 与 `time-context` 的先后可调，但文件与测试必须一致；建议 `time-context` 在前以贴近上游。）
- 不改 `ADDED_ROWS`（仍为两项）。

### R3 文档与注释同步（必须）

- `docs/design-notes.md` 的预设行表：删掉 `tool-ralph` 描述，补 `time-context` / `tool-schedule` / `tool-plugin-market` 三行说明。
- 文件头「Exactly three changes vs. the original」保持不变（仍成立），但若行内注释引用了被删行需一并修正。

### R4 验证（必须）

- `npm test` 全绿（70/70，含漂移测试与 roster 测试）。
- `composition-health` 的行解析/包解析/挂载审计用例保持通过。
- 重启后手工冒烟（用户）：新会话 `time` 上下文出现、`schedule_*` 工具可见、bash 持久行为不变、subagent 仍可用。

## Acceptance Criteria

- [x] AC1 `npm test` 70/70 通过（漂移测试与 roster 测试均绿）。
- [x] AC2 flatten 比较满足：本包 − 上游 = `['dsh-bash-win','workspace-instructions']`，上游 − 本包 = `[]`，同 id 行 deep-equal（实测 0 处行差异）。
- [x] AC3 预设仍能在装机 harness 中解析并导入全部行（`composition-health` 的挂载审计通过）。
- [x] AC4 手工冒烟：用户于 2026-10-21 指示「提交发版」，视为冒烟通过（具体现象未逐条回报）。
- [x] AC5 版本号与发布物不在本任务内改动（仍为 0.2.1）。

## Out of Scope

- **发版**（版本号 → 0.2.2、tag、GitHub Release）：本任务只交付代码与测试；发版在用户手动验证后另行指令。
- 定制 `time-context` / `tool-schedule` 的配置或文案（先用上游默认）。
- 改动 `dsh-bash-win` 执行器、沙箱门禁、workspace-instructions 行为。
- peer 范围 / `engines.dsh` 调整。

## Decisions

- **D1** 手工编辑行表，不用 `derive-preset.mjs` 覆盖（保留注释与历史理由，F5）。
- **D2** 对齐的含义是「逐行一致」：上游删的三条（全部 disabled）一并删除，上游加的三条全部吸收；不为「保留可选 provider 行」而让契约测试继续红。
- **D3** 行顺序尽量贴近上游；`workspace-instructions` 仍在 `agent-instructions` 之后，`dsh-bash-win` 仍在 `tool-pwsh` 之后。

## Risks

- **R-1** `time-context` 会在每轮注入一条 durable 消息，改变会话历史形状；这是上游默认行为，冒烟时确认无重复注入。
- **R-2** `tool-schedule` 依赖宿主 `schedule` 服务；若某部署未挂载，该行会 pending（不注册工具），不会失败挂载。
- **R-3** 手工替换 `plan-mode` 长文案时容易漏字；以 flatten deep-equal 测试兜底。
