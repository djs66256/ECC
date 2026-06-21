---
description: "用自然语言指定文件的快速提交 — 用平实的语言描述要提交的内容"
argument-hint: "[目标描述]（留空 = 所有更改）"
translated_from: prp-commit.md
translated_at: 2026-06-21
---

# 智能提交 (Smart Commit)

> 由 PRPs-agentic-eng 的 Wirasm 改编。PRP 工作流系列的一部分。

**输入**: $ARGUMENTS

---

## 阶段 1 — ASSESS

```bash
git status --short
```

输出为空时 → 停止: "没有可提交的内容。"

向用户显示变更摘要（添加、更改、删除、未跟踪）。

---

## 阶段 2 — INTERPRET & STAGE

解释 `$ARGUMENTS` 以确定暂存目标：

| 输入 | 解释 | Git 命令 |
|---|---|---|
| *（空 / 未输入）* | 暂存所有内容 | `git add -A` |
| `staged` | 使用已暂存的文件 | *（不执行 git add）* |
| `*.ts` 或 `*.py` 等 | 暂存匹配的 glob 文件 | `git add '*.ts'` |
| `except tests` | 暂存全部后取消暂存测试文件 | `git add -A && git reset -- '**/*.test.*' '**/*.spec.*' '**/test_*' 2>/dev/null \|\| true` |
| `only new files` | 仅暂存未跟踪的文件 | `git ls-files --others --exclude-standard \| grep . && git ls-files --others --exclude-standard \| xargs git add` |
| `the auth changes` | 从 status/diff 中解释 — 检测与 auth 相关的文件 | `git add <matched files>` |
| 特定文件名 | 暂存这些文件 | `git add <files>` |

对于自然语言输入（如 "the auth changes"），通过交叉引用 `git status` 输出和 `git diff` 来识别相关文件。向用户显示哪些文件被暂存以及原因。

```bash
git add <determined files>
```

暂存后进行验证:
```bash
git diff --cached --stat
```

如果没有暂存任何内容，则停止: "没有匹配描述的文件。"

---

## 阶段 3 — COMMIT

以祈使句形式创建单行提交消息:

```
{type}: {description}
```

类型:
- `feat` — 新功能或能力
- `fix` — 错误修复
- `refactor` — 不改变行为代码重构
- `docs` — 文档更改
- `test` — 测试添加或更新
- `chore` — 构建、配置、依赖项
- `perf` — 性能改进
- `ci` — CI/CD 更改

规则:
- 使用祈使句（"add feature" 而非 "added feature"）
- 类型前缀后使用小写字母
- 末尾不加句号
- 不超过 72 个字符
- 描述改变了 WHAT 而非 HOW

```bash
git commit -m "{type}: {description}"
```

---

## 阶段 4 — OUTPUT

向用户报告:

```
Committed: {hash_short}
Message:   {type}: {description}
Files:     {count} file(s) changed

Next steps:
  - git push           → 推送到远程
  - /prp-pr            → 创建拉取请求
  - /code-review       → 推送前进行审查
```

---

## 示例

| 输入 | 操作 |
|---|---|
| `/prp-commit` | 全部暂存，自动生成消息 |
| `/prp-commit staged` | 仅提交已暂存的文件 |
| `/prp-commit *.ts` | 暂存所有 TypeScript 文件并提交 |
| `/prp-commit except tests` | 暂存除测试文件外的所有文件 |
| `/prp-commit the database migration` | 从 status 中检测数据库迁移文件并暂存 |
| `/prp-commit only new files` | 仅暂存未跟踪的文件 |
