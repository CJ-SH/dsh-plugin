# 设计：取数与解码从 /api/usage 旧形状切到 /api/balance

## 边界

只动 `dsh-plugin-ollama-usage` 包内的四个面：Host 取数/解码（`lib/index.js`）、客户端渲染（`lib/client.js`）、内置文案（两个 `COPY_*` 常量）、自检（`test/*.mjs`）+ 文档（`docs/design-notes.md`）。**席位、路由前缀、信任栅栏、`Config`、凭据 seam 一律不动**；`locale/*.json` 只承载插件清单 meta，不改。

## 数据契约

### Host → Ollama（全程唯一一次请求）

`GET {baseURL}/api/balance`，`accept: application/json`，`authorization: Bearer <key>`，`redirect: error`，15s 超时，1 MiB 体积上限（沿用现有常量与 `/api` 补齐规则）。

响应 `BalanceResponse` 的 `included` 是 `oneOf`：

| 分支 | 形状 | 映射 |
|---|---|---|
| `LegacyIncludedBalance` | `{session:{remaining_percent,resets_at}, weekly:{…}}` | `session` / `weekly` 窗口：`usage = clamp((100 - remaining_percent) / 100)`，`resetsAt = resets_at` |
| `IncludedBalance` | `{balance_usd, allowance_usd, period:{from,until}}` | `monthly` 窗口：`usage = clamp((allowance_usd - balance_usd) / allowance_usd)`，`resetsAt = period.until` |

- `purchased` 不消费（Out of scope）。
- 判定顺序：先扫 `session`/`weekly`；一个都没解出才试 credit 分支（`oneOf` 语义下二者互斥，顺序只是确定性来源）。
- 百分比一律 `Math.round(x * 1e6) / 1e6` 后钳制到 0..1：`96.01 → 0.0399`、`99.29 → 0.0071`，避免二进制浮点噪声（`(100-96.01)/100 === 0.039900000000000005`）进 UI 和断言。
- `isoInstant` 已有的 ISO 串 / 秒 / 毫秒容忍逻辑保留；`period.until` 缺失时回落 `CADENCE.monthly` 的「每 30 天重置」文案。

### Host → 客户端（RPC 形状不变）

`POST /ollama-usage/usage/read` → `{ok:true, value:{status, usage?}}`，`usage = {fetchedAt, session?, weekly?, monthly?}`，窗口 = `{usage: 0..1, resetsAt?}` —— **`models` 字段彻底消失**。

`status` 判定表：

| 情形 | status | 与旧行为 |
|---|---|---|
| 无 `credentials` 服务 / `resolve` 抛错 / 密钥为空 | `none` | 不变 |
| `fetch` 抛错（DNS/超时/网络） | `none` | 不变 |
| HTTP 404 | `unsupported` | 不变（自建端点无此面） |
| 其它非 2xx | `none` | 不变 |
| 声明或实际体积超限 | `none` | 不变 |
| 200 但 body 非 JSON | `unrecognised` | **原为 `none`** |
| 200 且 JSON，但两分支都解不出 | `unrecognised` | **新增** |
| 200 且解出至少一个窗口 | `ok` | 形状换代 |

## 降级与可诊断（R4）

- `unrecognised` 只在「HTTP 200 且有载荷、但按当前契约解不出」时产生 —— 即**这次的失效类别**不再落入静默。
- Host 端按「顶层键签名」去重后打一行日志：`[ollama-usage] unrecognised /api/balance payload (top-level keys: …)` —— 只打键名不打值（与「错误信息不含密钥」的既有约束同源），5 分钟轮询不会刷屏。
- 客户端设置卡片多一行状态文案 `fetchUnrecognised`（「端点返回了无法识别的用量格式」/ EN），胶囊与 hero 行照旧不显示（确实没有数字可显示）。

## 兼容、取舍与运维

- **旧 `limits` 形状不再被接受**（R3）：若某处仍返回旧形状，结果是 `unrecognised` 而不是静默 `none` —— 这正是反假绿断言要钉住的方向。
- **credit 映射为 `monthly`** 而非新窗口类型：`WINDOW_ORDER`/`CADENCE`/`copy.window.monthly`/`headlineOf` 全部复用，零结构性改动。
- **放弃 per-model 明细**（官方 API 已无该字段），连同样式与文案删除，符合自检里既有的「每个渲染类都有规则」守卫。
- **不显示美元数额与已购余额**：本轮只承诺「已用 %」；如需 `$x / $y` 与 `purchased.balance_usd` 另立项。
- **端点名 `usage/read` 保留**：改名的收益是措辞，代价是跨半边契约、路由与三份自检的连锁改动，不值。
- 运维：`link:` 安装 ⇒ 源码即产物，profile patch 无需改动（`baseURL`/`credentialMode` 语义不变）。插件在 dsh **启动时**加载，重启才能确保新代码生效（重启会结束当前 agent 会话，由用户执行）。
- 回滚：本轮不提交，工作树即回滚点 —— `git -C dsh-plugin-ollama-usage checkout -- .`。
