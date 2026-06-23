---
name: unified-notifications-ops
description: 在 GitHub、Linear、桌面告警、钩子和已连接的通信界面之间，将通知作为一个 ECC 原生工作流来统一运营。当真正的问题是告警路由、去重、升级或收件箱泛滥时使用本 skill。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# 统一通知运营 (Unified Notifications Ops)

当真正的问题不是缺少一条通知时使用本 skill。真正的问题是碎片化的通知系统 (notification system)。

目标是将零散的事件整合为一个操作界面，具备：
- 清晰的严重程度 (severity)
- 清晰的归属 (ownership)
- 清晰的路由 (routing)
- 清晰的后续行动 (follow-up action)

## 何时使用 (When to Use)

- 用户希望在 GitHub、Linear、本地钩子 (hooks)、桌面告警、聊天或邮件之间建立统一的通知通道
- CI 失败、审查请求、议题更新和运维事件分散在互不关联的地方
- 当前配置制造的是噪音而非行动
- 用户希望将重叠的通知分支或积压提案合并到一条 ECC 原生通道中
- 工作区已有钩子、MCP 或已连接的工具，但没有一致的通知策略

## 优先界面 (Preferred Surface)

从已有的内容出发：
- GitHub 议题、PR、审查、评论和 CI
- Linear 议题/项目变更
- 本地钩子事件和会话生命周期信号 (session lifecycle signal)
- 桌面通知原语
- 已连接的邮件/聊天界面（当它们实际存在时）

优先使用 ECC 原生编排，而不是让用户采用一个独立的通知产品。

## 不可协商规则 (Non-Negotiable Rules)

- 绝不暴露令牌 (tokens)、密钥 (secrets)、Webhook 密钥或内部标识符
- 将以下要素分离：
  - 事件源 (event source)
  - 严重程度 (severity)
  - 路由渠道 (routing channel)
  - 操作者行动 (operator action)
- 当中断成本不明确时，默认优先使用摘要 (digest-first)
- 不要将每个事件广播到所有渠道
- 如果真正的解决方案是更好的议题分类 (triage)、钩子策略或项目流程，请明确说明

## 事件管道 (Event Pipeline)

将通道视为：

1. **捕获 (Capture)** 事件
2. **分类 (Classify)** 紧急程度和负责人
3. **路由 (Route)** 到正确的渠道
4. **折叠 (Collapse)** 重复和低价值的噪音
5. **附加 (Attach)** 下一个操作者行动

目标是更少但更好的通知。

## 默认严重程度模型 (Default Severity Model)

| 等级 | 示例 | 默认处理 |
| --- | --- | --- |
| 严重 (Critical) | 默认分支 CI 损坏、安全问题、发布受阻、部署失败 | 立即中断 |
| 高 (High) | 审查请求、失败的 PR、阻塞负责人的交接 | 当日告警 |
| 中 (Medium) | 议题状态变更、重要评论、积压变动 | 摘要或队列 |
| 低 (Low) | 重复成功、常规噪音、冗余生命周期标记 | 抑制或折叠 |

如果工作区没有严重程度模型，在提出自动化方案之前先构建一个。

## 工作流 (Workflow)

### 1. 盘点当前界面 (Inventory the current surface)

列出：
- 事件源
- 当前渠道
- 现有的告警钩子/脚本
- 同一事件的重复路径
- 重要事项未被展示的静默失败情况

指出 ECC 已经掌控了哪些内容。

### 2. 决定什么值得打断 (Decide what deserves interruption)

针对每个事件家族，回答：
- 谁需要知道？
- 他们需要多快知道？
- 这应该打断、批量处理还是仅记录？

使用以下默认值：
- 发布、CI、安全及阻塞负责人的事件：打断
- 中等信号更新：摘要
- 遥测数据和低信号生命周期标记：仅记录

### 3. 在添加渠道前先折叠重复 (Collapse duplicates before adding channels)

查找：
- 同一个 PR 事件出现在 GitHub、Linear 和本地日志中
- 同一失败反复触发钩子通知
- 应该被汇总而非逐条转发的评论或状态变更
- 相互重复且未提供更好行动路径的渠道

优先选择：
- 一条规范的摘要
- 一个负责人
- 一个主要渠道
- 一个后备路径

### 4. 设计 ECC 原生工作流 (Design the ECC-native workflow)

针对每个真实的通知需求，定义：
- **来源 (source)**
- **门控 (gate)**
- **形态 (shape)**：即时告警、摘要、队列或仅仪表盘
- **渠道 (channel)**
- **行动 (action)**

如果 ECC 已有原语，优先使用：
- 用于操作者分类的 skill
- 用于自动发送/执行的钩子
- 用于委派分类的 agent
- 仅在真正缺少桥梁时才使用 MCP/连接器

### 5. 返回一个以行动为导向的设计 (Return an action-biased design)

最终给出：
- 保留什么
- 抑制什么
- 合并什么
- ECC 下一步应封装什么

## 输出格式 (Output Format)

```text
CURRENT SURFACE
- sources
- channels
- duplicates
- gaps

EVENT MODEL
- critical
- high
- medium
- low

ROUTING PLAN
- source -> channel
- why
- operator owner

CONSOLIDATION
- suppress
- merge
- canonical summaries

NEXT ECC MOVE
- skill / hook / agent / MCP
- exact workflow to build next
```

## 推荐规则 (Recommendation Rules)

- 优先选择一条强通道而非多条弱通道
- 中度和低度信号更新优先使用摘要
- 当信号应自动发出时优先使用钩子
- 当工作是分类、路由和以审查为主的决策时，优先使用操作者技能 (operator skill)
- 当根本原因是积压/PR 协调而非告警时，优先使用 `project-flow-ops`
- 当用户首先需要一个来源盘点时，优先使用 `workspace-surface-audit`
- 如果桌面通知已足够，不要发明不必要的外部桥梁

## 好的用例 (Good Use Cases)

- "我们有 GitHub、Linear 和本地钩子告警，但没有统一的操作流程"
- "我们的 CI 失败噪声太大，大家都忽略了"
- "我想要一个跨 Claude、OpenCode 和 Codex 界面的一致通知策略"
- "找出哪些应该打断、哪些应该放进摘要"
- "将重叠的通知 PR 想法合并为一条规范的 ECC 通道"

## 相关技能 (Related Skills)

- `workspace-surface-audit`
- `project-flow-ops`
- `github-ops`
- `knowledge-ops`
- `customer-billing-ops` —— 当通知痛点来自计费/客户运营而非工程时
