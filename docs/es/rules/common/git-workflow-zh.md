---
translated_from: git-workflow.md
translated_at: 2026-06-21
---

# Git 工作流 (Flujo de Trabajo con Git)

## 提交消息格式 (Formato de Mensajes de Commit)

```
<tipo>: <descripción>

<cuerpo opcional>
```

类型：feat, fix, refactor, docs, test, chore, perf, ci

注意：署名已通过 `~/.claude/settings.json` 全局禁用。

## Pull Request 工作流 (Flujo de Trabajo de Pull Request)

创建 PR 时：
1. 分析完整的提交历史（不仅仅是最后一次提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有变更
3. 撰写完整的 PR 摘要
4. 包含带有 TODO 的测试计划
5. 如果是新分支，使用 `-u` 标志进行推送

> 关于 git 操作前的完整开发流程（规划、TDD、代码审查），
> 请参阅 [development-workflow.md](./development-workflow.md)。
