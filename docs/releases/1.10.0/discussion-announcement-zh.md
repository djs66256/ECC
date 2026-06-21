# ECC v1.10.0 已发布

ECC 刚刚突破了 **140K Star**，而公开的发布信息与实际仓库已严重脱节。

因此 v1.10.0 是一次硬同步发布（hard sync release）：

- **38 个 agents（代理）**
- **156 个 skills（技能）**
- **72 个 commands（命令）**
- 修正了 plugin/install 元数据
- 顶层文档和发布信息已重新对齐

此版本还整合了围绕核心 harness（编排系统）不断发展的 operator/media 通道：

- `brand-voice`
- `social-graph-ranker`
- `connections-optimizer`
- `customer-billing-ops`
- `google-workspace-ops`
- `project-flow-ops`
- `workspace-surface-audit`
- `manim-video`
- `remotion-video-creation`

在 2.0 方面：

ECC 2.0 现在作为 alpha 控制平面（control-plane），在仓库内的 `ecc2/` 目录下**已真实可用**。

它目前已可构建，并提供了以下功能：

- `dashboard`（仪表盘）
- `start`（启动）
- `sessions`（会话）
- `status`（状态）
- `stop`（停止）
- `resume`（恢复）
- `daemon`（守护进程）

这**并不**意味着完整的 ECC 2.0 路线图已完成。

而是意味着控制平面（control-plane）alpha 版本已到、可用，并且正从"仅是一个愿景"的阶段向前推进。

目前最诚实的简短定位：

- ECC 1.x 是经过实战检验的 harness/workflow 层，目前已广泛分发
- ECC 2.0 是在其之上发展的 alpha 控制平面（control-plane）

如果你一直在等待：

- 更清晰的安装界面
- 更强的跨 harness 对等性
- 不仅仅是编码原语，还有 operator 工作流
- 一个真正的控制平面方向，而非零散的笔记

那么这个版本就是让仓库重新变得连贯一致的发布。
