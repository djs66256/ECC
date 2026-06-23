---
name: knowledge-ops
description: 跨多个存储层（本地文件、MCP 内存、向量存储、Git 仓库）的知识库管理、摄取、同步和检索。当用户想要保存、组织、同步、去重或搜索其知识系统时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 知识操作 (Knowledge Operations)

管理一个多层知识系统，用于跨多个存储进行知识的摄取 (ingesting)、组织 (organizing)、同步 (syncing) 和检索 (retrieving)。

优先采用实时工作区模型 (live workspace model)：
- 代码工作驻留在真实的克隆仓库中
- 活动执行上下文驻留在 GitHub、Linear 及仓库本地的工作上下文文件中
- 面向人的更广泛笔记可以放在非仓库的上下文/归档文件夹中
- 跨机器的持久化内存属于知识库，而非影子仓库工作区

## 何时激活 (When to Activate)

- 用户想要将信息保存到其知识库
- 将文档、对话或数据摄取到结构化存储中
- 跨系统（本地文件、MCP 内存、Supabase、Git 仓库）同步知识
- 对已有知识进行去重或组织整理
- 用户说"保存到知识库"、"同步知识"、"关于 X 我知道什么"、"摄取这个"、"更新知识库"
- 任何超出简单记忆回忆的知识管理任务

## 知识架构 (Knowledge Architecture)

### 第 1 层：活动执行真相 (Active execution truth)
- **来源：** GitHub issues、PRs、讨论、发布说明、Linear issues/项目/文档
- **用途：** 工作的当前操作状态
- **规则：** 如果某内容影响活跃的工程计划、路线图、发布或部署，优先将其放在此处

### 第 2 层：Claude Code 内存（快速访问）
- **路径：** `~/.claude/projects/*/memory/`
- **格式：** 带前置元数据 (frontmatter) 的 Markdown 文件
- **类型：** 用户偏好、反馈、项目上下文、参考资料
- **用途：** 跨对话持久化的快速访问上下文
- **在会话启动时自动加载**

### 第 3 层：MCP 内存服务器（结构化知识图谱）
- **访问方式：** MCP 内存工具（create_entities、create_relations、add_observations、search_nodes）
- **用途：** 对所有已存储记忆进行语义搜索 (semantic search) 和关系映射 (relationship mapping)
- **跨会话持久化，具备可查询的图谱结构**

### 第 4 层：知识库仓库 / 持久化文档存储
- **用途：** 精心整理的持久化笔记、会话导出、综合研究成果、操作者记忆、长篇文档
- **规则：** 当内容不属于仓库自有代码时，这是首选的跨机器上下文持久化存储

### 第 5 层：外部数据存储（Supabase、PostgreSQL 等）
- **用途：** 结构化数据、大型文档存储、全文搜索
- **适用场景：** 对于内存文件来说过大的文档、需要 SQL 查询的数据

### 第 6 层：本地上下文/归档文件夹
- **用途：** 面向人的笔记、已归档的行动计划、本地媒体组织、临时非代码文档
- **规则：** 可用于信息存储，但不可作为影子代码工作区
- **禁止用途：** 活跃的代码变更或应保存在上游的仓库事实

## 摄取工作流 (Ingestion Workflow)

当需要捕获新知识时：

### 1. 分类 (Classify)
它是什么类型的知识？
- 业务决策 -> 内存文件（项目类型）+ MCP 内存
- 活跃的路线图 / 发布 / 实施状态 -> 优先放在 GitHub + Linear
- 个人偏好 -> 内存文件（用户/反馈类型）
- 参考资料 -> 内存文件（参考类型）+ MCP 内存
- 大型文档 -> 外部数据存储 + 内存中的摘要
- 对话/会话 -> 知识库仓库 + 内存中的简短摘要

### 2. 去重 (Deduplicate)
检查该知识是否已存在：
- 搜索内存文件中已有的条目
- 使用相关术语查询 MCP 内存
- 检查信息是否已存在于 GitHub 或 Linear 中，再创建新的本地笔记
- 不要创建重复项。改为更新已有条目。

### 3. 存储 (Store)
写入适当的层：
- 始终更新 Claude Code 内存以便快速访问
- 使用 MCP 内存实现语义可搜索性和关系映射
- 当信息改变活跃的项目真相时，优先更新 GitHub / Linear
- 提交到知识库仓库以持久化存储长篇内容

### 4. 索引 (Index)
更新所有相关的索引或摘要文件。

## 同步操作 (Sync Operations)

### 对话同步 (Conversation Sync)
定期将会话历史同步到知识库：
- 来源：Claude 会话文件、Codex 会话、其他代理会话
- 目标：知识库仓库
- 生成会话索引以便快速浏览
- 提交并推送

### 工作区状态同步 (Workspace State Sync)
将重要的工作区配置和脚本镜像到知识库：
- 生成目录映射
- 提交前对敏感配置进行脱敏处理
- 追踪随时间的变化
- 不要将知识库或归档文件夹视为实时代码工作区

### GitHub / Linear 同步
当信息影响活跃执行时：
- 更新相关的 GitHub issue、PR、讨论、发布说明或路线图主题
- 当工作需要持久的规划上下文时，将支持文档附加到 Linear
- 仅在此后仍能增加价值时才镜像本地笔记

### 跨源知识同步 (Cross-Source Knowledge Sync)
将来自多个来源的知识汇集到一处：
- Claude/ChatGPT/Grok 对话导出
- 浏览器书签
- GitHub 活动事件
- 编写状态摘要，提交并推送

## 内存模式 (Memory Patterns)

```
# Short-term: current session context
Use TodoWrite for in-session task tracking

# Medium-term: project memory files
Write to ~/.claude/projects/*/memory/ for cross-session recall

# Long-term: GitHub / Linear / KB
Put active execution truth in GitHub + Linear
Put durable synthesized context in the knowledge base repo

# Semantic layer: MCP knowledge graph
Use mcp__memory__create_entities for permanent structured data
Use mcp__memory__create_relations for relationship mapping
Use mcp__memory__add_observations for new facts about known entities
Use mcp__memory__search_nodes to find existing knowledge
```

## 最佳实践 (Best Practices)

- 保持内存文件简洁。归档旧数据，而非让文件无限制增长。
- 在所有知识文件上使用前置元数据 (YAML) 标记元信息。
- 存储前先进行去重。先搜索，再创建或更新。
- 每个事实集优先采用一个权威存放位置。避免同一计划在本地笔记、仓库文件和追踪器文档中出现并行副本。
- 在提交到 Git 前对敏感信息（API 密钥、密码）进行脱敏处理。
- 对知识文件使用一致的命名约定（lowercase-kebab-case）。
- 为条目添加主题/分类标签以便于检索。

## 质量门禁 (Quality Gate)

在完成任何知识操作之前：
- 未创建重复条目
- 任何由 Git 追踪的文件中的敏感数据已被脱敏
- 索引和摘要已更新
- 为数据类型选择了合适的存储层
- 在相关位置添加了交叉引用
