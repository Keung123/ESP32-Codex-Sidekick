# Bridge 工作区

bridge 运行在开发者 PC/Mac 上，连接 ESP32 设备、Codex、ASR、剪贴板和用量数据。

## 第一版建议实现

语言：Python。

初始功能：

- WebSocket server at `/device`。
- Mock status generator。
- Device pairing token。
- `codex login status` readiness check。
- `CodexHookProvider` collector endpoint，用于接收 WSL/Windows Codex hooks。
- `UsageProvider` interface with a mock implementation。
- `PromptSink` interface with terminal/file/clipboard sinks。

## 建议命令形态

```bash
python -m bridge --config bridge.local.toml --mock
```

## 建议模块结构

```text
bridge/
  app.py
  config.py
  websocket_server.py
  hook_collector.py
  providers/
    codex_hooks.py
    codex_cli.py
    usage_mock.py
    speech_mock.py
  sinks/
    clipboard.py
    file.py
  tests/
```

## 不要提交

- `bridge.local.toml`
- `.env`
- tokens
- raw audio
- private prompt history
