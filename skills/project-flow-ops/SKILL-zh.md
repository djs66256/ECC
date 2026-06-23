---
name: project-flow-ops
description: 通过在 GitHub 和 Linear 之间对议题（Issues）和拉取请求（Pull Requests）进行分类、关联活跃工作，并保持 GitHub 面向公众而 Linear 作为内部执行层，来协调跨平台的执行流程。当用户需要积压任务控制、PR 分类或 GitHub 到 Linear 的协调时使用。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# 项目流操作 (Project Flow Ops)

本技能将分散的 GitHub 议题（Issues）、拉取请求（Pull Requests, PRs）和 Linear 任务整合为一个统一的执行流程。

当问题出在协调层面而非编码层面时使用。

## 何时使用 (When to Use)

- 对开放的 PR 或议题积压（backlog）进行分类
- 决定哪些内容应归入 Linear，哪些应仅保留在 GitHub
- 将活跃的 GitHub 工作关联到内部执行通道
- 将 PR 分类为合并、移植/重建、关闭或暂存
- 审查是否因评审意见、CI（持续集成，Continuous Integration）失败或过时议题阻塞了执行

## 运营模式 (Operating Model)

- **GitHub** 是面向公众和社区的事实来源
- **Linear** 是活跃计划工作的内部执行事实来源
- 并非每个 GitHub 议题都需要创建 Linear 议题
- 仅在以下情况下创建或更新 Linear：
  - 工作处于活跃状态
  - 已委托分配
  - 已排入计划
  - 跨职能协作
  - 足够重要需要内部跟踪

## 核心工作流 (Core Workflow)

### 1. 首先读取公开信息

收集：

- GitHub 议题或 PR 状态
- 作者和分支状态
- 评审意见
- CI 状态
- 关联的议题

### 2. 对工作进行分类

每个项目最终应归入以下状态之一：

| 状态 | 含义 |
|-------|---------|
| 合并 (Merge) | 自包含、符合策略、已就绪 |
| 移植/重建 (Port/Rebuild) | 有用的想法，但应在 ECC 内部手动重新落地 |
| 关闭 (Close) | 方向错误、过时、不安全或重复 |
| 暂存 (Park) | 可能有用，但当前未排入计划 |

### 3. 判断是否有必要使用 Linear

仅在以下情况下创建或更新 Linear：

- 执行正在积极规划中
- 涉及多个仓库或工作流
- 工作需要内部负责人或排序
- 议题是更大项目通道的一部分

不要机械地镜像所有内容。

### 4. 保持两个系统一致

当工作处于活跃状态时：

- GitHub 议题/PR 应公开说明当前进展
- Linear 应在内部跟踪负责人、优先级和执行通道

当工作完成发布或被拒绝时：

- 将公开的解决方案发布回 GitHub
- 相应地标记 Linear 任务

## 审查规则 (Review Rules)

- 切勿仅凭标题、摘要或信任来合并；请使用完整差异（diff）
- 外部来源的功能在有价值但不自包含时，应在 ECC 内部重建
- CI 红色意味着需要进行分类并执行修复或阻止操作；不要假装其已可合并
- 如果真正的阻碍是产品方向，就如实说明，而不是躲在工具后面

## 输出格式 (Output Format)

返回：

```text
PUBLIC STATUS
- issue / PR state
- CI / review state

CLASSIFICATION
- merge / port-rebuild / close / park
- one-paragraph rationale

LINEAR ACTION
- create / update / no Linear item needed
- project / lane if applicable

NEXT OPERATOR ACTION
- exact next move
```

## 适用场景 (Good Use Cases)

- "审计开放的 PR 积压任务，告诉我哪些应合并、哪些应重建"
- "将 GitHub 议题映射到我们的 ECC 1.x 和 ECC 2.0 项目通道中"
- "检查这是否需要创建 Linear 议题，还是应仅保留在 GitHub"
