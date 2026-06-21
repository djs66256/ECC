---
translated_from: GEMINI.md
translated_at: 2026-06-21
---

# Gemini CLI 的 ECC

本文件为安装 Gemini 目标的仓库提供 Gemini CLI (Gemini Command Line Interface) 所需的基础 ECC 工作流、审查标准和安全检查。

## 概述

Everything Claude Code（ECC，全功能 Claude 代码系统）是一个跨工具链的编码系统，包含 36 个专用代理 (agents)、142 个技能 (skills) 和 68 个命令 (commands)。

当前对 Gemini 的支持主要集中在通过 `.gemini/GEMINI.md` 提供强大的项目级指令层，以及安装程序提供的共享 MCP 目录和包管理器设置资源。

## 核心工作流

1. 在编辑大型功能之前先进行规划。
2. 对于 bug 修复和新功能，优先采用测试先行的变更方式。
3. 在发布之前进行安全审查。
4. 保持变更自包含、可读且易于回滚。

## 编码规范

- 优先使用不可变更新 (immutable updates)，而非原地修改 (in-place mutation)。
- 保持函数短小精悍，文件聚焦单一职责。
- 在边界处验证用户输入。
- 绝不硬编码机密信息。
- 失败时大声报错并附带清晰的错误信息，而非静默吞掉问题。

## 安全检查清单

在每次提交之前：

- 不包含硬编码的 API 密钥、密码或令牌
- 所有外部输入均已验证
- 数据库写入使用参数化查询
- 在适用情况下对 HTML 输出进行净化
- 对敏感路径检查授权/认证 (Authz/Authn)
- 错误信息中已清除敏感内部信息

## 交付标准

- 使用常规提交 (conventional commits) 格式：`feat`、`fix`、`refactor`、`docs`、`test`、`chore`、`perf`、`ci`
- 在发布前对涉及的部分运行有针对性的验证
- 优先使用自包含的本地实现，而非新增第三方运行时依赖

## 可复用的 ECC 领域

- `AGENTS.md` — 仓库级操作规则
- `skills/` — 深度工作流指导
- `commands/` — 值得适配为提示/宏的斜杠命令模式
- `mcp-configs/` — 共享连接器基线
