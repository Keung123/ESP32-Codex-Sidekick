# AGENTS.md

本文件给 Codex 和其他 coding agent 使用，说明在本仓库工作的规则。

## 工作语言

本项目强调中文可读性。除非有明确技术原因，面向人的说明都应使用中文。

- 顶层目录名、代码文件名、配置文件名保持英文，例如 `bridge/`、`firmware/`、`.gitignore`。
- 顶层规划文档可以使用编号中文文件名，例如 `00 - 项目计划.md`。
- `docs/` 下的用户可读文档可以使用编号中文文件名，例如 `docs/00 - 架构设计.md`。
- `prompts/` 下的 Prompt 文件可以使用编号中文文件名，例如 `prompts/01 - 验证上游固件基线.md`。
- 文档正文、任务清单、Prompt、handoff、PR/Issue 模板默认写中文。
- API 名、协议字段、enum 值、class/function/变量名、配置 key、命令行参数保持英文。
- 代码注释默认写中文，只有解释公共 API、第三方接口、协议字段或需要贴近 upstream 语境时才优先英文。
- UI 文案优先中文；在 480×480 屏幕上为了识别状态，可以中英混合，例如 `工作中 WORKING`。
- 不要为了“显得专业”把中文文档改回英文。英文只用于必要术语、命令、字段和外部项目名称。

## 项目意图

本项目要把 Waveshare `ESP32-C6-Touch-AMOLED-2.16` 开发板做成桌面 **Codex 状态和语音 Prompt 小助手**。

项目原则：**优先复用现有代码，只在能产生项目特定价值的地方写自定义代码。**

优先复用：

1. `78/xiaozhi-esp32`：语音固件结构、音频、WebSocket/MQTT、显示、电源管理和目标板支持。
2. Waveshare 官方示例：屏幕、触摸、音频、PMIC、RTC、IMU、TF card 和 factory firmware 行为。
3. 本机 `bridge` 服务：负责 Codex、ASR、剪贴板和用量 provider 集成。

避免：

- 从零重写 audio capture、OPUS、ASR/TTS、screen driver、touch driver 或 PMIC support。
- 把 OpenAI/Codex/API key 或 OAuth token 写入 ESP32 固件。
- 在固件里硬编码不稳定的 Codex web endpoint。
- 未先给出计划就做大规模代码改动。

## 修改代码前

1. 阅读 `README.md`、`00 - 项目计划.md`、`01 - 路线图.md`、`02 - 任务清单.md`。
2. 固件相关任务还要阅读 `docs/04 - 硬件说明.md`、`docs/05 - 编译运行指南.md`、`docs/01 - 状态协议.md`。
3. Codex 集成相关任务还要阅读 `docs/02 - Codex 集成设计.md` 和 `docs/03 - 安全说明.md`。
4. 先输出简短实现计划，包含假设、要编辑的文件、验证命令和回滚方式。
5. 修改前检查 `git status`。不要覆盖用户已有改动。

## 仓库结构约定

- `firmware/`：固件集成说明或自定义固件 wrapper。后续可引入上游 submodule 或 fork，但未确认策略前不要 vendor 大型第三方源码树。
- `bridge/`：PC/Mac 本机 bridge 服务。
- `docs/`：长期保留的架构、编译、安全、协议和用量文档。
- `prompts/`：复制给 Codex 执行阶段任务的编号中文 Prompt。
- `assets/reference/`：参考图片，只做硬件/视觉参考；未明确迁移前不要当运行时资源。

## 实现优先级

### Firmware

- 先验证 upstream xiaozhi 是否支持 `waveshare-esp32-c6-touch-amoled-2.16`。
- 设备端逻辑保持小：status model、UI render、input events、audio event handoff、WebSocket transport。
- 使用 `docs/01 - 状态协议.md` 中定义的稳定 JSON protocol。
- 如果可用，优先使用 LVGL/xiaozhi 现有 UI 抽象。
- 接真实 Codex bridge 前，先做 mock/demo mode。

### Bridge

- 从本机 WebSocket server + mock status source 开始。
- Codex 用量和状态都放在接口后面：`TaskStatusProvider`、`UsageProvider`、`PromptSink`、`SpeechProvider`。
- `CodexHookProvider` 只是一个 `TaskStatusProvider`，不是 bridge 的替代品。
- 支持用户的实际工作方式：主要在 Windows 下用 WSL Codex，偶尔用 Windows native Codex。
- 密钥只放本地配置或环境变量，绝不发送给设备。
- 默认绑定 `127.0.0.1`；只有显式配置后才暴露 LAN，并要求 pairing token。

### Codex 集成

- 优先使用官方、文档化的 Codex CLI 行为。
- Codex hooks 可用于 session/tool/approval/stop 状态事件，但 hook 脚本只能把事件上报给 bridge。
- 可以用 `codex login status` 做认证状态检查。
- 可以用 `codex exec --json` 做 bridge 主动发起的受控任务。
- 精确 “remaining token” 在稳定来源确认前是可选能力。UI 必须标注用量置信度：`precise`、`estimated`、`manual`、`unknown`。

### Voice Prompt

- 初始目标是录音/转写文本，并放到有用的位置，例如 clipboard、terminal output、Codex prompt file 或 CLI invocation。
- 不要一开始做完整对话助手。
- Prompt template 放在 bridge config 或文档里，不要硬编码进固件。

## 验证命令

按修改内容选择验证命令。如果 exact command 尚不明确，记录尝试过的命令和结果。

固件示例：

```bash
idf.py --version
idf.py set-target esp32c6
idf.py menuconfig
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

Bridge 示例：

```bash
python -m pytest
python -m bridge --mock
```

文档-only 修改：

```bash
git diff --check
```

## 完成标准

任务完成前必须满足：

- 行为变更已经写入相关文档。
- 已运行 build/test 命令，或明确说明无法运行的原因。
- 没有提交密钥。
- 用户可见行为已经说明。
- 对 Codex API、board target 名称、硬件 pin 的假设都标注为已验证或未验证。

## Review 规则

审查代码或 diff 时重点关注：

- 高优先级：任何 secret 泄露、token logging、固件内置凭据。
- 高优先级：设备端直接依赖未文档化 Codex endpoint，除非隔离在 provider 后面且有 fallback。
- 中优先级：本应放在 bridge 的复杂逻辑进入设备端。
- 中优先级：大体积第三方代码 vendoring，但计划中没有解释为何不用 submodule/fork。
- 中优先级：UI 不适配 480×480 方屏。
- 文档问题：面向人的说明无必要使用英文，导致中文读者理解成本变高。
