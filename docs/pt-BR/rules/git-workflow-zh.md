# Git 工作流

## 提交信息格式 (Commit Message Format)
```
<tipo>: <descrição>

<corpo opcional>
```

类型 (Types): feat, fix, refactor, docs, test, chore, perf, ci

注意：署名 (attribution) 已在全局通过 ~/.claude/settings.json 禁用。

## Pull Request 工作流 (Pull Request Workflow)

创建 PR 时：
1. 分析完整的提交历史（不仅仅是最近一次提交）
2. 使用 `git diff [branch-base]...HEAD` 查看所有变更
3. 撰写全面的 PR 摘要
4. 包含带有 TODO 的测试计划
5. 如果是新分支，使用 `-u` 标志进行推送

> 在进行 git 操作之前的完整开发流程（规划、TDD、代码审查），
> 请参阅 [development-workflow.md](./development-workflow.md)。
