# 实施计划：bal 取数切换 + credit 兼容 + 反假绿

## 顺序清单

### 1. Host 半（lib/index.js）

- [x] `:11` 模块头注释：`/api/usage` → `/api/balance`（说明取的是配额面）。
- [x] `:172-176` `usageURL()` → `balanceURL()`（保留 `/api` 补齐规则，路径 `/balance`）；`:215`、`:237` 两处 `endpoint:` 引用同步。
- [x] `:363-406` 解码重写：`parseWindow`/`parseUsage` → `parseLegacyWindow` / `parseCreditWindow` / `parseBalance`，新增 `clampFraction`（1e-6 取整 + 钳制）；`WINDOW_KEYS` 语义改为「legacy 的两个窗口键」。
- [x] `:419-470` `readUsage`：换 URL；JSON 解析失败与非 JSON 200 → `unrecognised`；两分支都解不出 → `unrecognised` + 去重日志；404/非 2xx/网络/体积保持原样。
- [x] 模块级去重变量（如 `lastUnrecognisedSignature`）与 `reportUnrecognised()`；只打顶层键名。
- [x] `handleRequest`（`:480-498`）不变：`usage/read` 继续直接回 `readUsage` 的结果。

### 2. 客户端（lib/client.js）

- [x] `:264-281` `decodeWindow`：删 `models` 解析，只留 `{usage, resetsAt}`。
- [x] `:478-506` `WindowRow`：删 `models.length > 0` 分支与 `<ul>`。
- [x] `:98-100` CSS：删 `.ollama-usage-models` / `.ollama-usage-models li` / `.ollama-usage-modelname` 三条规则（自检「每个渲染类都有规则」会反向验证）。
- [x] `:136-232` `COPY_ZH`/`COPY_EN`：删 `requests`；新增 `fetchUnrecognised`（中英各一，措辞指向「端点已改版/形状不识别」）。
- [x] `:335` store 增加 `status`；`:406-420` `refresh()` 记录信封的 `status`（`ok`/`unsupported`/`none`/`unrecognised`）；`:435-443` `useUsage()` 一并暴露。
- [x] `:791-796` 设置卡片 `usageStatus`：新增 `unrecognised` 分支（优先级：loading > ok > unrecognised > none）。

### 3. 自检（反假绿是重点）

- [x] `test/host.test.mjs:285`、`:296`、`:309`：`…/api/usage` → `…/api/balance`。
- [x] `:348-380` 重做解码段：
  - [x] 404 → `{status:'unsupported'}`（保留）。
  - [x] legacy balance 夹具（`remaining_percent: 96.01/99.29` + 两个 `resets_at`）→ 断言 `session.usage === 0.0399`、`weekly.usage === 0.0071`、`resetsAt` 原样透传、键集 `['fetchedAt','session','weekly']`。
  - [x] credit 夹具（`balance_usd: 8`, `allowance_usd: 10`, `period.until`）→ 断言 `monthly.usage === 0.2` 且 `resetsAt === period.until`。
  - [x] **旧 `limits` 形状**（本次事故的原载荷）→ 断言 `{status:'unrecognised'}`，不再静默 `none`。
  - [x] **今日真实 `/api/usage` buckets 载荷**（`range/scope/granularity/totals/buckets`）→ 断言 `unrecognised`。
  - [x] 非 JSON 200 → `unrecognised`（由 `none` 改判）。
  - [x] 保留「响应里不含密钥」断言。
- [x] `test/card.test.mjs:98` endpoint 夹具 → `https://ollama.com/api/balance`。
- [x] `test/client.test.mjs`：六个 endpoint、路由前缀、命名空间断言不变；死类名守卫应自动覆盖 CSS/渲染同步。

### 4. 文档

- [x] `docs/design-notes.md:62-70`「取数口径」改写：`/api/balance`、`included` 的 `oneOf`、两种映射公式、per-model 已不存在、`unrecognised` 语义。
- [x] `docs/design-notes.md:134-147` 排障：新增「端点改版 → 设置卡片提示 + 一行启动日志」这条路径。
- [x] `docs/design-notes.md:152` 内部结构行：`/usage 取数` → `/balance 取数`。
- [x] 双语 README 实现时再 grep 一次 `模型`/`model`/`api/usage` 复核（当前 grep 无命中）。

## 验证命令

```bash
cd dsh-plugin-ollama-usage
node --check lib/index.js && node --check lib/client.js   # 无构建步骤的语法自检
npm test                                                  # 4 个 harness 全绿
node ../.scratch/probe-ollama-balance.mjs                 # 只读线上对照（当日数值）
```

用户侧最终验收（需重启 dsh，会结束本 agent 会话，由用户执行）：活动会话下方胶囊 + 新会话 hero 行出现，数值与 `GET /api/balance` 一致（当日基准 session ≈ 3.99%、weekly ≈ 0.71%，重置时间 03:00 / 10-19 00:00 级别）。

## 风险与回滚点

| 风险 | 对策 |
|---|---|
| 剩余 vs 已用写反（最容易犯） | 用 `96.01 → 0.0399` 固定断言钉死方向 |
| 浮点噪声进 UI/断言 | `clampFraction` 的 1e-6 取整，断言直接写 `0.0399` |
| credit 分支无真账号可验 | 夹具覆盖 + 形状不匹配时降级为 `unrecognised` |
| 删 CSS 漏删渲染类（或反之） | `client.test.mjs:272` 的「每个渲染类都有规则」守卫 |
| 日志刷屏 | 按顶层键签名去重，每个形状只记一次 |

- **回滚**：`git -C dsh-plugin-ollama-usage checkout -- .`（本轮不提交，工作树即回滚点）。
- **不碰**：profile patch、凭据文件、席位/路由/栅栏/Config；不发版、不提交、不推送（需用户明确同意）。

## 开工前复核

- [x] `prd.md` 的 R1–R8 与验收项逐条对得上本清单。
- [x] `git -C dsh-plugin-ollama-usage status --short` 干净（当前干净，v0.2.0）。
- [x] 用户已明确批准最终规划摘要。
## 执行结果（2026-10-12）

- 改动文件（子模块 `dsh-plugin-ollama-usage`，**未提交**）：`lib/index.js`、`lib/client.js`、
  `test/host.test.mjs`、`test/card.test.mjs`、`docs/design-notes.md`、`README.md`、`README.zh.md`；
  `git diff --stat` = 7 文件、+243/-113。
- `node --check lib/index.js` / `lib/client.js` 通过（无构建步骤）。
- `npm test` = **140/140**：host 82、client 41、card 11、hero 6。
- **真机联调通过**（`.scratch/verify-ollama-usage-live.mjs`：用假 ctx 挂载 Host 半并驱动它自有的路由，
  打真实 `GET https://ollama.com/api/balance`）：

  ```json
  {"status":"ok","usage":{"fetchedAt":"2026-10-12T02:39:11.677Z",
   "session":{"usage":0.0862,"resetsAt":"2026-10-12T03:00:00.000Z"},
   "weekly":{"usage":0.0152,"resetsAt":"2026-10-19T00:00:00.000Z"}}}
  ```

  → session 已用 8.6%、weekly 已用 1.5%，重置时间为绝对口径（数值随时间变动，验收看"有数字且口径正确"）。
- 待用户侧确认：**重启 dsh** 后活动会话胶囊与新会话 hero 行出现（重启会结束 agent 会话，由用户执行）。
- **只读复核（子代理，2026-10-12）**：结论「可以交付」，无 blocker；6 条 minor/nit 已全部修掉 ——
  hero 夹具残留的 `models: []`、200-body 读取失败改判 `unrecognised`、补 allowance=0 与百分比越界两条
  拒绝断言、日志"不含值"断言、文档取整/钳制顺序、`shapeSignature` 对数组的措辞。
- 未做：提交、推送、发版（AGENTS.md 要求用户明确同意）；profile patch 与凭据文件未改动。
