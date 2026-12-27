# Changelog

## [Unreleased]

### Fixed

- **CC Switch 里 Codex 只认 3 个 `chat-*` 模型**：`tools/ccswitch-provider.mjs` 把模型清单写死，
  TeleAgent 桌面端后续下发的 `xing4.1-preview` / `qwen4-max` / `kimi-k3.1-pro-a` /
  `deepseek-v4.1-flash-1214-53zmyk` 在 Codex 里选不到。现在直接读取桌面端
  `model-catalog.json`（取不到才退回内置 3 个），同时带上正确的显示名和上下文长度；
  `--apply` 在当前 Codex 配置指向本代理时还会同步刷新
  `~/.codex/cc-switch-model-catalog.json`（自动备份）。
- **切换 CC Switch 供应商后 Codex“连不上模型”**：Codex Desktop 只在启动时加载
  `model_provider`，切完供应商不重启/新建会话时，请求仍发往 `api.openai.com` 并得到 401
  （`Missing bearer or basic authentication in header`），本代理其实没收到请求。README 与工具
  输出现在明确要求切换后重启 Codex（或新建会话），并给出用 `codex exec` 看到
  `provider: custom` 的核对方式。

### Documentation

- README 显著位置写明 TeleAgent 上游会因「反代 API」等异常使用封禁账号：上游返回
  `HTTP 401` / `code 40109` / `current user is banned`，官方客户端对应提示为
  “检测到您的账户存在异常行为，如反代API等，已被封禁。如需申诉，请联系在线客服。”
  同时记录流式请求在 Codex 中表现为 `stream disconnected before completion`，以及只能走
  TeleAgent 官方在线客服申诉、不要用换号/换共享 key 规避封禁。

### Changed

- `GET /v1/models` 增加 `name` / `display_name` / `context_window` / `max_output_tokens`，
  DSH 等支持模型发现的客户端不用再退回默认上下文长度。

## [0.3.2] - 2026-11-07

### Added

- **提示词自检**：每次启动 / 切换内核后回读内核 `GET /config`，核对 `agent.build.prompt`
  是否真的是下发的版本；结果暴露为 `/healthz` 的 `agent` 字段
  （`client` / `promptChars` / `promptSha` / `verified`），并同步显示在管理台「接入信息 → 提示词」。
  这样「模型又自称星辰」时，不必再靠猜是客户端没发提示词、还是内核没用上。
- `tools/probe-prompt.mjs`（`npm run probe:prompt`）：离线起一个内核，下发带金丝雀的提示词再读回，
  `--builtin` 可对照内核自带人设。
- 启动日志会明确打印当前提示词来源与字符数；`verified` 为 `false` 或内核里出现「星辰超级智能体」时告警。

## [0.3.1] - 2026-11-07

### Fixed

- **内置「星辰超级智能体」提示词盖过客户端提示词**。抓包（`tools/capture-upstream.mjs`）确认：
  内核把 `agent.build.prompt` 作为唯一一条 `system` 消息发往上游，一旦该配置缺省就会回落到
  硬编码的内置人设（强制中文、拒绝透露提示词、自称星辰）。原实现里客户端没给提示词时传空串，
  于是回落——现在**始终显式覆盖**，空提示词改用中性兜底 `NEUTRAL_AGENT_PROMPT`。
- 只取**第一条** `system` 消息作为提示词，导致客户端把提示词拆成多条（或写在 `developer` 角色、
  Responses 的 `input` 里）时丢失；现在 `system` / `developer` 全部按顺序合并。
- 首轮把 system 文本又拼进用户消息，等于把两份指令同时喂给模型；已移除，system 只作为 agent prompt 存在。

### Added

- `tools/capture-upstream.mjs` + `TA_UPSTREAM_BASE_URL`：把内核上游请求引到本机抓包代理，
  落盘 `runtime/capture/req-*.json`，用来看清真正发出去的 system prompt。
- `TA_FALLBACK_PROMPT`：自定义「客户端没给提示词」时的兜底人设。
- `TA_BUILTIN_PROMPT=1`：显式要求使用内核自带提示词（排障/对比用）。
- `npm run capture` 快捷启动抓包代理。

## [0.3.0] - 2026-11-07

### Added

- **Web 管理台**：`http://127.0.0.1:8787/admin`（访问 `/` 自动跳转）。单文件页面，无外部依赖：
  概览卡片（密钥数 / 启用数 / 今日请求 / 累计请求）、近 14 天调用趋势、密钥表格、最近调用流水。
- **多 API Key**：`lib/keystore.mjs` 管理密钥表，支持批量生成（1–50 把）、命名、备注、有效期、
  停用/启用、删除、重置统计；密钥落 `runtime/config/api-keys.json`（已被 `.gitignore` 覆盖）。
- **批量操作**：表格支持全选/多选后批量启用、停用、重置统计、删除。
- **按密钥计量**：每次调用记录到具体密钥（今日/累计次数、输入输出 token、最后使用时间），
  三套协议（OpenAI / Responses / Anthropic）都会记账；流式请求同样统计。
- **鉴权模式**：`自动`（密钥表非空即校验）/ `强制校验` / `关闭校验`，管理台可即时切换。
  环境变量 `TA_API_KEY` 仍然有效，作为不受管理的「主密钥」直接放行。
- 管理接口：`/admin/api/state`、`/admin/api/keys`、`/admin/api/keys/:id`、
  `/admin/api/keys/bulk`、`/admin/api/settings`。
- 环境变量 `TA_KEYS_FILE`（自定义密钥表路径）、`TA_ADMIN_TOKEN`（给管理接口加令牌）。
- `GET /healthz` 增加 `authRequired` 与启用密钥数。

### Security

- 管理台只接受回环地址访问（服务本身也只绑 `127.0.0.1`）；设置 `TA_ADMIN_TOKEN` 后，
  所有 `/admin/api/*` 都需要携带该令牌。

### Fixed

- 密钥全部停用后，`自动` 模式不再意外退回「允许匿名调用」——只要密钥表非空就必须带 key。

## [0.2.0] - 2026-11-07

### Added

- **按客户端切换系统提示词**：Codex 用请求里的 `instructions`、Claude Code 用 `system`、
  OpenAI 兼容客户端用首条 `system` 消息作为 kernel 的 `agent.build.prompt`；
  提示词变化时自动切换内核并清空会话映射（工具调用挂起期间不切）。
- **Responses 协议的工具中继**：客户端的 `tools` 挂成 kernel 侧 MCP 工具，
  模型调用时挂起，翻成 `function_call` 交回客户端执行，结果在下一轮请求里回填。
- **custom（freeform）工具支持**：`apply_patch` 这类不是 JSON 参数的工具，
  包装成单字符串参数 `input`，回传时还原为 `custom_tool_call` / `custom_tool_call_output`，
  并补 `response.custom_tool_call_input.delta/done` 事件。
- `examples/codex-config.toml`：Codex 直连本网关的最小配置。
- `tools/ccswitch-provider.mjs`：把本网关注册为 CC Switch 的 claude / codex 供应商。
- `tools/probe-tools.mjs`：工具注册表探针（验证 MCP 挂载与内置工具开关）。
- 环境变量 `TA_GATEWAY_KEY` / `local.secrets.json` 提供上游 gateway key。

### Fixed

- **身份被 kernel 钉死成「星辰超级智能体」**：对话层声明无效（模型会拒绝），
  改为启动内核时替换 `agent.build.prompt`。实测 Codex 已正确回答「我是 Codex」。
- **产出文件被追加「AI生成」水印**：kernel 的 `report_final_files` 触发水印插件，
  连同 `session_*`、`skill_*` 等副作用工具一并禁用。
- 模型 `options.temperature: true` 会被上游当成布尔值拒绝（400），不再写入。
- 内核切换后工具桥不会重新挂载的问题（`bridge.attach`）。
- 事件流读取在 abort 时产生未处理拒绝、导致进程退出的问题。

## [0.1.0] - 2026-11-06

### Added

- 复用桌面端登录态（Chromium `v10` + DPAPI 解密），经 kernel 原生签名访问上游。
- `/v1/chat/completions`、`/v1/responses`、`/v1/messages` 三套协议。
- 流式 SSE、思维链 `reasoning_content`、错误归一（含 `insufficient quota`）。
- `tools/doctor.mjs` 环境自检、`tools/probe-kernel.mjs` 链路探针。
