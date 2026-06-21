# Git 工作流 (Git Workflow)

## 提交消息格式 (Commit Message Format)
```
<type>: <description>

<可选的正文>
```

类型：feat, fix, refactor, docs, test, chore, perf, ci

注意：是否禁用署名（attribution）取决于各自的 `~/.claude/settings.json` 本地设置。

## Pull Request 工作流 (Pull Request Workflow)

在创建 PR 时：
1. 分析完整的提交历史（不仅仅是最近的提交）
2. 通过 `git diff [base-branch]...HEAD` 确认所有变更
3. 编写全面的 PR 摘要
4. 包含带有 TODO 的测试计划
5. 如果是新分支，使用 `-u` 标志推送

> 在执行 git 操作之前的完整开发流程（计划、TDD、代码审查）请参考
> [development-workflow.md](./development-workflow.md)。
