# Codex 集成设计

## 现实判断

精确实时的“remaining token”不一定对所有用户计划、所有 Codex 表面都有稳定本地 API。这个问题应该放在 `UsageProvider` 后面处理，不应该进入固件。

UI 必须支持四种置信度：

| Confidence | 含义 | UI 标注 |
|---|---|---|
| `precise` | 来自官方、稳定、可解释的 usage/compliance/profile 数据 | 可不额外提示 |
| `estimated` | 根据本地 session 事件、上下文长度或 JSONL 事件估算 | 显示 `est.` |
| `manual` | 用户配置的限额或上次记录 | 显示 `manual` |
| `unknown` | 当前不可得 | 显示 `unknown` 或隐藏百分比 |

只有来源稳定、可解释、可复现时，才允许显示 `precise`。MVP 默认 `estimated` 或 `unknown`。

## 状态来源优先级

### 1. Mock provider

用途：先验证 bridge、WebSocket、UI 和设备重连，不依赖 Codex。

### 2. Codex hooks

用途：覆盖日常手动使用 Codex CLI/TUI 的场景。hooks 可以在 session 开始、工具调用、权限请求、用户提交 prompt、停止等时机触发，把事件发给 bridge。

设计原则：

- hook 脚本只做一件事：把事件 POST 到 bridge 的本机 collector endpoint。
- hook 不直接连接 ESP32，不保存状态，不处理 ASR，不写密钥。
- hook 事件进入 bridge 后转换为 `TaskSnapshot`。
- WSL 和 Windows native Codex 都可以配置 hook；bridge 负责合并。
- exact hook schema 要按当前 Codex CLI 版本和官方文档验证后再固化。

建议事件映射：

| Hook event | 状态映射 |
|---|---|
| `SessionStart` | `ready` 或 `working`，记录 workspace/model/surface |
| `UserPromptSubmit` | `working`，更新 task title |
| `PreToolUse` / `PostToolUse` | `working`，更新 latest event |
| `PermissionRequest` | `waiting`，标记 `needs_attention=true` |
| `Stop` | `done` 或 `ready`，记录 final event |
| hook 失败或超时 | bridge 保留最后状态并标记 source stale |

### 3. Codex CLI 登录状态

用于基本 readiness：

```bash
codex login status
```

预期作用：告诉 bridge 当前 Codex CLI 是否已登录。它不能代表任务正在运行。

### 4. Codex CLI 受控脚本运行

bridge 主动启动的任务可以使用：

```bash
codex exec --json "summarize current repo status"
```

预期作用：bridge 读取 JSONL 事件流，推断 `working`、`waiting`、`done`、`error` 和最终摘要。这只覆盖 bridge 发起的任务，不覆盖用户手动打开的 TUI 会话。

### 5. Codex app / IDE / app-server

可以调查本地 logs、app server、CLI task JSON 或官方 API 是否暴露足够状态。该路径必须放在 `TaskStatusProvider` 后面，并标记 experimental，不能让设备协议依赖它。

### 6. Usage / token activity

需要调查当前账号/工作区可用的官方来源：

- Codex usage page / limit banner。
- Compliance API，如果当前计划可用。
- Codex profile usage stats / token activity，如果当前计划可用。
- OpenAI API usage dashboard，仅适用于 API-key 工作流。

不要在固件中硬编码私有网页 endpoint；bridge 侧即使做实验 scraper，也必须隔离、可关闭、明确标注。

## Bridge 模型

```text
CodexStatusAggregator
  - AuthProvider
  - TaskStatusProvider[]
      - MockStatusProvider
      - CodexHookProvider
      - CodexExecJsonProvider
      - CodexAppServerProvider (experimental)
  - UsageProvider
  - PromptSink
```

示例 snapshot：

```json
{
  "type": "status_snapshot",
  "schema_version": 1,
  "device_id": "desk-01",
  "timestamp": "2026-05-30T15:24:00+08:00",
  "codex": {
    "state": "working",
    "auth": "ok",
    "surface": "cli",
    "source": "hook",
    "model": "gpt-5-codex",
    "task_title": "Implement bridge websocket MVP",
    "last_event": "Running tests",
    "needs_attention": false
  },
  "usage": {
    "confidence": "estimated",
    "context_percent": 22,
    "agentic_window_percent": null,
    "weekly_percent": null,
    "reset_hint": "unknown"
  }
}
```

## WSL / Windows 工作方式

推荐拓扑：

1. bridge 长期运行在 Windows host 或一个 ESP32 可访问的 LAN 地址。
2. WSL Codex hook 把事件 POST 到 bridge。
3. Windows native Codex hook 也把事件 POST 到同一个 bridge。
4. ESP32 只连接 bridge，不关心事件来自 WSL 还是 Windows。

注意事项：

- bridge 管理 API 默认只绑定 `127.0.0.1`。
- 给 ESP32 用的 WebSocket 只有在显式配置后才绑定 LAN。
- WSL 到 Windows host 的地址、Windows 防火墙、端口转发要在 `docs/05 - 编译运行指南.md` 记录。
- 不要把 ChatGPT/OAuth/API token 放进 hook command 或设备配置。

## Prompt sink 选项

先做简单 sink：

- 把 clean prompt 打印到 bridge terminal。
- 保存到 `outbox/latest_prompt.md`。
- 复制到剪贴板。

后续再添加：

- 用 prompt 运行 `codex exec`。
- 打开新的 Codex CLI session。
- 如果有稳定集成，再发送给 IDE extension。
- 创建 GitHub issue 或 task。

## 建议语音 Prompt 模板

### 代码任务

```text
你是我的 coding agent。请先阅读相关文件并制定计划，不要马上修改代码。任务：{{transcript}}
成功标准：给出可验证结果，必要时运行测试，最后总结修改点。
```

### Review task

```text
请审查当前未提交改动，重点关注安全、状态协议、固件资源占用和密钥泄露风险。发现问题按 P0/P1/P2 分类。
```

### Build debugging

```text
请根据下面的 build log 排查 ESP-IDF/xiaozhi 编译问题。先解释最可能原因，再给最小修复步骤。
```

## 不要做

- 不要把 OAuth token、API key 或 Codex auth 文件发给设备。
- 不要默认记录完整语音转写；它可能包含私有代码名、路径或凭据。
- 不要抓取未文档化 endpoint，除非隔离在 experimental provider 后面并明确标注。
- 不要在 provider 不能证明精确时声称 token 数字是 `precise`。
- 不要让 hook 自动绕过 Codex approval 或 sandbox。
