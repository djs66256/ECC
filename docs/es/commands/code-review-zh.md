---
description: 代码审查 — 本地未提交的变更或 GitHub PR（传入 PR 编号/URL 进入 PR 模式）
argument-hint: [pr-number | pr-url | 留空进入本地审查模式]
translated_from: code-review.md
translated_at: 2026-06-21
---

# 代码审查 (Code Review)

> PR 审查模式改编自 Wirasm 的 PRPs-agentic-eng。属于 PRP 工作流系列的一部分。

**输入**: $ARGUMENTS

---

## 模式选择 (Mode Selection)

如果 `$ARGUMENTS` 包含 PR 编号、PR URL 或 `--pr`：
→ 跳转到下面的 **PR 审查模式 (PR Review Mode)**。

否则：
→ 使用 **本地审查模式 (Local Review Mode)**。

---

## 本地审查模式 (Local Review Mode)

对未提交的变更进行全面安全和质量审查。

### 阶段 1 — 收集 (COLLECT)

```bash
git diff --name-only HEAD
```

如果没有修改的文件，则停止："无可审查的内容。"

### 阶段 2 — 审查 (REVIEW)

读取每个已修改文件的完整内容。检查：

**安全问题（严重 CRITICAL）：**
- 凭据、API 密钥、硬编码的令牌
- SQL 注入漏洞
- XSS 漏洞
- 缺少输入验证
- 不安全的依赖
- 路径遍历风险

**代码质量（高 HIGH）：**
- 超过 50 行的函数
- 超过 800 行的文件
- 嵌套深度超过 4 层
- 缺少错误处理
- console.log 语句
- TODO/FIXME 注释
- 公开 API 缺少 JSDoc

**最佳实践（中 MEDIUM）：**
- 可变性模式（建议使用不可变模式替代）
- 在代码/注释中使用 emoji
- 新代码缺少测试
- 可访问性问题 (a11y)

### 阶段 3 — 报告 (REPORT)

生成包含以下内容的报告：
- 严重级别：严重 (CRITICAL)、高 (HIGH)、中 (MEDIUM)、低 (LOW)
- 文件位置和行号
- 问题描述
- 建议的修复方案

如果发现严重或高级别问题，则阻止提交。
绝不要批准存在安全漏洞的代码。

---

## PR 审查模式 (PR Review Mode)

全面审查 GitHub PR — 获取 diff、读取完整文件、执行验证、发布审查。

### 阶段 1 — 获取 (FETCH)

解析输入以确定 PR：

| 输入 | 操作 |
|---|---|
| 编号（例如 `42`） | 用作 PR 编号 |
| URL（`github.com/.../pull/42`） | 提取 PR 编号 |
| 分支名 | 通过 `gh pr list --head <branch>` 查找 PR |

```bash
gh pr view <NÚMERO> --json number,title,body,author,baseRefName,headRefName,changedFiles,additions,deletions
gh pr diff <NÚMERO>
```

如果未找到 PR，则停止并报错。存储 PR 元数据供后续阶段使用。

### 阶段 2 — 上下文 (CONTEXT)

构建审查上下文：

1. **项目规则** — 读取 `CLAUDE.md`、`.claude/docs/` 以及任何贡献指南
2. **规划制品** — 检查 `.claude/prds/`、`.claude/plans/`、`.claude/reviews/` 以及旧版 `.claude/PRPs/{prds,plans,reports,reviews}/` 中与此 PR 相关的上下文
3. **PR 意图** — 解析 PR 描述以获取目标、关联 issue、测试计划
4. **修改的文件** — 列出所有修改的文件并按类型分类（源码、测试、配置、文档）

### 阶段 3 — 审查 (REVIEW)

读取每个已修改文件的**完整**内容（不仅仅是 diff 中的代码片段 —— 需要周围的上下文）。

对于 PR 审查，获取 PR head 分支上的完整文件内容：
```bash
gh pr diff <NÚMERO> --name-only | while IFS= read -r file; do
  gh api "repos/{owner}/{repo}/contents/$file?ref=<head-branch>" --jq '.content' | base64 -d
done
```

应用 7 个类别的审查清单：

| 类别 | 检查内容 |
|---|---|
| **正确性** | 逻辑错误、差一错误、空值处理、边界情况、竞态条件 |
| **类型安全** | 类型不兼容、不安全类型转换、使用 `any`、缺少泛型 |
| **模式合规** | 是否符合项目约定（命名、文件结构、错误处理、导入） |
| **安全性** | 注入、认证漏洞、密钥泄露、SSRF、路径遍历、XSS |
| **性能** | N+1 查询、缺少索引、无界循环、内存泄漏、大负载 |
| **完整性** | 缺少测试、缺少错误处理、不完整的迁移、缺少文档 |
| **可维护性** | 死代码、魔法数字、深层嵌套、命名不清晰、缺少类型 |

为每个发现分配严重级别：

| 严重级别 | 含义 | 操作 |
|---|---|---|
| **严重 (CRITICAL)** | 安全漏洞或数据丢失风险 | 合并前必须修复 |
| **高 (HIGH)** | 可能引发问题的错误或逻辑缺陷 | 建议合并前修复 |
| **中 (MEDIUM)** | 代码质量问题或缺少最佳实践 | 建议修复 |
| **低 (LOW)** | 风格细节或较小的建议 | 可选 |

### 阶段 4 — 验证 (VALIDATE)

执行可用的验证命令：

从配置文件（`package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml` 等）检测项目类型，然后执行相应命令：

**Node.js / TypeScript**（包含 `package.json`）：
```bash
npm run typecheck 2>/dev/null || npx tsc --noEmit 2>/dev/null  # 类型检查
npm run lint                                                    # Lint
npm test                                                        # 测试
npm run build                                                   # 构建
```

**Rust**（包含 `Cargo.toml`）：
```bash
cargo clippy -- -D warnings  # Lint
cargo test                   # 测试
cargo build                  # 构建
```

**Go**（包含 `go.mod`）：
```bash
go vet ./...    # Lint
go test ./...   # 测试
go build ./...  # 构建
```

**Python**（包含 `pyproject.toml` / `setup.py`）：
```bash
pytest  # 测试
```

仅执行适用于检测到的项目类型的命令。记录每个命令的通过/失败情况。

### 阶段 5 — 决策 (DECIDE)

基于审查结果形成建议：

| 条件 | 决策 |
|---|---|
| 零个严重/高级别问题，验证通过 | **批准 (APPROVE)** |
| 仅有中/低级别问题，验证通过 | **带评论批准 (APPROVE)** |
| 任何高级别问题或验证失败 | **请求更改 (REQUEST CHANGES)** |
| 任何严重问题 | **阻止 (BLOCK)** — 合并前必须修复 |

特殊情况：
- 草稿 PR → 始终使用 **评论 (COMMENT)**（不批准/阻止）
- 仅文档/配置变更 → 较轻的审查，侧重于正确性
- 显式标记 `--approve` 或 `--request-changes` → 覆盖决策（但仍报告所有发现）

### 阶段 6 — 报告 (REPORT)

在 `.claude/reviews/pr-<NÚMERO>-review.md` 中创建审查制品，除非该仓库已为此流程使用旧版 `.claude/PRPs/reviews/`：

```markdown
# PR 审查: #<NÚMERO> — <标题 (TITLE)>

**审查日期**: <日期 (date)>
**作者**: <作者 (author)>
**分支**: <head> → <base>
**决策**: 批准 (APPROVE) | 请求更改 (REQUEST CHANGES) | 阻止 (BLOCK)

## 摘要 (Summary)
<总体评价，1-2 句>

## 发现 (Findings)

### 严重 (CRITICAL)
<发现或"无">

### 高 (HIGH)
<发现或"无">

### 中 (MEDIUM)
<发现或"无">

### 低 (LOW)
<发现或"无">

## 验证结果 (Validation Results)

| 检查项 | 结果 |
|---|---|
| 类型检查 | 通过 / 失败 / 跳过 |
| Lint | 通过 / 失败 / 跳过 |
| 测试 | 通过 / 失败 / 跳过 |
| 构建 | 通过 / 失败 / 跳过 |

## 已审查的文件 (Files Reviewed)
<文件列表，包含变更类型：新增/修改/删除>
```

### 阶段 7 — 发布 (PUBLISH)

将审查发布到 GitHub：

```bash
# 如果批准 (APPROVE)
gh pr review <NÚMERO> --approve --body "<审查摘要>"

# 如果请求更改 (REQUEST CHANGES)
gh pr review <NÚMERO> --request-changes --body "<包含需要修复问题的摘要>"

# 如果仅评论 (COMMENT)（草稿 PR 或信息性）
gh pr review <NÚMERO> --comment --body "<摘要>"
```

对特定行进行内联评论，使用 GitHub 审查评论 API：
```bash
gh api "repos/{owner}/{repo}/pulls/<NÚMERO>/comments" \
  -f body="<评论>" \
  -f path="<文件>" \
  -F line=<行号> \
  -f side="RIGHT" \
  -f commit_id="$(gh pr view <NÚMERO> --json headRefOid --jq .headRefOid)"
```

或者，一次性发布一个包含多个内联评论的审查：
```bash
gh api "repos/{owner}/{repo}/pulls/<NÚMERO>/reviews" \
  -f event="COMMENT" \
  -f body="<总体摘要>" \
  --input comments.json  # [{"path": "文件", "line": N, "body": "评论"}, ...]
```

### 阶段 8 — 输出 (OUTPUT)

向用户报告：

```
PR #<NÚMERO>: <标题 (TITLE)>
决策: <批准|请求更改|阻止 (APPROVE|REQUEST_CHANGES|BLOCK)>

问题: <严重数量> 个严重, <高级数量> 个高, <中级数量> 个中, <低级数量> 个低
验证: <通过数量>/<总计> 项检查通过

制品:
  审查: .claude/reviews/pr-<NÚMERO>-review.md
  GitHub: <PR URL>

后续步骤:
  - <基于决策的上下文建议>
```

---

## 边界情况 (Edge Cases)

- **没有 `gh` CLI**: 回退到仅本地审查（读取 diff，跳过 GitHub 发布）。向用户发出警告。
- **分支已分歧**: 建议在审查前执行 `git fetch origin && git rebase origin/<base>`。
- **大型 PR（超过 50 个文件）**: 就审查范围发出警告。首先专注于源码变更，然后是测试，最后是配置/文档。
