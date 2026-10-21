# ollama 用量插件失效诊断与修复

## Goal

恢复 `dsh-plugin-ollama-usage` 的会话内用量显示。用户价值：活动会话输入框下方与新会话 hero 行重新看到 Ollama Cloud 的窗口用量与重置时间；设置页继续能改 `baseURL` 与凭据来源。

## Background（2026-10-12 实测诊断）

**根因：上游 `/api/usage` 契约在 2026-09-14 之后改版，插件解码器只认旧形状；解不出即按设计静默不渲染。**

证据链：

1. **插件本身是活的，不是加载/注册故障。** `POST http://127.0.0.1:3080/ollama-usage/usage/read`（无 cookie）→ `401 unauthorized`；未知端点 `…/nope` 同样 401 ⇒ 信任栅栏先跑（`lib/index.js:541-554`），路由确已注册（`:656-677`）。
2. **凭据有效。** `~/.dsh/.credentials.yaml` 的 `refs.OLLAMA_API_KEY`（57 字符）实测可换到真实数据；profile patch 的 `- id: ollama-usage`（`baseURL: https://ollama.com` / `credentialMode: reference`）正常。
3. **旧形状（2026-09-14 实录）** —— `.trellis/tasks/archive/2026-09/09-14-ollama-usage-entry/research.md:128-138`：
   `{"activity":{…},"limits":{"session":{"usage":0.259,"models":[{"name":"deepseek-v4.1-flash","request_count":505}]},"weekly":{"usage":0.057,…}}}`
   插件解码器正照此写成：`parseUsage` 要求 `value.limits` 是对象，窗口读 `usage`（0..1）与 `models[].request_count`（`lib/index.js:363-406`）。
4. **现形状（2026-10-12 实测，同 key、同 endpoint）**：`{"range":"7d","scope":"self","granularity":"day","from":…,"until":…,"totals":{"request_count":1012},"buckets":[…8 条…]}`，`hasLimits: false`，与官方 OpenAPI 逐字一致（`ollama/docs/openapi.yaml` → `/api/usage` + `UsageResponse`，实测副本 `.scratch/ollama-openapi.yaml:1057-1088`）。
5. **失败模式**：`parseUsage` → `undefined` ⇒ `readUsage` → `{status:'none'}`（`lib/index.js:419-470`）⇒ 客户端 `phase='none'`，dock 与 hero 两处都渲染 `null`（`lib/client.js:417`、`:535`、`:593`、`:619`）；面板按设计不显示占位符、不报错（`docs/design-notes.md:67`、`:136-138`）。

### 配额数据的现居地：`/api/balance`

`GET /api/balance`（Bearer）实测：

```json
{"included":{"session":{"remaining_percent":96.01,"resets_at":"2026-10-12T03:00:00Z"},
             "weekly" :{"remaining_percent":99.29,"resets_at":"2026-10-19T00:00:00Z"}},
 "purchased":{"balance_usd":0}}
```

- schema = `BalanceResponse.included` → `LegacyIncludedBalance`（`session`/`weekly`，各 `{remaining_percent, resets_at}`）。
- 口径差异：**剩余**百分比（旧端点是**已用** `usage` 0..1）；**首次带 `resets_at`** —— `docs/design-notes.md:69-70` 预留的"返回时间戳则自动切绝对时间"分支现在才具备生效条件。
- `included` 是 `oneOf`：credit 制账号返 `IncludedBalance{balance_usd, allowance_usd, period}`，**没有 session/weekly**（见 Q2）。
- `monthly` 窗口：旧端点就没返回过（`research.md:135`），新体系同样不存在。

### 各模型请求数：官方 API 已确认不可得（本次专项核查）

1. **官方 OpenAPI 全量路径只有 15 条**：`/api/{generate,chat,embed,tags,ps,show,create,blobs,copy,pull,push,delete,version,usage,balance}` + `/v1/systemone`。账号用量面只有 `/api/usage`（`UsageResponse`）与 `/api/balance`（`BalanceResponse`）。
2. **`UsageResponse` 的字段全集** = `range/scope/granularity/from/until/totals/buckets`，桶内为 `UsageMetrics` = `request_count`、`usage_usd`、`input_tokens`、`cached_input_tokens`、`output_tokens` —— **没有 model 维度**（`.scratch/ollama-openapi.yaml:1020-1088`），与实测 7d 响应逐字吻合。
3. **不存在隐藏开关**：参数白名单实测只有 `range ∈ {24h,7d,30d}`、`scope ∈ {self,team}`；`models`/`model`/`group_by`/`breakdown`/`by_model`/`include` 全部 400 `unsupported or repeated parameter: …`（`granularity` 亦已废除）。
4. **上游社区记录同一结论**：ollama/ollama#12532 中，改版后的评论写明 *"What's missing from `/api/usage` is the per-model compute usage. Since usage is what ollama charges for, returning just the request count removes the ability to track model cost."* —— per-model 是**被移除**的能力，不是没找到。
5. **替代面**：新套餐按 token 计价（pricing FAQ：*"Usage is measured in tokens at each model's rates."*），API 只给逐日/整段的 `usage_usd` 与 token 计数；按模型只能看网页 `ollama.com/settings`。生态内第三方（CodexBar / Home Assistant 集成 / Chrome 扩展）一律靠浏览器 cookie 抓 HTML（`data-time`），社区自己评价为 *fragile / not appropriate for an API-key based integration*。
6. 时间窗：旧形状见于 2026-09-14，新形状见于 2026-10-12；issue 时间线显示 08-14 / 08-22 / 08-31 / 10-04 各有一条引用该 issue 的提交（GitHub API 本次限流，未能逐条读 diff，故不指认具体提交）。

### 影响面与现状

- 用户可见症状（按代码路径推断，尚未逐字复述确认）：活动会话下方的 Ollama 用量胶囊 + 新会话 hero 行用量行**一起消失**；设置页「Ollama 用量」卡片仍在（只读配置/凭据，不走 `usage/read`）。
- 版本与形态：v0.2.0（`git describe --tags`），`link:` 安装进 `web` profile，子模块工作树干净。
- 现有四个自检 harness 全绿（41+10+6 条）：钉的是"旧形状能解出正确结果"，**不含**"上游换形状后仍能显示"的反假绿用例 ⇒ 本次必须补形状变更守卫。
- 改动面收敛在 Host 半取数/解码（`lib/index.js:363-470`）与客户端渲染字段（`lib/client.js:478-506`、`:531-566`），外加 locale 文案与自检。

## Requirements

- **R1 恢复显示**：胶囊与 hero 行重新出现，数值取自 `GET /api/balance` 的窗口数据；百分比语义为**已用**（`100 - remaining_percent`），文案沿用插件既有的"窗口用量 %"。
- **R2 重置时间**：窗口重置按 `resets_at` 显示绝对时间；缺失时才退回"每 5 小时 / 每 7 天重置"的滚动文案。
- **R3 形状守卫（反假绿）**：自检新增"balance 的 legacy 形状 → 解出预期百分比与重置时间"，并钉住"旧 `limits` 形状不再被当作有效结果"，防止同类静默失效再发生。
- **R4 降级可见**：不改"无凭据 / 404 / 非 2xx 静默"的既有约定，但**端点 200 却解不出**必须留下可诊断痕迹（启动日志或设置卡片状态），不得再无声消失。
- **R5 凭据边界不变**：继续只读 `apiKeyEnv`（reference）或只写 `OLLAMA_USAGE_API_KEY`（direct），不引入任何外部引用写入接口。
- **R6 移除失效渲染路径**：面板展开区的"各模型请求数"（`lib/client.js:494-504`）失去数据源，连同其样式与文案一并删除，不留死代码（与自检里既有的"无死类名"守卫一致）。
- **R7 credit/额度制口径**：`included` 为 `{balance_usd, allowance_usd, period:{from,until}}` 时按 `monthly` 窗口渲染：`已用% = (allowance_usd - balance_usd) / allowance_usd`（钳制到 0..1，并按 1e-6 取整避免浮点噪声），重置时间取 `period.until`；`allowance_usd ≤ 0` 或字段非数 ⇒ 按 R4 处理。
- **R8 取数单点**：Host 半只发一个请求（`/api/balance`），不再调用 `/api/usage`；`endpoint` 视图字段随之变为 `{baseURL}/api/balance`（`baseURL` 不以 `/api` 结尾时自动补齐的既有规则不变）。

## Acceptance Criteria

- [ ] 活动会话下方出现用量胶囊，数值与 `GET /api/balance` 一致（当前账号应为 session 已用 ≈ 3.99%、weekly 已用 ≈ 0.71%）。
- [ ] 新会话 hero 行同样出现用量行；面板显示两窗口的已用百分比、进度条与**绝对**重置时间。
- [ ] 面板不再出现"各模型请求数"区块，且样式表中对应类名一并移除。
- [ ] 断网 / 无凭据 / 端点 404 时仍静默；端点 200 但形状不认识时给出可定位提示。
- [ ] `npm test` 全绿，并新增"balance legacy 形状 → 正确显示"与"旧 limits 形状 → 不再静默"两类断言。
- [ ] 手工复核：把 profile patch 的 `baseURL` 指向 404 端点后仍静默，不产生报错风暴。
- [ ] credit 形状（`{balance_usd, allowance_usd, period}`）按 `monthly` 窗口渲染：已用 % = `(allowance - balance)/allowance`，重置时间取 `period.until`（夹具覆盖，无真账号可验）。

## Out of scope

- **恢复按模型明细**：官方 API 无该数据源（见上节专项核查），改用 cookie 抓取 `ollama.com/settings` HTML 明确不做。
- 面板新增"逐日请求量 / 花费"区块（`/api/usage` 的 `totals`/`buckets`）——本次不做，除非后续单独立项。
- 改插件席位、样式几何、Host 半的路由/栅栏结构、`credentialMode` 语义。

## 决策记录（已定）

| 项 | 裁决 | 影响 |
|---|---|---|
| **Q1 显示口径** | **A：配额口径** —— 改取 `GET /api/balance` | 胶囊/面板恢复「窗口已用 % + 重置时间」；按模型明细删除 |
| **Q2 额度制兼容** | **(i)：legacy 与 credit 两种口径都渲染** | credit 形状映射为 `monthly` 窗口，胶囊语义统一为「配额已用 %」 |
