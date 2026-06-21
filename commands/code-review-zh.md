---
description: 代码审查 — 审查本地未提交的变更或 GitHub PR（传入 PR 编号/URL 进入 PR 模式）
argument-hint: [pr-number | pr-url | blank for local review]
translated_from: code-review.md
translated_at: 2026-06-21
---

# 代码审查 (Code Review)

> PR 审查模式改编自 Wirasm 的 PRPs-agentic-eng，属于 PRP 工作流系列的一部分。

**输入**：$ARGUMENTS

---

## 模式选择 (Mode Selection)

如果 `$ARGUMENTS` 包含 PR 编号、PR URL 或 `--pr`：
→ 跳转到下方 **PR 审查模式**。

否则：
→ 使用 **本地审查模式**。

---

## 本地审查模式 (Local Review Mode)

对未提交的变更进行全面安全与质量审查。

### 第一阶段 — 收集 (GATHER)

```bash
git diff --name-only HEAD
```

如果没有变更文件，则停止："Nothing to review."

### 第二阶段 — 审查 (REVIEW)

完整读取每个变更文件。检查以下内容：

**安全问题（严重）：**
- 硬编码的凭据、API 密钥、令牌
- SQL 注入漏洞
- XSS 漏洞
- 缺少输入验证
- 不安全的依赖
- 路径遍历风险

**代码质量（高）：**
- 函数超过 50 行
- 文件超过 800 行
- 嵌套深度超过 4 层
- 缺少错误处理
- console.log 语句
- TODO/FIXME 注释
- 公开 API 缺少 JSDoc

**最佳实践（中）：**
- 可变模式（应使用不可变替代）
- 代码/注释中的 emoji 使用
- 新代码缺少测试
- 无障碍性问题 (a11y)

### 第三阶段 — 报告 (REPORT)

生成包含以下内容的报告：
- 严重级别：严重、高、中、低
- 文件位置和行号
- 问题描述
- 建议修复方案

如果发现严重或高等级问题，则阻止提交。
绝不批准存在安全漏洞的代码。

---

## PR 审查模式 (PR Review Mode)

全面的 GitHub PR 审查 — 获取 diff、读取完整文件、运行验证、发布审查。

### 第一阶段 — 获取 (FETCH)

解析输入以确定 PR：

| 输入 | 操作 |
|---|---|
| 数字（如 `42`） | 用作 PR 编号 |
| URL（`github.com/.../pull/42`） | 提取 PR 编号 |
| 分支名 | 通过 `gh pr list --head <branch>` 查找 PR |

```bash
gh pr view <NUMBER> --json number,title,body,author,baseRefName,headRefName,changedFiles,additions,deletions
gh pr diff <NUMBER>
```

如果 PR 未找到，则报错停止。保存 PR 元数据供后续阶段使用。

### 第二阶段 — 上下文 (CONTEXT)

构建审查上下文：

1. **项目规则** — 读取 `CLAUDE.md`、`.claude/docs/` 以及所有贡献指南
2. **规划产物** — 检查 `.claude/prds/`、`.claude/plans/`、`.claude/reviews/` 以及遗留的 `.claude/PRPs/{prds,plans,reports,reviews}/` 中与此 PR 相关的上下文
3. **PR 意图** — 解析 PR 描述以获取目标、关联 issue、测试计划
4. **变更文件** — 列出所有修改过的文件并按类型分类（源代码、测试、配置、文档）

### 第三阶段 — 审查 (REVIEW)

**完整**读取每个变更文件（不仅仅是 diff 片段——你需要上下文环境）。

对于 PR 审查，获取 PR head 修订版下的完整文件内容：
```bash
gh pr diff <NUMBER> --name-only | while IFS= read -r file; do
  gh api "repos/{owner}/{repo}/contents/$file?ref=<head-branch>" --jq '.content' | base64 -d
done
```

按以下 7 个类别应用审查检查清单：

| 类别 | 检查内容 |
|---|---|
| **正确性 (Correctness)** | 逻辑错误、差一错误、空值处理、边界情况、竞态条件 |
| **类型安全 (Type Safety)** | 类型不匹配、不安全的类型转换、`any` 使用、缺少泛型 |
| **模式合规 (Pattern Compliance)** | 是否符合项目约定（命名、文件结构、错误处理、导入） |
| **安全 (Security)** | 注入、认证漏洞、机密泄露、SSRF、路径遍历、XSS |
| **性能 (Performance)** | N+1 查询、缺少索引、无界循环、内存泄漏、大负载 |
| **完整性 (Completeness)** | 缺少测试、缺少错误处理、迁移不完整、缺少文档 |
| **可维护性 (Maintainability)** | 死代码、魔法数字、深层嵌套、命名不清晰、缺少类型 |

为每个发现分配严重级别：

| 严重级别 | 含义 | 操作 |
|---|---|---|
| **严重 (CRITICAL)** | 安全漏洞或数据丢失风险 | 合并前必须修复 |
| **高 (HIGH)** | 可能引发问题的 Bug 或逻辑错误 | 合并前应修复 |
| **中 (MEDIUM)** | 代码质量问题或缺少最佳实践 | 建议修复 |
| **低 (LOW)** | 风格细节或次要建议 | 可选 |

### 第四阶段 — 验证 (VALIDATE)

运行可用的验证命令：

根据配置文件（`package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml` 等）检测项目类型，然后运行相应的命令：

**Node.js / TypeScript**（包含 `package.json`）：
```bash
npm run typecheck 2>/dev/null || npx tsc --noEmit 2>/dev/null  # 类型检查
npm run lint                                                    # 代码检查
npm test                                                        # 测试
npm run build                                                   # 构建
```

**Rust**（包含 `Cargo.toml`）：
```bash
cargo clippy -- -D warnings  # 代码检查
cargo test                   # 测试
cargo build                  # 构建
```

**Go**（包含 `go.mod`）：
```bash
go vet ./...    # 代码检查
go test ./...   # 测试
go build ./...  # 构建
```

**Python**（包含 `pyproject.toml` / `setup.py`）：
```bash
pytest  # 测试
```

仅运行适用于检测到的项目类型的命令。记录每个命令的通过/失败情况。

### 第五阶段 — 决策 (DECIDE)

基于发现形成推荐意见：

| 条件 | 决策 |
|---|---|
| 零严重/高等级问题，验证通过 | **批准 (APPROVE)** |
| 仅中/低等级问题，验证通过 | **附带评论批准 (APPROVE)** |
| 存在任何高等级问题或验证失败 | **请求变更 (REQUEST CHANGES)** |
| 存在任何严重问题 | **阻止 (BLOCK)** — 合并前必须修复 |

特殊情况：
- 草稿 PR (Draft PR) → 始终使用 **评论 (COMMENT)**（不批准/阻止）
- 仅文档/配置变更 → 轻量级审查，专注于正确性
- 显式 `--approve` 或 `--request-changes` 标志 → 覆盖决策（但仍报告所有发现）

### 第六阶段 — 报告 (REPORT)

在 `.claude/reviews/pr-<NUMBER>-review.md` 创建审查产物，除非该工作流所在仓库已使用遗留的 `.claude/PRPs/reviews/` 路径：

```markdown
# PR Review: #<NUMBER> — <TITLE>

**Reviewed**: <date>
**Author**: <author>
**Branch**: <head> → <base>
**Decision**: APPROVE | REQUEST CHANGES | BLOCK

## Summary
<1-2 sentence overall assessment>

## Findings

### CRITICAL
<findings or "None">

### HIGH
<findings or "None">

### MEDIUM
<findings or "None">

### LOW
<findings or "None">

## Validation Results

| Check | Result |
|---|---|
| Type check | Pass / Fail / Skipped |
| Lint | Pass / Fail / Skipped |
| Tests | Pass / Fail / Skipped |
| Build | Pass / Fail / Skipped |

## Files Reviewed
<list of files with change type: Added/Modified/Deleted>
```

### 第七阶段 — 发布 (PUBLISH)

将审查结果发布到 GitHub：

```bash
# 如果批准
gh pr review <NUMBER> --approve --body "<summary of review>"

# 如果请求变更
gh pr review <NUMBER> --request-changes --body "<summary with required fixes>"

# 如果仅为评论（草稿 PR 或仅供参考）
gh pr review <NUMBER> --comment --body "<summary>"
```

对于特定行的行内评论，使用 GitHub 审查评论 API：
```bash
gh api "repos/{owner}/{repo}/pulls/<NUMBER>/comments" \
  -f body="<comment>" \
  -f path="<file>" \
  -F line=<line-number> \
  -f side="RIGHT" \
  -f commit_id="$(gh pr view <NUMBER> --json headRefOid --jq .headRefOid)"
```

或者，一次发布包含多个行内评论的单个审查：
```bash
gh api "repos/{owner}/{repo}/pulls/<NUMBER>/reviews" \
  -f event="COMMENT" \
  -f body="<overall summary>" \
  --input comments.json  # [{"path": "file", "line": N, "body": "comment"}, ...]
```

### 第八阶段 — 输出 (OUTPUT)

向用户报告：

```
PR #<NUMBER>: <TITLE>
Decision: <APPROVE|REQUEST_CHANGES|BLOCK>

Issues: <critical_count> critical, <high_count> high, <medium_count> medium, <low_count> low
Validation: <pass_count>/<total_count> checks passed

Artifacts:
  Review: .claude/reviews/pr-<NUMBER>-review.md
  GitHub: <PR URL>

Next steps:
  - <contextual suggestions based on decision>
```

---

## 边界情况 (Edge Cases)

- **没有 `gh` CLI**：回退到仅本地审查（读取 diff，跳过 GitHub 发布）。警告用户。
- **分支已分叉**：建议在审查前先执行 `git fetch origin && git rebase origin/<base>`。
- **大型 PR（超过 50 个文件）**：警告审查范围。优先关注源代码变更，然后是测试，最后是配置/文档。
