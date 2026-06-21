---
name: automation-audit-ops
description: 适用于 ECC 的基于证据的自动化清单与重叠审计工作流。当用户想知道哪些 job、hook、connector、MCP server 或 wrapper 处于活跃、损坏、冗余或缺失状态时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 自动化审计操作 (Automation Audit Operations)

当用户询问哪些自动化处于活跃状态、哪些 job 已损坏、哪里存在重叠、或者哪些工具和 connector 实际在做有用工作时使用。

这是一个以审计为先的操作员技能。任务是在重写任何内容之前，生成一份有证据支持的清单以及保留/合并/裁切/下一步修复的推荐方案。

## 技能栈 (Skill Stack)

在相关时将以下 ECC 特定技能纳入工作流：

- `workspace-surface-audit` —— 用于 connector、MCP、hook 和应用清单
- `knowledge-ops` —— 当审计需要将实时真相与持久上下文协调时
- `github-ops` —— 当答案依赖于 CI、计划工作流、issue 或 PR 自动化时
- `ecc-tools-cost-audit` —— 当实际问题涉及 Webhook 扇出、队列 job 或兄弟应用仓库的账单消耗时
- `research-ops` —— 当需要将本地清单与当前平台支持或公开文档进行比较时
- `verification-loop` —— 用于证明修复后的状态，而非依赖假设性的恢复

## 使用时机 (When to Use)

- 用户询问"有哪些自动化"、"哪些是活跃的"、"哪些已损坏"、"哪些有重叠"
- 任务涉及 crond job、GitHub Actions、本地 hook、MCP server、connector、wrapper 或应用集成
- 用户想知道从其他 agent 系统移植了什么，以及 ECC 内还有哪些需要重建
- 工作区积累了多种做同一件事的方式，用户希望统一为一条规范通道

## 防护准则 (Guardrails)

- 除非用户明确要求修改，否则以只读模式开始
- 分离以下状态：
  - 已配置 (Configured)
  - 已验证 (Authenticated)
  - 最近已验证 (Recently Verified)
  - 陈旧或损坏 (Stale or Broken)
  - 完全缺失 (Completely Missing)
- 不要仅因为某个技能或配置被引用就声称该工具是活跃的
- 在证据表格存在之前，不要合并或删除重叠的表层

## 工作流 (Workflow)

### 1. 盘点实际表层 (Inventory the Actual Surface)

在理论化之前先读取当前的活跃表层：

- 仓库 hook 和本地 hook 脚本
- GitHub Actions 和计划工作流
- MCP 配置和已启用的 server
- 由 connector 或应用支持的集成
- wrapper 脚本和仓库特定的自动化入口点

按表层分组：

- 本地运行时 (Local Runtime)
- 仓库 CI/自动化 (Repo CI/Automation)
- 已连接的外部系统 (Connected External Systems)
- 消息/通知 (Messaging/Notifications)
- 账单/客户操作 (Billing/Customer Operations)
- 研究/监控 (Research/Monitoring)

### 2. 按活跃状态分类每个项目 (Classify Each Item by Live State)

对于每个发现的自动化项目，标记：

- 已配置 (Configured)
- 已验证 (Authenticated)
- 最近已验证 (Recently Verified)
- 陈旧或损坏 (Stale or Broken)
- 缺失 (Missing)

然后对问题类型进行分类：

- 活跃故障 (Active Breakage)
- 认证失效 (Authentication Stale)
- 陈旧状态 (Stale Status)
- 重叠或冗余 (Overlap or Redundancy)
- 功能缺失 (Missing Capability)

### 3. 追踪证据路径 (Track Evidence Paths)

每个关键声明都要有具体来源支撑：

- 文件路径
- 工作流执行记录
- hook 日志
- 配置条目
- 最近的命令输出
- 精确的故障签名

如果当前状态不明确，请直接说明，不要假装审计已完成。

### 4. 以保留/合并/裁切/下一步修复收尾 (Finish with Keep/Merge/Cut/Fix Next)

对于每个重叠或存疑的表层，返回一个判断：

- keep（保留）
- merge（合并）
- cut（裁切）
- fix next（下一步修复）

价值在于将杂乱的自动化折叠为一条规范的 ECC 通道，而非保留所有历史路径。

## 输出格式 (Output Format)

```text
CURRENT SURFACE
- automation
- source
- live state
- proof

FINDINGS
- active breakage
- overlap
- stale status
- missing capability

RECOMMENDATION
- keep
- merge
- cut
- fix next

NEXT ECC MOVE
- exact skill / hook / workflow / app lane to strengthen
```

## 陷阱 (Pitfalls)

- 当活跃清单可读取时，不要凭记忆作答
- 不要将"配置中存在"视为"正常运行中"
- 在命名损坏的高信号路径之前，不要先修复低价值的冗余
- 如果用户首先要求的是清单，不要将任务扩展到仓库重写

## 验证 (Verification)

- 关键声明需引用活跃证据路径
- 所有被发现的自动化项目均已标注明确的活跃状态分类
- 最终推荐需区分保留/合并/裁切/下一步修复
