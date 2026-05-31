# Prompt 04：实现固件状态 UI MVP

用于 Phase 4。前提是上游固件基线已经验证，且 bridge/mock 协议可用。

```text
请按 AGENTS.md 工作。任务：在已确认可编译的固件路径上实现最小 Codex status UI mock。

请先阅读：
- docs/00 - 架构设计.md
- docs/01 - 状态协议.md
- docs/04 - 硬件说明.md
- docs/05 - 编译运行指南.md
- docs/06 - UI 设计.md
- firmware/README.md

要求：
- 优先复用 xiaozhi/LVGL/板级显示初始化。
- 不重写显示、触摸、音频、PMIC 驱动。
- UI 适配 480×480 方屏。
- 使用 docs/01 - 状态协议.md 中的数据模型，先用 mock snapshot 或 bridge mock。
- 状态至少支持 ready、working、waiting、error。
- 用量条必须显示 confidence；unknown 时不要伪造百分比。
- UI 可中英混合，例如 `工作中 WORKING`。
- 先给计划，再改代码。

成功标准：
1. 编译通过。
2. 屏幕能显示 mock Codex dashboard。
3. bridge/mock 状态变化能在 UI 上反映，或明确记录为什么还只能本地 mock。
4. docs/06 - UI 设计.md 更新真实截图/差异说明。
5. 记录验证命令。
```
