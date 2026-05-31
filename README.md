# Codex Sidekick ESP32

一个放在桌面上的 **Codex 工作状态 + 语音 Prompt 辅助器**。目标硬件是 Waveshare `ESP32-C6-Touch-AMOLED-2.16`：2.16 寸 480×480 触屏、双麦克风、microSD、RTC、IMU、电池/电源管理、音频 Codec、USB-C。

项目目标不是从零写一个完整 AI 语音硬件，而是尽量复用现成开源项目和官方示例：

- 复用 `78/xiaozhi-esp32` 的语音、联网、音频编解码、设备状态、显示框架；该项目近期已经加入 `waveshare-esp32-c6-touch-amoled-2.16` 支持。
- 复用 Waveshare 官方示例中的屏幕、触摸、音频、电源、RTC、TF 卡、IMU 驱动初始化方式。
- 自己主要做三件事：**本机 bridge 状态网关**、**Codex 状态来源适配**、**适合 480×480 屏幕的状态 UI**。

## MVP

第一版只追求“能用、能被 Codex 快速迭代”：

1. 设备启动后显示 Codex 状态卡片：`READY / WORKING / WAITING / ERROR`、任务名、模型名、时间、电量、网络、上下文/用量条。
2. PC/Mac 上跑一个本机 `bridge` 服务，通过 WebSocket 给设备推送状态。
3. Codex 状态来源先支持 mock 和 hooks；受控任务再接 `codex exec --json`。
4. 按键或触屏进入语音输入，录音后由 bridge 做 ASR，生成日常工作 Prompt。
5. Prompt 可以先复制到剪贴板或输出到终端，后续再接入 Codex CLI/IDE/云任务。
6. token/用量余量先做成可替换的 `UsageProvider`，不要把某个网页或临时接口写死；没有可靠来源时必须标注为 `estimated`、`manual` 或 `unknown`。

## 为什么还需要 bridge

`CodexHookProvider` 只是 bridge 的一个状态来源，不是设备通信层。hooks 是 Codex 触发的一次性脚本，适合上报“开始、调用工具、等待批准、结束”等事件；bridge 是长期运行的本机网关，负责：

- 维持 ESP32 的 WebSocket 连接。
- 汇总 WSL Codex、Windows Codex、`codex exec --json`、mock、后续 app-server 等多个来源。
- 做设备配对、局域网暴露控制、日志脱敏。
- 承担 ASR、剪贴板、文件 outbox、Prompt 模板和用量来源。

如果只做一个状态灯，hook 可以直接推设备；但本项目的目标包含语音 Prompt、Windows/WSL 双环境和后续扩展，所以保留 bridge 更直接。

## 仓库结构

```text
.
├── AGENTS.md                         # Codex / coding agent 工作守则
├── 00 - 项目计划.md                   # 立项说明、范围、里程碑、风险
├── 01 - 路线图.md                     # 阶段路线
├── 02 - 任务清单.md                   # 可直接拆成 GitHub Issues 的任务清单
├── docs/
│   ├── 00 - 架构设计.md              # 总体架构
│   ├── 01 - 状态协议.md              # 设备与 bridge 的 WebSocket 协议草案
│   ├── 02 - Codex 集成设计.md        # Codex 状态/用量接入设计
│   ├── 03 - 安全说明.md              # 密钥、局域网、日志安全约束
│   ├── 04 - 硬件说明.md              # 硬件资源与待验证项
│   ├── 05 - 编译运行指南.md          # 平台编译指导草案
│   ├── 06 - UI 设计.md               # 480×480 状态屏 UI 草案
│   ├── 07 - 语音 Prompt 工作流.md
│   └── 08 - 资料来源.md
├── prompts/                         # 直接喂给 Codex 的分步任务 Prompt
│   ├── 00 - 计划模板.md
│   ├── 01 - 验证上游固件基线.md
│   ├── 02 - 实现 bridge MVP.md
│   ├── 03 - 接入 Codex hooks.md
│   ├── 04 - 实现固件状态 UI MVP.md
│   ├── 05 - 实现语音 Prompt MVP.md
│   └── 06 - 审查和交接.md
├── firmware/                        # 固件工作区占位，后续可 fork/submodule xiaozhi
├── bridge/                          # PC/Mac 本机桥接服务占位
├── tools/                           # 辅助脚本占位
└── assets/reference/                # 本次对话中的设备和 UI 参考图
```

## 下一次 Codex 会话快速开始

```bash
# 1. 解压本项目后进入目录
cd codex_sidekick_esp32

# 2. 初始化 Git
git init
git add .
git commit -m "docs: initialize codex sidekick project"

# 3. 下一步进入 Phase 1，上游固件基线验证；先让 Codex 出计划，不要直接开写
codex "Read README.md, 00 - 项目计划.md, 01 - 路线图.md, 02 - 任务清单.md, AGENTS.md, docs/04 - 硬件说明.md, docs/05 - 编译运行指南.md, and prompts/01 - 验证上游固件基线.md. Produce an implementation plan first. Do not modify files yet."
```

## 当前实现倾向

优先路径：**fork 或引用 xiaozhi-esp32 -> 先跑通该板子的官方 board target -> 做本机 bridge mock -> 接 Codex hooks -> 替换/叠加 UI 和本地 bridge 协议 -> 再接语音 Prompt。**

不要一开始就重写音频采集、Opus、ASR/TTS、屏幕驱动、触摸驱动、电源管理。这个项目的价值在于把现有东西拼起来，做成一个好用的 Codex 工作流硬件入口。
