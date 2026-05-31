# Prompt 05：实现语音 Prompt MVP

用于 Phase 5。目标是验证“说一句 -> 转成可用 Prompt -> 放进开发流程”，不要做完整对话助手。

```text
请按 AGENTS.md 工作。任务：实现语音 Prompt MVP。

请先阅读：
- docs/01 - 状态协议.md
- docs/03 - 安全说明.md
- docs/07 - 语音 Prompt 工作流.md
- bridge/README.md

约束：
- 不要先做完整对话助手。
- 设备端只负责触发录音、发送音频或发送 voice event。
- bridge 负责 ASR、prompt cleanup、输出到 sink。
- 可以先用 mock ASR：把输入文本当 transcript，验证流程。
- prompt 模板可配置，不要硬编码在固件中。
- 默认中文 Prompt 风格，保留英文 code terms、file names、branch names、error messages。
- 不默认保存 raw audio 或完整 transcript。
- 如果 ASR 需要云服务，必须先说明 opt-in、密钥位置和日志脱敏策略。

成功标准：
1. 触发 `voice_start` / `voice_stop` 流程。
2. bridge 产生 `clean_prompt`。
3. 至少支持 file 或 clipboard sink。
4. UI 或 WebSocket client 能看到 `prompt_result`。
5. 安全文档或 README 说明 transcript/audio 默认处理策略。
```
