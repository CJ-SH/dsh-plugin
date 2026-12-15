# Journal - HenTaiCJN (Part 1)

> AI development session journal
> Started: 2026-09-15

---



## Session 1: 两个 dsh 插件改走自有路由 + README/发布收尾
<!-- trellis-session: v=2 fp=578b168d7940b792 -->

**Date**: 2026-09-16
**Task**: 两个 dsh 插件改走自有路由 + README/发布收尾
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

R2/R6 决策落地：statusline 与 ollama-usage 都改为自开 webServer 路由 + connection.requestRejection 栅栏，删除 connection 行覆盖；自检 197/197 与 87/87；README 复核/重写、LICENSE 与发布元数据补全；ollama-usage 新建 GitHub 仓库并推送、statusline 推送；meta 仓库提交子模块指针与记录；npm 因无凭据未发布

### Git Commits

| Hash | Message |
|------|---------|
| `997a8c6` | chore: 收尾本轮 —— 两个插件改走自有路由，README/元数据补全，子模块指针更新 |

### Status

[OK] **Completed**


## Session 2: 两个 dsh 插件改走自有路由 + README review + 发布推送（finish-work）
<!-- trellis-session: v=2 fp=e03ac54b8b98527d -->

**Date**: 2026-09-16
**Task**: 两个 dsh 插件改走自有路由 + README review + 发布推送（finish-work）
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

09-16-dsh-channel-patch-research：R1-R4/R6 全部落地并记录（F7 并行实例实测、上游调研、spec 增补）；两个插件改为自开 webServer 路由 + connection.requestRejection 栅栏，删除 connection 行覆盖；自检 197/197 与 87/87。子模块 work commits：trellis 90a4aa1、ollama-usage 65fc19f。README 复核：statusline 修断言数与排版；ollama-usage 整篇重写并补 LICENSE/元数据、去掉 private。GitHub：trellis 推 90a4aa1，ollama-usage 新建仓库并推 65fc19f，两仓库加 topics。npm 已就绪但缺凭据（未发布）。Tree demo（测试产物）已归档；按用户要求本轮不归档其它任务。真机目视（AC5）留给用户。

### Git Commits

| Hash | Message |
|------|---------|
| `997a8c6` | chore: 收尾本轮 —— 两个插件改走自有路由，README/元数据补全，子模块指针更新 |
| `2e95c20` | docs(task): 记录本轮发布与仓库收尾（README review、GitHub 推送、npm 待凭据） |

### Status

[OK] **Completed**


## Session 3: 收尾：物理删除测试用 Tree demo 任务
<!-- trellis-session: v=2 fp=b2f0843c80c4b44b -->

**Date**: 2026-09-16
**Task**: 收尾：物理删除测试用 Tree demo 任务
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

按用户要求物理删除测试产物 09-15-tree-demo（含归档副本），handoff.md 的过期复现步骤改写为删除记录；09-15-trellis-statusline 的 parent 已由归档流程清空，无悬空引用。活动任务保持 09-15-trellis-statusline 与 09-16-dsh-channel-patch-research（in_progress）—— 按用户上次明确指示本轮不归档。两个子模块干净且与远端一致（trellis 90a4aa1 / ollama-usage 65fc19f）。仍待用户：重启后真机目视（AC5）；npm 发布需凭据；GitHub PAT 建议 revoke。

### Git Commits

| Hash | Message |
|------|---------|
| `c237758` | chore(task): 物理删除测试用演示任务 09-15-tree-demo |

### Status

[OK] **Completed**


## Session 4: 归档：09-16 调研任务与 09-15 statusline 任务
<!-- trellis-session: v=2 fp=2ddb2a0b2b961a18 -->

**Date**: 2026-09-16
**Task**: 归档：09-16 调研任务与 09-15 statusline 任务
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

两条活动任务均已归档（分支元数据都是 master==master、从未走 PR，故用 --skip-branch-validation）：09-16-dsh-channel-patch-research（R1-R6 全部落地、spec 增补、两个插件改造与发布收尾）与 09-15-trellis-statusline（插件功能三轮增量和真机验收均已完成并发布）。归档后活动任务为 0，运行时会话指针已随之清除。剩余待用户事项不变：重启目视（AC5）、npm 发布凭据、GitHub PAT revoke。

### Git Commits

| Hash | Message |
|------|---------|
| `c237758` | chore(task): 物理删除测试用演示任务 09-15-tree-demo |

### Status

[OK] **Completed**


## Session 5: PTC+Bash agent 预设：官方 PTC 基底 + Windows Git Bash 首选 shell
<!-- trellis-session: v=2 fp=479b3908356b0cbb -->

**Date**: 2026-09-16
**Task**: PTC+Bash agent 预设：官方 PTC 基底 + Windows Git Bash 首选 shell
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

交付 ptc-bash agent 预设：新建插件仓库 CJ-SH/dsh-plugin-ptc-bash（public/main，33a2f09 + c935ca8）并接入本仓库第三个 submodule（9477eab），任务文档 0953def，指针更新 f7ec4b4。预设以官方 ptc 逐行复制为底座、只改三处（新增 dsh-bash-win 行与 workspace-instructions 行、重写头注释），保留官方全部提示词段落、不做首轮锚定；两个本地插件：dsh-bash-win（Git Bash bash 工具，参数齐官方 description/timeoutMs/run_in_background，后台走 ctx.jobs，结果用 [exit code: N]/[timed out after Nms]/[killed by signal: S] 标记，非零退出报告而非报错）与 workspace-instructions（AGENTS.md 链进 system prompt 并抑制官方重复注入）。许可：派生自 @linxin666/dsh-liangshen（Apache-2.0）与 DeepSeek MIT，LICENSES/ 已附带，xiaobright MIT 全文待补。验证：用户新会话验收通过；node --test 25/25（含 submodule 克隆内跑）；.gitattributes 固定 LF（修掉 CRLF 导致的 4 项测试失败）。遗留：父仓库未配置 remote（3 个提交仅本地）、profile 尚未装载该插件（启动同步未接）、GitHub token 需撤销。

### Git Commits

| Hash | Message |
|------|---------|
| `9477eab` | feat: 新增 dsh-plugin-ptc-bash submodule（官方 PTC 基底 + Windows Git Bash 首选 shell 预设） |
| `0953def` | docs(trellis): ptc-bash 预设任务的规划与产物（prd/design/implement） |
| `f7ec4b4` | chore: 更新 dsh-plugin-ptc-bash 指针（LF 行尾 + 预设测试对 CRLF 容错） |

### Status

[OK] **Completed**


## Session 6: statusline 会话身份：R1 真机验收 + R2/R3 指针唯一证据（提交并归档）
<!-- trellis-session: v=2 fp=5256724542ad8e0a -->

**Date**: 2026-09-17
**Task**: statusline 会话身份：R1 真机验收 + R2/R3 指针唯一证据（提交并归档）
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

新会话（session-61758d0f）真机验收通过：自定义 bash 已拿到 DSH_SESSION_ID/DSH_SHELL（与官方 pwsh 逐字一致），resolve_context_key 返回 dsh_session-<id>，一次性仓库里 task.py create 无降级并写指针，真实工作区 task.py start 同样无降级 —— R1 达成（dsh-plugin-ptc-bash 7cce955）。R2/R3 按用户定案 D1=(a) 落地（dsh-plugin-trellis-statusline 27b5b39）：task/read 只认 Trellis 会话指针、删除工作区扫描兜底（净 -51 行），无指针/陈旧/越界/损坏一律 none，pill 不渲染；用户判断是指针为唯一无风险可信来源，活会话事件推断与 zstd 日志解码一并否决。spec 增补 shellEnv 注入契约（57308f3），任务文档 5dfa6b3 与指针 5fec91a 提交后归档（8d693cc），归档已清空运行时会话指针。

### Main Changes

- dsh-bash-win：inject 增 shellEnv + spawn spec 显式 env=ctx.shellEnv.collect(exec)，前台/后台共用；单测补 4 例覆盖 overlay 传递与三种降级
- statusline host：readTask 只走指针，删 scanTasks/statusRank/RUNNING_STATUSES；client 仅注释；host 组新增 4 条「无指针不误报」断言，README/design-notes 改写
- spec：halves-contract 增「Shell tools must forward ctx.shellEnv.collect(exec)」小节，index 硬约束表加一行（子进程被 scrub 的静默失败）

### Git Commits

| Hash | Message |
|------|---------|
| `57308f3` | docs(trellis): 补充自定义 shell 工具的会话身份注入契约（DSH_*） |
| `5dfa6b3` | docs(trellis): statusline 会话身份任务的规划与产物（R1 真机验收 + R2/R3 落地） |
| `5fec91a` | chore: 更新 dsh-plugin-ptc-bash 与 dsh-plugin-trellis-statusline 指针 |

### Testing

- [OK] ptc-bash npm test 29/29；node --check 通过；仓库源与 DSH_HOME 生成物 cmp 一致
- [OK] statusline npm test 195/195（host 58 / client 45 / cell 81 / integration 11）
- [OK] 伪证检验：host 半边还原 HEAD 后 host 组 54/58，恰好 4 条新断言失败；真机探针本会话出 pill、无指针会话 none
- [OK] 真机：bash env 含 DSH_SESSION_ID；scratch 仓库 task.py create 写指针；真实工作区 task.py start 无降级

### Status

[OK] **Completed**

### Next Steps

- 重启 dsh（或重载插件）让新 host 半边生效；归档后本工作区无活动任务，状态栏应显示空白（指针已清空，正是新语义）
- 两个子模块与 meta 仓库均未 push；npm 已发布版本不含本次修复（本地 profile 走 link:，对外需发版）
- 第三方 liangshen 预设 custom-bash.mjs 同缺陷待上报上游


## Session 7: dsh-plugin-web-search：格式兼容的 web provider 插件
<!-- trellis-session: v=2 fp=fc61a1bf724c9a3c -->

**Date**: 2026-09-18
**Task**: dsh-plugin-web-search：格式兼容的 web provider 插件
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

为 DSH 交付自定义 web provider 插件：以 wire 格式而非厂商为 provider 身份，接管 home patch 层完成选择，并把抓取交给远端格式服务以绕开本机 fake-ip

### Main Changes

- 交付 dsh-plugin-web-search 插件包（Host+Client+清单+patch+link-imports，共 3042 行）
- provider 身份 = wire 格式：searxng(search) / jina(fetch) / firecrawl(fetch)；卡片显示「兼容 X 格式」，端点由用户填，与 llm-pi-ai 的 api+baseURL 同构
- 接管机制：幂等哨兵块写入 home patch 层，文本级手术编辑保全用户注释，profile 的 live reload 使其无需重启生效
- 卡片为可折叠外壳 + 两个 provider 下拉，按格式分组端点/header；选项来自只读枚举 ctx.web 的 provider 注册表
- 实测发现 link: 安装的插件无法 import @deepseek-ai/*（Node realpath 后父级查找够不到安装闭包），以 tools/link-imports.mjs 链接到同一份物理文件，该事实已回写 spec

### Git Commits

| Hash | Message |
|------|---------|
| `49c8767` | feat: web-search 格式兼容插件包（Host+Client+清单+patch，三套自检 194 条断言） |
| `f288341` | docs(trellis): 接入 dsh-plugin-web-search 子模块并回写模块解析契约 |

### Testing

- [OK] 三套无依赖 harness 194 条断言全绿（host 123 / client 32 / card 39）
- [OK] 真机端到端：web_search 经 SearxNG 取 8 条来源，title/snippet 映射 8/8；web_fetch 经用户自建 Jina 兼容服务成功（example.com 113 字符、searxng.org 20902 字符）
- [OK] 发现并修复可用性 bug：provider 误读 section 根导致 available() 恒 false（原测试用扁平 reader 掩盖了它，已改为真实 section 形状并补 nil 与缺失切片两条断言）

### Status

[OK] **Completed**

### Next Steps

- 创建 GitHub 仓库 CJ-SH/dsh-plugin-web-search 后推送插件（本机无 gh，远端尚不存在）
- 元仓库未配置 remote，推送目标待用户指定
- 卸载 dsh-llm-ollama 与 dsh-llm-providers-ui 后做一次端到端回归


## Session 8: dsh 源会话 500 归因与运行时取证契约
<!-- trellis-session: v=2 fp=445d5bab416e8218 -->

**Date**: 2026-09-20
**Task**: dsh 源会话 500 归因与运行时取证契约
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

定位 [P2] 新会话不显示工作区活动任务 的源会话并查明其「本轮运行失败 500」：两次判定实验证明该会话 payload 被上游确定性拒绝、会话不可恢复，并把会话取证与错误链路写成 spec

### Main Changes

- 定位源会话 session-4a220f8c…（指针 + 日志内 task.py 痕迹交叉验证），锚定 386be7ca = t21 终局（15:35:35）与首次 500 = t20/s4（15:30:50）
- 判定实验：B 合成重放 200（380,499 prompt tokens）/ A 真机 resume 后 turn 23 再 500×5（终局 ec506f3c）⇒ 端点健康而真实 payload 被拒，会话不可恢复
- spec 回写：新增 frontend/runtime-diagnostics.md、guides/turn-failure-triage.md，两个 index 挂链

### Git Commits

| Hash | Message |
|------|---------|
| `915c8be` | docs(spec): dsh 会话日志取证与 provider 5xx 归因契约（多帧 zstd / 错误链路 / 排查纪律） |

### Testing

- [OK] 全量扫描 41 个会话日志：09-20 仅该会话有错误轮；66d44746 803,810 / cecc8255 801,758 tokens 零错误 ⇒ 推翻尺寸墙与整体故障假设
- [OK] node --check 全部探针通过；重放只打印 HTTP 状态，实测消耗 380,530 input tokens

### Status

[OK] **Completed**

### Next Steps

- 父任务 09-20-new-session-workspace-task：重启 dsh + 硬刷新页面做目视 AC3，再提交两个子模块
- 可选后续任务：不可恢复会话检测 + pruner-only 降级自救（本工作区插件形态）


## Session 9: 无指针会话计数与图标；两插件 hero pill 迁入 input.dock
<!-- trellis-session: v=2 fp=d48d0d7279234707 -->

**Date**: 2026-09-20
**Task**: 无指针会话计数与图标；两插件 hero pill 迁入 input.dock
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

完成父任务 09-20-new-session-workspace-task：无指针会话显示工作区活动任务计数（带 14x14 清单图标），并把 statusline / ollama-usage 的 hero pill 从 shell.overlay 测量方案迁入 conversation.input.dock 流式行，回写 seats 契约

### Main Changes

- statusline（子模块 fc48c27）：readTask 第三形态 {status:'workspace',activeTasks}；独立 countActiveTasks() 减 00-bootstrap-guidelines；计数 pill 带装饰性内联 svg；hero pill 迁入 input.dock，删除 measureHero/ResizeObserver/视口监听
- ollama-usage（子模块 161fa8f）：hero 用量 pill 同排迁入 input.dock，与 statusline 注入同一条 [data-slot=conversation.input.dock] row-wrap 规则（幂等）
- spec 回写：seats.md 改写（input.dock 为 hero 席位、display:contents 锚点与 !important row-wrap 契约及其代价、overlay 退役），self-check/index 同步
- 元仓库 4c35996：两个子模块指针 + spec + 任务记录一并提交

### Git Commits

| Hash | Message |
|------|---------|
| `4c35996` | feat(trellis): 计数图标与 hero 席位落地（子模块指针 + seats 契约 + 任务记录） |

### Testing

- [OK] statusline npm test = 61+51+77+20 = 209 断言全绿；四条新断言做了伪证检验（摘掉渲染调用 → integration 18/20、cell 76/77；摘掉 CSS 规则 → client 50/51；恢复后全绿）
- [OK] ollama-usage npm test = 44+29+10+6 = 89 断言全绿；两半 node --check 通过

### Status

[OK] **Completed**

### Next Steps

- AC3 的真机目视尚未记录：重启 dsh + 硬刷新后确认新会话显示「工作区 2 个活动任务 + 清单图标」、两颗 pill 同行不重叠、有指针会话形态不变
- 两个子模块与元仓库均未 push（元仓库未配置 remote）；ollama key 曾在会话中明文出现，建议轮换


## Session 10: 修复 ptc-bash 0.1.6 预设挂载失败：重派生组合 + harness 健康守卫
<!-- trellis-session: v=2 fp=63c8d7c97d3851c8 -->

**Date**: 2026-09-21
**Task**: 修复 ptc-bash 0.1.6 预设挂载失败：重派生组合 + harness 健康守卫
**Package**: dsh-plugin-ptc-bash
**Branch**: `master`

### Summary

dsh 升到 0.1.6-alpha.2 后 ptc-bash 预设挂载失败：引擎包 dsh-workflow-worker-thread 已改名 dsh-workflow-ptc，且手改把组合的 name 标量引号写坏。从装机官方 ptc 重派生组合、跟随上游默认禁用编排三行、补 tool-plugin-manager；测试改为用 harness 自己的发现 API 判定组合健康，并收紧同步守卫。用户已确认会话恢复正常。

### Main Changes

- presets/ptc-bash/agent.cordis.yml：derive-preset 重派生（引擎行 workflow-ptc、tool-workflow 复位、workflow-ptc/tool-ralph 跟随上游 disabled、补 tool-plugin-manager），workspace-instructions.mjs 零变化
- lib/index.js：validateComposition 增补 name 标量引号闭合检查（覆盖任意缩进），坏组合不再被同步进 $DSH_HOME/.agent-presets
- test/composition-health.test.mjs（新）：调用装机 harness 的 discoverPresets 读 AgentPreset.broken 判定 + 两个变异负向用例 + 与随包 ptc 的结构 diff；找不到装机时显式 skip
- preset/sync 测试补行口径与守卫用例；README 补编排行口径与「升级后先重派生」；新增共享 guide .trellis/spec/guides/dsh-upgrade-derived-assets.md 并登记 index

### Git Commits

| Hash | Message |
|------|---------|
| `c85ae77` | fix(ptc-bash): 子模块指针跟到 0.1.6 修复 + 派生件排查 guide |
| `5adf927` | fix: follow the 0.1.6 rename and guard the composition the harness mounts |

### Testing

- [OK] npm test 38/38（0 skip，harness 用例实跑）；lib 与两个预设 .mjs 的 node --check 通过
- [OK] 负向验证：引擎行改回旧包名并启用 → 5 项失败（harness 报「names a plugin that cannot be resolved」）；删一处收尾引号 → 6 项失败；还原后全绿
- [OK] 新守卫对官方 4 个预设 + liangshen 安装副本全部 PASS（无误报）；derive-preset 重跑哈希不变（幂等）
- [OK] syncPresets 只写 agent.cordis.yml（failed/removed 为空），安装副本与仓库字节一致；harness 对安装根判定 ptc-bash healthy（此前为 not valid YAML）；用户确认新会话与历史会话均正常

### Status

[OK] **Completed**

### Next Steps

- liangshen 的同步覆盖风险未处置（用户决定不在本任务内处理）：重启 dsh web 后 @linxin666/dsh-liangshen 会用包内旧行覆盖安装副本，触发条件与两行恢复步骤见归档任务 prd.md 的 RISK-1
- PTC 会话内 ralph 已随上游默认禁用；需要时去掉 workflow-ptc 与 tool-ralph 的 disabled，并在 tools/derive-preset.mjs 里加第 4 处锚定改动
- 未 push：外层仓库无 remote；子模块 main 有 remote 但本次未推送


## Session 11: 5 个插件中英双语 README + docs/ 技术笔记；统一发版 v0.2.0
<!-- trellis-session: v=2 fp=8b2600fb4ebe60ca -->

**Date**: 2026-09-30
**Task**: 5 个插件中英双语 README + docs/ 技术笔记；统一发版 v0.2.0
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

把 5 个插件仓库的 README 重写成「简洁 + 功能/安装/使用靠前」的中英双语对（标题层级逐位一致），把契约/排障/内部结构搬进各仓库 docs/design-notes.md；据此统一发版 v0.2.0（注释 tag + 双语 GitHub Release），并沉淀发版指南

### Main Changes

- 5 仓库双语文档对：README.md（英）/ README.zh.md（中，先交 review）；体量 205/172/87/250/187 → 82/55/55/74/64 行
- 5 仓库新增/增补 docs/design-notes.md（196/182/179/548/219 行）承接契约与排障；package.json.files 同步加 README.zh.md 与 docs
- dsh-plugin-suite 补上缺失的 LICENSE（与其余 4 仓逐字同文）；ptc-bash 的 manifest 目录白名单加 docs（包布局声明同步，断言语义未放松）
- 事实纠正：ollama-usage 配置入口改为设置页（lib/client.js:975 实注册 settings.section）；两仓断言数按实测（128/41、212/131/42/39）；ptc-bash/web-search 安装命令由占位符展开为真实命令
- ptc-bash 全面去除「梁神模式」表述（用户裁决：预设已与它无关），仅保留 Apache-2.0 出处与工具链引用
- 版本 0.1.0 → 0.2.0 + 注释 tag v0.2.0 + 5 条双语（英在前→中）GitHub Release，正文可溯源 commit；父仓库两笔：子模块指针与任务记录、发版指南
- 新增 .trellis/spec/guides/dsh-plugin-release.md 并挂 index（版本口径 / 凭据 403 套路 / 双语正文格式 / 三向核对）

### Git Commits

| Hash | Message |
|------|---------|
| `c437da4` | feat(readme): 5 个插件中英双语 README + docs/ 技术笔记；统一发版 v0.2.0（子模块指针 + 任务记录） |
| `76a595d` | docs(spec): 新增 dsh 插件发版流程指南（版本口径 / 双语 Release / 凭据套路 / 三向核对） |

### Testing

- [OK] 5 仓库 npm test 全绿：128 / 60 / 59 / 254 / 212 断言
- [OK] 双语对校验：5 仓库标题层级序列 diff 为空
- [OK] 发版三向核对：ls-remote refs/tags/v0.2.0^{} == 本地 HEAD == 远端分支头；/releases 每仓 1 条且 tag 与 package.json.version 一致；父仓库 gitlink 等于各仓 tag 提交
- [OK] 全仓 grep liangshen|梁神|special first round → 0 命中；5 仓库 git status 干净

### Status

[OK] **Completed**

### Next Steps

- trellis-statusline/lib/client.js:99 把状态文案硬编码为中文（locale 仅有 meta），英文 README 示意因此仍是中文 UI —— i18n 缺口，建议另开任务
- ptc-bash 的 tools/derive-preset.mjs 仍以 LIANGSHEN_PRESET_DIR 作为 workspace-instructions.mjs 的派生源，与「预设与梁神模式无关」的口径有张力，待裁决
- suite 只降 37%（低于 AC1 的 40%），已记为已知偏差
- npm 未发布：对外分发走 GitHub（dsh plugin --profile web add github:CJ-SH/<repo>）
- 工作树仍有 M AGENTS.md（用户侧改动）与 ?? .idea/，均未提交也未 ignore


## Session 12: DSH web provider 残留配置诊断与修复
<!-- trellis-session: v=2 fp=652b0efefaf340e7 -->

**Date**: 2026-10-19
**Task**: DSH web provider 残留配置诊断与修复
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

定位 dsh-plugin-web-search 卸载后 HOME patch 残留的 searxng/jina provider 选择，恢复默认并按 fake-ip 环境切换到 DeepSeek Fetch API

### Main Changes

- 根因：$DSH_HOME/cordis.patch.yml 的 managed block 仍选 searxng/jina，而注册这两个 id 的插件已卸载 → WEB_PROVIDER_CONFIGURED_MISSING（dsh-web/lib/index.js:123-136）；卸载不会回滚插件写进 HOME patch 的选择
- HOME patch 先清空为 []，再写入 web 行：searchProvider=deepseek-official、fetchProvider=deepseek-fetch-api
- profile patch 删除孤立的 - id: web-search（启动时 patch: entry not found 警告消失），migration block 其余条目未动
- 关键约束：本机 fake-ip DNS（198.18.0.0/15）使内置 http fetch 永远报 non-public IP（fetch-http requestOnce 先走 proxyRouteFor，无代理则本地解析并校验公网 IP）；常用代理端口无监听，故改走服务端 Fetch API
- 结论：ptc-bash 预设（mode: ptc）下写 TS 经 tools.web_fetch 调用是正规且唯一路径，与本次故障无关

### Git Commits

(No commits - planning session)

### Testing

- [OK] dsh --profile web --dump-config：web 行 = deepseek-official + deepseek-fetch-api，searxng/jina 归零
- [OK] web_search 返回结果；web_fetch https://example.com 与 https://github.com/Ero-Cat/hr_push 均 HTTP 200
- [OK] 配置热生效：改 patch 后下一次调用即生效，无需重启 dsh web

### Status

[OK] **Completed**

### Next Steps

- backups/ 下 3 份 patch 备份待用户确认后可删（原始 jina 版本 / 清空后 / 改 fetch 前）
- node_modules/dsh-plugin-web-search 软链残留（bundle 已无它，不影响加载），下次 dsh plugin --profile web install 清理
- 无关残留：web-ui-describe-image / web-ui-doctor 两条 patch not found 警告（@linxin666/dsh-web-all 旧子插件）


## Session 13: ptc-bash 0.2.1 适配与持久 bash 执行器
<!-- trellis-session: v=2 fp=5df7101c2996aafd -->

**Date**: 2026-10-19
**Task**: ptc-bash 0.2.1 适配与持久 bash 执行器
**Package**: dsh-plugin-ptc-bash
**Branch**: `master`

### Summary

0.2.1-rc.2 移除了内置的 `{{cwd}}` 变量，预设 persona suffix 触发严格插值导致每个请求装配失败；删除该子句（cwd 由 working-directory 服务提供）。同轮把 dsh-bash-win 从每次 bash -c 重写为每会话持久 bash -s（heredoc 帧协议、串行队列、超时/中断重建、沙箱门禁、结构化结果、后台独立进程）。子模块提交 238f222；测试 plugins 25/25、全量 70/68（2 项为已知行表漂移，另行处理）；用户手动验证通过。

### Git Commits

| Hash | Message |
|------|---------|
| `7ec68b5` | chore(ptc-bash): 子模块指针指向 0.2.1 适配提交 |

### Status

[OK] **Completed**


## Session 14: ollama-usage 上游契约变更修复与 v0.2.1 发版
<!-- trellis-session: v=2 fp=34f176662bc4a68d -->

**Date**: 2026-10-21
**Task**: ollama-usage 上游契约变更修复与 v0.2.1 发版
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

上游 2026-10 把 /api/usage 的 limits 配额字段换成逐日桶，插件解码失配后静默，胶囊与 hero 行消失一个月。改为 GET /api/balance 取数（legacy remaining_percent 反演为已用、credit 额度制映射为 monthly 窗口），重置时间改用绝对时刻，新增 unrecognised 状态让 200 解不出不再静默，移除官方已无的按模型明细。自检 140 条含反假绿断言，真机联调通过；子模块 40155c9（修复）+ 684e2b5（v0.2.1 版本提交），tag v0.2.1 与 Release 已发布并完成三向核对。

### Git Commits

| Hash | Message |
|------|---------|
| `457f9a8` | chore(ollama-usage): 子模块指针指向 /api/balance 修复提交 |
| `aa6c17a` | chore(release): ollama-usage v0.2.1（子模块指针） |

### Status

[OK] **Completed**


## Session 15: ptc-bash 对齐上游 0.2.1-rc.2 行表并发版
<!-- trellis-session: v=2 fp=07bfe33f57bb2443 -->

**Date**: 2026-10-21
**Task**: ptc-bash 对齐上游 0.2.1-rc.2 行表并发版
**Package**: dsh-plugin-ptc-bash
**Branch**: `master`

### Summary

预设行表与装机 ptc 对齐：吸收 time-context / tool-schedule / tool-plugin-market，删除上游已移除的 tool-ralph / subagent-codex / subagent-claude-code，同步 plan-mode 文案并去掉已失效的 backgroundMode；roster 与组合断言同步，flatten 与上游零行差异、npm test 70/70。版本保持 0.2.1：子模块提交 2777e62，v0.2.1 tag 移动到该提交并更新同名 GitHub Release；父仓库指针 b664633。

### Git Commits

| Hash | Message |
|------|---------|
| `b664633` | chore(release): ptc-bash v0.2.1 行表对齐（子模块指针） |

### Status

[OK] **Completed**


## Session 16: ptc-bash 适配 dsh 0.2.2 + 修复旧会话消失
<!-- trellis-session: v=2 fp=eecc0da34aca0667 -->

**Date**: 2026-11-24
**Task**: ptc-bash 适配 dsh 0.2.2 + 修复旧会话消失
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

dsh 0.2.2 升级后旧会话点击即消失：定位为 ptc-bash 预设残留 @deepseek-ai/dsh-tool-subagent-control/list-agents 子路径行（0.2.2 已并入主入口），整份预设组合失败导致 resume 报 never started，UI 表现为标题回落 session-<uuid>、侧栏行消失。修复：删该行与 tool-presentation，补 tool-executor-ptc/tool-office 及 tool-fs.applyPatch、tool-subagent-control.interrupt，modelSelectionSettings→modelSelection+modelDiscovery；composition-health 门禁改为解析完整 specifier 并新增回归用例；npm test 70/70。运行期验证：此前必现的两条会话标题与侧栏行恢复正常，另抽查 ecms-backend、dsh/any 各一条通过。清理 ~/.dsh/.agent-presets/ptc-bash 遗留副本（备份到 backups/）。发版：子模块 891a9c3 + tag v0.2.2 + GitHub Release，父仓库指针 e2edf7b。遗留：~/.dsh/.agent-presets/liangshen 同样属遗留副本未动；发版用 PAT 已在会话中明文出现，建议吊销。

### Git Commits

| Hash | Message |
|------|---------|
| `e2edf7b` | chore(release): ptc-bash v0.2.2（子模块指针） |

### Status

[OK] **Completed**


## Session 17: 修复 statusline 下拉菜单被 dsh 0.2.2 裁剪 + v0.3.1 发版
<!-- trellis-session: v=2 fp=dc96f126513b7b62 -->

**Date**: 2026-12-09
**Task**: 修复 statusline 下拉菜单被 dsh 0.2.2 裁剪 + v0.3.1 发版
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

dsh 0.2.2 升级后会话头部药丸在、点开的下拉菜单却不显示：定位为 .titleCluster{overflow:clip;mask-image} 裁掉了树内 position:absolute 的菜单（z-index 无效），座位契约本身写明 overlays must portal。修复：菜单改 createPortal(menu, document.body) + 实测 position:fixed 坐标（下方不足 240px 向上弹、水平与高度按视口夹取、打开期监听 scroll/resize 重定位、关闭判定同时看药丸与菜单）；portal 后菜单不再继承药丸的 12px/18px，字号钉在菜单规则上。测试：三个 harness 补 react-dom / document.body / 可量测节点 / 视口尺寸，新增 portal 容器、上下两种 placement、监听 0→2→0、fixed 定位与字号断言，四套 84/76/98/24 共 282 条全绿；实机 dsh 0.2.2-rc.5 GUI 复核两个座位并留修复前后截图。发版：子模块 912d493 + ba5e888、tag v0.3.1、GitHub Release，父仓库指针 4787a92。遗留：发版用 PAT 已在会话中明文出现需吊销；AGENTS.md 的既有改动与 .idea/ 未纳入本任务；本次备份目录 backups/trellis-statusline-20261125 已按要求删除。

### Git Commits

| Hash | Message |
|------|---------|
| `4787a92` | chore(release): trellis-statusline v0.3.1（子模块指针） |

### Status

[OK] **Completed**


## Session 18: dsh 0.3.0-rc.2 插件兼容升级与发版
<!-- trellis-session: v=2 fp=3ab8c3b1f6b22ccc -->

**Date**: 2026-12-15
**Task**: dsh 0.3.0-rc.2 插件兼容升级与发版
**Package**: dsh-plugin-ollama-usage
**Branch**: `master`

### Summary

4 个插件适配 DSH 0.3.0-rc.2 并发布 v0.3.x：版本声明（engines.dsh/peer）、路由准入迁移（auth + peer owner）、ptc-bash 预置行表对齐、suite async 预设名册；web-search 冻结。

### Main Changes

- engines.dsh 与 @deepseek-ai/dsh peer 统一到 ^0.3.0-rc.2；版本 0.3.x（ollama 0.3.0 / suite 0.3.0 / trellis 0.3.2 / ptc-bash 0.3.0）
- 路由从已删除的 connection.requestRejection 迁到 webServer auth:'required' + handler peer owner 校验（403）
- ptc-bash 预置行表对齐 0.3.0-rc.2 上游：tool-registry-ptc、tool-document、skill-filesystem.customSkillDirs、tool-plugin-manager 条件禁用、tool-fs 去 applyPatch；测试 YAML 方言改 parseEntryYaml
- suite presetStatus/buildStatus 改 async 并 await agentPresets.list()
- 发版：4 个仓库各 2 笔提交 + 注释 tag + GitHub Release；父仓库更新子模块指针与任务记录；web-search 未动

### Git Commits

| Hash | Message |
|------|---------|
| `529bc2a` | chore(submodules): dsh 0.3.0-rc.2 插件兼容升级（子模块指针 + 任务记录） |

### Testing

- [OK] ollama 142 / suite 70 / trellis 282 / ptc-bash 70 断言全绿；compat-check 4 个 COMPATIBLE；preset-diff 无差异
- [OK] 重启 dsh 后真机验证通过（用户确认）

### Status

[OK] **Completed**
