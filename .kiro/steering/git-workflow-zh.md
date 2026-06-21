---
inclusion: auto
description: 遵循约定式提交和拉取请求流程的 Git 工作流指南
translated_from: git-workflow.md
translated_at: 2026-06-21
---

# Git 工作流 (Git Workflow)

## 提交消息格式
```
<type>: <description>

<optional body>
```

类型：feat、fix、refactor、docs、test、chore、perf、ci

注意：作者归属已在全局配置中通过 `~/.claude/settings.json` 禁用。

## 拉取请求工作流

创建 PR 时：
1. 分析完整的提交历史（而不仅仅是最近一次提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有变更
3. 撰写全面的 PR 摘要
4. 包含带有待办事项的测试计划
5. 如果是新分支，使用 `-u` 标志推送

> 有关 Git 操作之前的完整开发流程（规划、TDD、代码审查），
> 请参阅开发工作流规则。
