---
description: "Git 工作流：约定式提交、PR 流程"
alwaysApply: true
translated_from: common-git-workflow.md
translated_at: 2026-06-21
---
# Git 工作流

## 提交消息格式
```
<type>: <description>

<optional body>
```

Types: feat、fix、refactor、docs、test、chore、perf、ci

注意：署名功能已通过 ~/.claude/settings.json 全局禁用。

## 拉取请求工作流

创建 PR 时：
1. 分析完整的提交历史（不仅仅是最近一次提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有变更
3. 撰写全面的 PR 摘要
4. 包含带有 TODO 的测试计划
5. 如果是新分支，使用 `-u` 标志推送

> 关于 git 操作前的完整开发流程（规划、TDD、代码审查），
> 请参阅开发工作流规则。
