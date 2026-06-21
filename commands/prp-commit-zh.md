---
description: "快速提交，支持自然语言文件定位 — 用自然语言描述要提交的内容"
argument-hint: "[目标描述] (留空 = 所有变更)"
translated_from: prp-commit.md
translated_at: 2026-06-21
---

# 智能提交 (Smart Commit)

> 改编自 PRPs-agentic-eng by Wirasm。属于 PRP 工作流系列的一部分。

**输入**: $ARGUMENTS

---

## 第一阶段 — 评估 (Assess)

```bash
git status --short
```

如果输出为空 → 停止："Nothing to commit."

向用户展示变更摘要（新增、修改、删除、未跟踪文件）。

---

## 第二阶段 — 解读与暂存 (Interpret & Stage)

解读 `$ARGUMENTS` 以确定要暂存的内容：

| 输入 | 解读 | Git 命令 |
|---|---|---|
| *(留空 / 空)* | 暂存所有内容 | `git add -A` |
| `staged` | 使用已暂存的内容 | *(无 git add)* |
| `*.ts` 或 `*.py` 等 | 暂存匹配的 glob 模式 | `git add '*.ts'` |
| `except tests` | 暂存所有，然后取消暂存测试文件 | `git add -A && git reset -- '**/*.test.*' '**/*.spec.*' '**/test_*' 2>/dev/null \|\| true` |
| `only new files` | 仅暂存未跟踪文件 | `git ls-files --others --exclude-standard \| grep . && git ls-files --others --exclude-standard \| xargs git add` |
| `the auth changes` | 从状态/diff 中解读 — 查找与 auth 相关的文件 | `git add <匹配的文件>` |
| 特定文件名 | 暂存这些文件 | `git add <文件>` |

对于自然语言输入（如 "the auth changes"），交叉引用 `git status` 输出和 `git diff` 来识别相关文件。向用户展示你正在暂存哪些文件以及原因。

```bash
git add <确定的文件>
```

暂存后，验证：
```bash
git diff --cached --stat
```

如果没有暂存任何内容，则停止："No files matched your description."

---

## 第三阶段 — 提交 (Commit)

使用祈使语气编写单行提交消息：

```
{type}: {description}
```

类型：
- `feat` — 新功能或能力
- `fix` — 错误修复
- `refactor` — 代码重构，无行为变更
- `docs` — 文档变更
- `test` — 添加或更新测试
- `chore` — 构建、配置、依赖
- `perf` — 性能改进
- `ci` — CI/CD 变更

规则：
- 祈使语气（"add feature" 而非 "added feature"）
- 类型前缀后使用小写
- 末尾不加句号
- 不超过 72 个字符
- 描述变更了什么（WHAT），而非如何变更（HOW）

```bash
git commit -m "{type}: {description}"
```

---

## 第四阶段 — 输出 (Output)

向用户报告：

```
Committed: {hash_short}
Message:   {type}: {description}
Files:     {count} file(s) changed

Next steps:
  - git push           → push to remote
  - /prp-pr            → create a pull request
  - /code-review       → review before pushing
```

---

## 示例 (Examples)

| 你说 | 执行动作 |
|---|---|
| `/prp-commit` | 暂存所有内容，自动生成消息 |
| `/prp-commit staged` | 仅提交已暂存的内容 |
| `/prp-commit *.ts` | 暂存所有 TypeScript 文件，然后提交 |
| `/prp-commit except tests` | 暂存除测试文件外的所有内容 |
| `/prp-commit the database migration` | 从状态中查找数据库迁移文件，暂存它们 |
| `/prp-commit only new files` | 仅暂存未跟踪文件 |
