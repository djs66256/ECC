---
translated_from: git-workflow.md
translated_at: 2026-06-21
---

# Git 工作流

## 提交信息格式

```
<type>: <description>

<optional body>
```

类型: feat, fix, refactor, docs, test, chore, perf, ci

注: Attribution 已在 ~/.claude/settings.json 中全局禁用。

## Pull Request 工作流

创建 PR 时:
1. 分析完整的提交历史（不仅仅是最新的提交）
2. 使用 `git diff [base-branch]...HEAD` 确认所有变更
3. 创建全面的 PR 摘要
4. 包含带有 TODO 的测试计划
5. 新分支需使用 `-u` 标志推送

## 功能实现工作流

1. **首先制定计划**
   - 使用 **planner** agent 创建实现计划
   - 识别依赖项和风险
   - 划分为多个阶段

2. **TDD 方法**
   - 使用 **tdd-guide** agent
   - 先编写测试（RED）
   - 实现以使测试通过（GREEN）
   - 重构（IMPROVE）
   - 确认 80%+ 覆盖率

3. **代码审查**
   - 编码完成后立即使用 **code-reviewer** agent
   - 处理 CRITICAL 和 HIGH 问题
   - 尽可能修复 MEDIUM 问题

4. **提交和推送**
   - 编写详细的提交信息
   - 遵循 Conventional Commits 格式
