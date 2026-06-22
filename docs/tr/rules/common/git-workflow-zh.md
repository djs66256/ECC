# Git 工作流 (Git Is Akisi)

## 提交信息格式 (Commit Mesaj Formati)
```
<type>: <description>

<optional body>
```

类型 (Types): feat, fix, refactor, docs, test, chore, perf, ci

注意 (Not): Attribution 通过 ~/.claude/settings.json 在全局范围内被禁用。

## 拉取请求工作流 (Pull Request Is Akisi)

创建 PR 时 (PR olustururken):
1. 分析完整的提交历史（不仅是最新提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有更改
3. 编写全面的 PR 摘要草稿
4. 添加包含待办事项 (TODO) 的测试计划
5. 如果是新分支，使用 `-u` 选项推送

> 在进行 git 操作之前，请查阅 [development-workflow.md](./development-workflow.md) 了解完整的开发流程（规划、TDD、代码审查）。
