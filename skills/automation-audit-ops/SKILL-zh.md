---
name: automation-audit-ops
description: 基于证据的 ECC 自动化清单与重叠审计工作流。当用户想知道哪些任务（jobs）、钩子（hooks）、连接器（connectors）、MCP 服务器或包装器（wrappers）是活跃的、损坏的、冗余的或缺失的，然后再进行修复时使用。
metadata:
  origin: ECC
translated_from: automation-audit-ops/SKILL.md
translated_at: 2026-06-22
---

# 自动化审计运维

当用户询问有哪些自动化在运行、哪些任务已损坏、哪里存在重叠，或者哪些工具和连接器当前确实在做有用的工作时，使用此技能。

这是一个审计优先的操作型技能。任务是在重写任何内容之前，生成一份有证据支持的清单以及一套保留/合并/删除/下一步修复的建议集。

## 技能栈

在相关情况下，将以下 ECC 原生技能引入工作流：

- `workspace-surface-audit` — 用于连接器、MCP、钩子和应用的清单盘点
- `knowledge-ops` — 当审计需要将仓库实时真相与持久上下文进行核对时
- `github-ops` — 当答案依赖于 CI、定时工作流、议题或 PR 自动化时
- `ecc-tools-cost-audit` — 当真正的问题是 webhook 扇出、排队任务或兄弟应用仓库中的计费消耗时
- `research-ops` — 当需要将本地清单与当前平台支持或公开文档进行对比时
- `verification-loop` — 用于证明修复后的状态，而非依赖假设的恢复

## 何时使用

- 用户询问"我有哪些自动化"、"什么在运行"、"什么坏了"或"哪里存在重叠"
- 任务涉及 cron 任务、GitHub Actions、本地钩子、MCP 服务器、连接器、包装器或应用集成
- 用户想知道哪些内容是从其他代理系统迁移过来的，以及哪些内容仍需在 ECC 内部重建
- 工作空间中积累了多种实现同一功能的方式，用户希望有一条规范的路径

## 防护准则

- 除非用户明确要求修复，否则以只读方式开始
- 区分：
  - 已配置（configured）
  - 已认证（authenticated）
  - 最近已验证（recently verified）
  - 过期或损坏（stale or broken）
  - 完全缺失（missing entirely）
- 不要仅仅因为某个技能或配置引用了某工具，就声称该工具正在运行
- 在证据表生成之前，不要合并或删除重叠的模块

## 工作流

### 1. 盘点真实面

在理论分析之前，先读取当前的活跃面：

- 仓库钩子和本地钩子脚本
- GitHub Actions 和定时工作流
- MCP 配置和已启用的服务器
- 基于连接器或应用的集成
- 包装器脚本和仓库特定的自动化入口

按面分组：

- 本地运行时
- 仓库 CI / 自动化
- 连接的外部系统
- 消息 / 通知
- 计费 / 客户运营
- 研究 / 监控

### 2. 按活跃状态分类每个项目

对每个发现的自动化项目，标记：

- 已配置
- 已认证
- 最近已验证
- 过期或损坏
- 缺失

然后对问题类型进行分类：

- 活跃故障（active breakage）
- 认证中断（auth outage）
- 状态过期（stale status）
- 重叠或冗余（overlap or redundancy）
- 功能缺失（missing capability）

### 3. 追溯证明路径

为每个重要声明提供具体来源：

- 文件路径
- 工作流运行
- 钩子日志
- 配置条目
- 最近的命令输出
- 确切的失败特征

如果当前状态不明确，应直接说明，而不是假装审计已完成。

### 4. 以保留/合并/删除/下一步修复结束

对每个重叠或可疑的模块，返回一个决策：

- 保留（keep）
- 合并（merge）
- 删除（cut）
- 下一步修复（fix next）

其价值在于将杂乱的自动化收敛为一条规范的 ECC 路径，而非保留每一条历史路径。

## 输出格式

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

## 常见陷阱

- 当可以直接读取实时清单时，不要凭记忆回答
- 不要将"配置中存在"等同于"正常运行"
- 在指出损坏的高信号路径之前，不要修复低价值的冗余
- 如果用户首先要求的是盘点，不要将任务范围扩大到仓库重写

## 验证

- 重要声明需引用实时证明路径
- 每个发现的自动化项目都标有清晰的活跃状态类别
- 最终建议需区分保留/合并/删除/下一步修复
