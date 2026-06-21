# ECC v1.10.0 发布说明

## 定位

ECC v1.10.0 是一个面向面同步 (surface-sync) 与操作者通道 (operator-lane) 的版本。

其目标是在持续交付围绕核心 harness 层发展起来的操作者工作流 (operator workflows) 和媒体工具的同时，让公开仓库、插件元数据、安装路径以及生态系统说明重新反映项目的实际运行状态。

## 变更内容

- 将实时 OSS (Open Source Software, 开源软件) 面同步更新至 **38 个 agents、156 个 skills 和 72 个 commands**。
- 将 Claude 插件、Codex 插件、OpenCode 包元数据以及面向发布的文档更新至 **1.10.0**。
- 刷新仓库顶层指标以匹配实时公开仓库（**140K+ stars**、**21K+ forks**、**170+ contributors**）。
- 扩展了操作者/工作流通道 (operator/workflow lane)，新增：
  - `brand-voice`
  - `social-graph-ranker`
  - `connections-optimizer`
  - `customer-billing-ops`
  - `google-workspace-ops`
  - `project-flow-ops`
  - `workspace-surface-audit`
- 扩展了媒体通道 (media lane)，新增：
  - `manim-video`
  - `remotion-video-creation`
- 新增并稳定了更多框架/领域覆盖，包括 `nestjs-patterns`。

## ECC 2.0 状态

ECC 2.0 **已真实存在，可作为 alpha 版本使用**，但**尚未达到通用可用 (General Availability, GA) 的完整状态**。

目前已存在的部分：

- 主仓库中的 `ecc2/` Rust 控制平面 (control-plane) 代码库
- `cargo build --manifest-path ecc2/Cargo.toml` 构建通过
- `ecc-tui` 目前可用命令：
  - `dashboard`
  - `start`
  - `sessions`
  - `status`
  - `stop`
  - `resume`
  - `daemon`

这意味着：

- 你现在可以体验控制平面 (control-plane) 的界面。
- 你不应该将完整的 ECC 2.0 路线图描述为已完成。
- 当前正确的定位是 **ECC 2.0 alpha / 控制平面预览 (control-plane preview)**，而非 GA。

## 安装指南

当前安装面：

- Claude Code 插件
- npm 上的 `ecc-universal`
- Codex 插件清单
- OpenCode 包/插件面
- AgentShield CLI + npm + GitHub Marketplace action

重要细节：

- Claude 插件仍然受到平台级 `rules` 分发限制的约束。
- 对于希望获得完整 ECC 面的团队，选择性安装 (selective install) / OSS (Open Source Software, 开源软件) 路径仍然是**最可靠**的完整安装方式。

## 推荐升级路径

1. 刷新到最新的插件/安装元数据。
2. 当需要完整的规则覆盖时，优先选择选择性安装 (selective install) / OSS 路径。
3. 使用 AgentShield 进行防护准则 (guardrails) 和仓库扫描。
4. 在开放的 P0/P1 路线图基本完成之前，将 ECC 2.0 视为 alpha 控制平面 (control-plane) 面。
