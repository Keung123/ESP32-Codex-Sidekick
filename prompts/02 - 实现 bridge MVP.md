# Prompt 02：实现 bridge MVP

用于 Phase 2。目标是先把本机状态网关跑起来，不依赖真实设备和真实 Codex 状态。

```text
请按 AGENTS.md 工作。任务：实现 bridge MVP。

请先阅读：
- README.md
- 00 - 项目计划.md
- 02 - 任务清单.md
- docs/00 - 架构设计.md
- docs/01 - 状态协议.md
- docs/02 - Codex 集成设计.md
- docs/03 - 安全说明.md
- bridge/README.md

要求：
- 首选 Python，除非你能说明 Node/Go 更适合。
- 建立 WebSocket server，支持 docs/01 - 状态协议.md 的 `hello`、`status_snapshot`、`input_event`。
- 先做 `MockStatusProvider`，每 1-2 秒推送状态变化。
- 添加 `codex login status` 检查，但不要要求用户一定已经登录。
- 预留 `TaskStatusProvider`、`UsageProvider`、`PromptSink`、`SpeechProvider` 接口。
- 添加 hook collector endpoint 的最小占位，用于后续 CodexHookProvider；可以先只接收 mock hook event。
- 明确 bridge、hook、device 的边界：hook 只上报事件，bridge 维护连接和状态，device 只显示协议数据。
- 配置中预留 WSL/Windows 两种 Codex 来源。
- 不处理真实 token；不保存密钥；debug logging 默认关闭。
- 添加最小测试或手动测试步骤。

成功标准：
1. 可以运行 `python -m bridge --mock` 或等价命令。
2. WebSocket 客户端连接后收到 `status_snapshot`。
3. Mock hook event 可以被 bridge 接收并转换为 `status_snapshot`。
4. `usage.confidence` 默认是 `unknown` 或 `estimated`，不伪造 precise。
5. README/文档说明运行方式、配置和安全边界。
```
