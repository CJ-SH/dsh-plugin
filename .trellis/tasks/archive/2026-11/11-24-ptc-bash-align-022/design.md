# Design — ptc-bash 适配 dsh 0.2.2

## 1. 运行期链路（决定改哪个文件）

```
~/.dsh/profiles/web/package.json            "dsh-plugin-ptc-bash": "link:D:/project/dsh/dsh-plugin/dsh-plugin-ptc-bash"
~/.dsh/profiles/web/node_modules/dsh-plugin-ptc-bash   -> Junction 指向仓库
cordis.patch.yml 的一条 insert 行            加载本包
lib/index.js:391  await ctx.agentPresets.register(await readDefinition())
lib/index.js:354  readFile(join(directory, COMPOSITION_FILE))   presets/ptc-bash/agent.cordis.yml
```

结论：**唯一生效的预设文件是仓库内的** `presets/ptc-bash/agent.cordis.yml`；
`~/.dsh/.agent-presets/ptc-bash/`（09-21 遗留，0.2.2 无任何包读取）不参与运行。

因为注册发生在插件 apply（启动）时，**改完必须重启 web 宿主**（或热重载该插件行）才生效。

## 2. 目标行表（对齐后 = 官方 ptc + 两处本地增量）

顺序取自 `<install>/node_modules/@deepseek-ai/dsh-web-app/presets/ptc.patch.yml` 的 `insert[0].config.plugins`：

```
persona, agent-instructions, time-context, [workspace-instructions], tool-bash, tool-pwsh, [dsh-bash-win],
tool-fs, tool-fs-search, tool-jobs, tool-schedule, skill-filesystem, tool-skill, command-goal, tool-goal,
planning(plan-mode), compaction(3), delegation(tool-subagent-control, tool-subagent, tool-subagent-fork,
workflow-ptc[disabled], tool-workflow[disabled]), tool-ask-user, tool-todo, tool-web, tool-executor-ptc,
present, tool-office, tool-plugin-manager[disabled], tool-plugin-market[disabled]
```

（方括号 = 本插件增量；官方 33 行，本包 35 行。）

### 逐项变更

| # | 变更 | 依据 |
|---|---|---|
| 1 | 删 `delegation/tool-subagent-list-agents` | 0.2.2 无 `./list-agents` 子路径导出（致命项） |
| 2 | 删 `tool-presentation` | 官方 0.2.2 已由 `tool-executor-ptc` 取代 PTC 声明 |
| 3 | 加 `tool-executor-ptc` | 官方 0.2.2 新增行（PTC 工具执行器） |
| 4 | 加 `tool-office` | 官方 0.2.2 新增行 |
| 5 | `tool-fs` 加 `applyPatch: false` | 官方值 |
| 6 | `delegation/tool-subagent-control` 加 `interrupt: false` | 官方值 |
| 7 | `delegation/tool-subagent`: `modelSelectionSettings: true` → `modelSelection: true`, `modelDiscovery: true` | 0.2.2 改名/拆分；旧键被 Schemastery 静默忽略，等于白白关掉模型选择 |
| 8 | 保留 `workspace-instructions` / `dsh-bash-win` | 本插件存在的理由（NOTICE 已声明） |

## 3. 派生工具（`tools/derive-preset.mjs`）

该工具从官方 `ptc.patch.yml` 派生 `agent.cordis.yml`：以「锚点必须恰好匹配一次」为契约，失配即拒绝写盘。
0.2.2 改了上游结构（新增 `tool-executor-ptc`/`tool-office`、`tool-fs.applyPatch`、`tool-subagent-control.interrupt`、
`tool-subagent` 配置键、移除 `tool-presentation` 与 `list-agents`），因此：

1. 先运行 `npm run derive-preset`，记录失配的锚点；
2. 按新上游更新锚点与「删/改」规则（只动派生规则，不动派生结果）；
3. 重跑到通过，并把结果与手工对齐结果互相印证（AC2）。

派生脚本读取安装的方式沿用现有环境变量：`DSH_INSTALL_ROOT`（dsh 包根）、`DSH_PLUGIN_HOME`（`@deepseek-ai` 目录），
否则从 `$DSH_HOME/profiles` 追踪。本次安装根：
`D:/Scoop/persist/nvm/nodejs/v24.18.0/node_modules/@deepseek-ai/dsh`。

## 4. 门禁增强（防复发）

现状缺陷：`test/composition-health.test.mjs:147-160` 的 `moduleProblem()` 只判断「包目录存在 `package.json`」，
子路径从不校验 —— 所以 `@deepseek-ai/dsh-tool-subagent-control/list-agents` 在 0.2.2 下仍被判定为「可解析」。

改造方案（最小、可解释）：

1. `file:` / `./x.mjs` 行：保留现有文件存在性检查。
2. `cordis:` 行：跳过（组/服务）。
3. 包行：改用安装自身的解析器判定完整 specifier ——
   `try { installed.require.resolve(specifier) } catch (error) { ... }`，
   - `ERR_MODULE_NOT_FOUND` / `MODULE_NOT_FOUND` → 保持原文案 `names a plugin that cannot be resolved`；
   - `ERR_PACKAGE_PATH_NOT_EXPORTED` → 新增文案 `names a subpath its package does not export`（本次事故的准确信号）。
   保留 `require.resolve.paths(bare)` 遍历作为诊断信息，避免把「装了但解析路径不对」误报成「子路径缺失」。
4. 用例：在既有「turns red for a row naming a package, or a file, that is not there」里，新增一条把
   `tool-subagent-control` 行的 name 改成 `@deepseek-ai/dsh-tool-subagent-control/list-agents`（或反过来，
   断言 0.2.1 时代的旧子路径形态会红的对照组）——即把这次事故固化成回归用例。

`test/preset.test.mjs` 同步：`OFFICIAL_TOP_LEVEL_ROWS` 用 0.2.2 官方顺序（`tool-presentation` →
`tool-executor-ptc`，并补 `tool-office`）；`73-78` 的 PTC 断言改为「存在 `tool-executor-ptc` 行；全文不再出现
`mode: ptc`；仍无 `tool-catalog`/`str_replace_editor`」。

## 5. 会话恢复（第二项需求）

不需要任何数据修复，理由（全部有证据）：

- 会话日志完好：244 个 `session.v4.jsonl.zstd` 全部解压为合法 JSONL；
- 未被归档：`~/.dsh/storages/workspace.json` 的 `archivedSessionIds`（88）不含它们；
- 仍在工作区序列中：`D:\project\dsh\dsh-plugin` 的 `sessionIds`（23）仍包含 `session-94869c0d…` 与 `session-fbb3d08e…`；
- 「消失」只是客户端因 resume 失败而收不到 `title`/`sessionListMetadata` 投影的显示后果。

因此恢复动作 = 修好预设 + 重启宿主 + 重新打开这些会话（客户端状态随之重建）。**验收即恢复**。

> 待办提醒：修复后必须**逐条复核今天消失的会话**（见 implement.md 步骤 6 的清单），而不是只看一条。

## 6. 验证分层

| 层 | 手段 | 判定 |
|---|---|---|
| 静态 | `npm run derive-preset` | 锚点全中、输出与仓库一致 |
| 单测 | `npm test` | 全绿，且新门禁在「子路径被移除」的对照组下变红 |
| 运行期 | Host RPC `session/selectModel`（隐式 resume）+ `session/list` | 返回 `ok`；该会话从 `cached` 变 `sequenced` |
| UI | 打开 2 个今天消失的会话 + 抽样 3 个其它 ptc-bash 会话 | 标题正确、侧栏行常驻、历史可读 |

RPC 探针脚本放 `<workspace>/.scratch/`（不进交付物）：`POST /api/session/selectModel`，body
`{type:'client-request',rpId,method,payload:{args:{request:{sessionId,provider,model,reasoningEffort}}}}`，
先用 `GET /connect?token=…` 换 cookie。参数沿用诊断期已验证的形态。

## 7. 回滚

仓库当前在 `main` 且工作区干净（HEAD `2777e62`）。回滚 = `git checkout -- presets/ptc-bash test tools docs`；
不涉及会话数据、不涉及 `~/.dsh` 下的配置文件。唯一外部副作用是「重启 web 宿主」。

## 8. 权衡

- **不新建第二个预设 id**（例如 `ptc-bash-022`）而直接改现有文件：会话记录的是预设 id，换 id 等于让 191 个会话
  再次打不开；保持 id 才能让历史会话「原地复活」。
- **跟随官方删除 `tool-presentation`** 而非保留：官方把 PTC 声明收进 `tool-executor-ptc`，两行并存会重复注册工具；
  但其代价是「PTC 是否仍生效」必须实测（`run_code` 可用），不能只看行表。
