# X Thread 草稿 — ECC v1.10.0

ECC 突破了 140K 星标，但对外展示的表面已与实际仓库严重脱节。

因此 v1.10.0 是一个同步版本。

38 个 agent
156 个 skill
72 个 command

插件元数据已修复
安装表面已纠正
文档与发布说明已与实时仓库重新对齐

同时还发布了从实际使用中生长出来的 operator / media 通道：

- brand-voice
- social-graph-ranker
- connections-optimizer
- customer-billing-ops
- google-workspace-ops
- project-flow-ops
- workspace-surface-audit
- manim-video
- remotion-video-creation

而最重要的是：

ECC 2.0 不再只是路线图上的空谈。

`ecc2/` 控制平面 (control-plane) alpha 版已进入仓库，今日即可构建，并已暴露以下功能：

- dashboard
- start
- sessions
- status
- stop
- resume
- daemon

尚未称之为 GA 版本。

如实称之为：

一个真正的 alpha 控制平面，构建在我们一直公开搭建的 harness/workflow 层之上。
