# Prompt 03：接入 Codex hooks

用于 Phase 3。目标是让日常 WSL Codex / Windows native Codex 能把状态事件上报给 bridge。

```text
请按 AGENTS.md 工作。任务：实现 CodexHookProvider 和 hook collector 的真实接入。

请先阅读：
- docs/00 - 架构设计.md
- docs/01 - 状态协议.md
- docs/02 - Codex 集成设计.md
- docs/03 - 安全说明.md
- docs/05 - 编译运行指南.md
- bridge/README.md

要求：
- 先检查当前 Codex CLI 的 hooks 文档、`codex --help`、`codex features list` 和本机 config 约束。
- 不要把 hook 当作 bridge 替代品；hook 只 POST 事件到 bridge collector。
- 实现 `CodexHookProvider`，把 hook event 映射为 `TaskSnapshot`。
- 至少覆盖：session start、user prompt submit、tool use、permission request、stop/error。
- 添加 source stale 策略：hook 超时、失败或长时间无事件时，bridge 不伪造状态。
- 提供 WSL hook 示例和 Windows `commandWindows` 示例。
- hook command 不得包含 token、OAuth、ChatGPT auth 文件路径或敏感 transcript。
- 如果 exact schema 无法稳定确认，先把字段标为 experimental，并保留 raw sample 的脱敏测试 fixture。

成功标准：
1. 本地 mock hook payload 可以更新 bridge 状态。
2. WSL 和 Windows 配置示例都写入文档或 bridge README。
3. `PermissionRequest` 能映射为 `waiting` + `needs_attention=true`。
4. `Stop` 或 error 能映射为 `done`/`error`，并保留最后事件摘要。
5. 添加测试或手动验证步骤。
```
