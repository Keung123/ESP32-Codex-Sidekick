# 语音 Prompt 工作流

## 目标

把设备作为日常 coding prompt 的快速语音输入面板。

## MVP 流程

1. 用户按 `KEY` 或点击大号麦克风按钮。
2. 设备进入 `listening` 状态并录音。
3. 设备向 bridge 发送音频，或触发现有 xiaozhi voice path。
4. bridge 把语音转写为文本。
5. bridge 应用 prompt template。
6. Prompt 发送到 sink：clipboard、file、terminal 或 Codex CLI。
7. 设备显示结果摘要，然后回到 `ready`。

## 按键映射草案

| Action | Behavior |
|---|---|
| KEY short press | Start/stop voice capture |
| KEY long press | Cancel current recording or clear status |
| `+/KEY` short | Scroll/next or raise volume, depending upstream behavior |
| `BOOT/-` short | Scroll/previous or lower volume, depending upstream behavior |
| Touch mic button | Start voice capture |
| Touch status card | Show details / last transcript |

不要在未验证前把 BOOT 当普通运行时按键；它可能影响 flashing/download mode。

## Transcript cleanup 规则

bridge 在发送给 Codex 前清理 transcript：

- 删除口头 filler words 和重复开头。
- 保留 code identifiers、file names、branch names、error messages。
- 低置信度时请求确认。
- 默认中文 Prompt 风格，但保留英文代码术语。
- 不默认写入完整 transcript 日志。

## Prompt 输出格式

### Simple task prompt

```text
任务：{{clean_text}}
请先给计划，再实现。实现后运行相关测试并总结。
```

### Debug prompt

```text
我遇到一个问题：{{clean_text}}
请按“现象 -> 可能原因 -> 最小排查步骤 -> 修复方案 -> 验证命令”回答。
```

### Documentation prompt

```text
请把下面的想法整理成可放进 docs/ 的项目文档，文件名按 docs/ 编号中文命名，内容用中文：{{clean_text}}
```

## 后续扩展

- Wake word。
- Push-to-talk with waveform。
- Prompt history on microSD。
- Quick template chooser on touch screen。
- Send prompt to a running Codex thread。
- 根据当前 `CodexHookProvider` 状态自动选择模板，例如 review、debug、continue task。
