---
description: 通过严格的验证循环执行实施计划
argument-hint: <path/to/plan.md>
translated_from: prp-implement.md
translated_at: 2026-06-21
---

> 改编自 Wirasm 的 PRPs-agentic-eng。属于 PRP 工作流系列的一部分。

# PRP 实施 (PRP Implement)

逐步执行计划文件，并持续进行验证。每次变更后立即验证——绝不累积破损状态。

**核心理念**：验证循环能及早发现错误。每次变更后都运行检查。发现问题立即修复。

**黄金法则**：如果验证失败，先修复再继续。绝不累积破损状态。

---

## 阶段 0 — 检测 (DETECT)

### 包管理器检测 (Package Manager Detection)

| 文件存在 | 包管理器 | 运行命令 |
|---|---|---|
| `bun.lockb` | bun | `bun run` |
| `pnpm-lock.yaml` | pnpm | `pnpm run` |
| `yarn.lock` | yarn | `yarn` |
| `package-lock.json` | npm | `npm run` |
| `pyproject.toml` 或 `requirements.txt` | uv / pip | `uv run` 或 `python -m` |
| `Cargo.toml` | cargo | `cargo` |
| `go.mod` | go | `go` |

### 验证脚本 (Validation Scripts)

检查 `package.json`（或同类文件）中可用的脚本：

```bash
# For Node.js projects
cat package.json | grep -A 20 '"scripts"'
```

记录可用的命令：类型检查、代码检查、测试、构建。

---

## 阶段 1 — 加载 (LOAD)

读取计划文件：

```bash
cat "$ARGUMENTS"
```

从计划中提取以下部分：
- **摘要 (Summary)** — 将要构建什么
- **要镜像的模式 (Patterns to Mirror)** — 要遵循的代码约定
- **要变更的文件 (Files to Change)** — 要创建或修改的内容
- **逐步任务 (Step-by-Step Tasks)** — 实施顺序
- **验证命令 (Validation Commands)** — 如何验证正确性
- **验收标准 (Acceptance Criteria)** — 完成的定义

如果文件不存在或不是有效的计划：
```
Error: Plan file not found or invalid.
Run /prp-plan <feature-description> to create a plan first.
```

**检查点 (CHECKPOINT)**：计划已加载。所有部分已识别。任务已提取。

---

## 阶段 2 — 准备 (PREPARE)

### Git 状态 (Git State)

```bash
git branch --show-current
git status --porcelain
```

### 分支决策 (Branch Decision)

| 当前状态 | 操作 |
|---|---|
| 在功能分支上 | 使用当前分支 |
| 在 main 分支，工作区干净 | 创建功能分支：`git checkout -b feat/{plan-name}` |
| 在 main 分支，工作区有未提交变更 | **停止 (STOP)** — 要求用户先暂存或提交 |
| 在此功能的 git worktree 中 | 使用该 worktree |

### 同步远程 (Sync Remote)

```bash
git pull --rebase origin $(git branch --show-current) 2>/dev/null || true
```

**检查点 (CHECKPOINT)**：已切换到正确分支。工作区已就绪。远程已同步。

---

## 阶段 3 — 执行 (EXECUTE)

按顺序处理计划中的每个任务。

### 逐任务循环 (Per-Task Loop)

对于**逐步任务**中的每个任务：

1. **读取 MIRROR 参考** — 打开任务 MIRROR 字段中引用的模式文件。在编写代码前理解约定。

2. **实施 (Implement)** — 严格按照模式编写代码。注意 GOTCHA 警告。使用指定的 IMPORTS。

3. **立即验证** — 每次文件变更后：
   ```bash
   # Run type-check (adjust command per project)
   [type-check command from Phase 0]
   ```
   如果类型检查失败 → 在移至下一个文件前修复错误。

4. **跟踪进度** — 记录：`[done] 任务 N：[任务名称] — 完成`

### 处理偏差 (Handling Deviations)

如果实施必须偏离计划：
- 记录**变更了 WHAT**（什么内容）
- 记录**变更了 WHY**（变更原因）
- 以修正后的方案继续
- 这些偏差会被记录在报告中

**检查点 (CHECKPOINT)**：所有任务已执行。偏差已记录。

---

## 阶段 4 — 验证 (VALIDATE)

运行计划中所有验证级别。在进入下一级别前修复当前级别的问题。

### 级别 1：静态分析 (Static Analysis)

```bash
# Type checking — zero errors required
[project type-check command]

# Linting — fix automatically where possible
[project lint command]
[project lint-fix command]
```

如果自动修复后仍有代码检查错误，手动修复。

### 级别 2：单元测试 (Unit Tests)

为每个新函数编写测试（按计划中的测试策略要求）。

```bash
[project test command for affected area]
```

- 每个函数至少需要一个测试
- 覆盖计划中列出的边界情况
- 如果测试失败 → 修复实现（而不是修改测试，除非测试本身有误）

### 级别 3：构建检查 (Build Check)

```bash
[project build command]
```

构建必须成功，零错误。

### 级别 4：集成测试 (Integration Testing)（如适用）

```bash
# Start server, run tests, stop server
[project dev server command] &
SERVER_PID=$!

# Wait for server to be ready (adjust port as needed)
SERVER_READY=0
for i in $(seq 1 30); do
  if curl -sf http://localhost:PORT/health >/dev/null 2>&1; then
    SERVER_READY=1
    break
  fi
  sleep 1
done

if [ "$SERVER_READY" -ne 1 ]; then
  kill "$SERVER_PID" 2>/dev/null || true
  echo "ERROR: Server failed to start within 30s" >&2
  exit 1
fi

[integration test command]
TEST_EXIT=$?

kill "$SERVER_PID" 2>/dev/null || true
wait "$SERVER_PID" 2>/dev/null || true

exit "$TEST_EXIT"
```

### 级别 5：边界情况测试 (Edge Case Testing)

运行计划中测试策略检查表列出的边界情况。

**检查点 (CHECKPOINT)**：全部 5 个验证级别通过。零错误。

---

## 阶段 5 — 报告 (REPORT)

### 创建实施报告 (Create Implementation Report)

```bash
mkdir -p .claude/PRPs/reports
```

将报告写入 `.claude/PRPs/reports/{plan-name}-report.md`：

```markdown
# Implementation Report: [Feature Name]

## Summary
[What was implemented]

## Assessment vs Reality

| Metric | Predicted (Plan) | Actual |
|---|---|---|
| Complexity | [from plan] | [actual] |
| Confidence | [from plan] | [actual] |
| Files Changed | [from plan] | [actual count] |

## Tasks Completed

| # | Task | Status | Notes |
|---|---|---|---|
| 1 | [task name] | [done] Complete | |
| 2 | [task name] | [done] Complete | Deviated — [reason] |

## Validation Results

| Level | Status | Notes |
|---|---|---|
| Static Analysis | [done] Pass | |
| Unit Tests | [done] Pass | N tests written |
| Build | [done] Pass | |
| Integration | [done] Pass | or N/A |
| Edge Cases | [done] Pass | |

## Files Changed

| File | Action | Lines |
|---|---|---|
| `path/to/file` | CREATED | +N |
| `path/to/file` | UPDATED | +N / -M |

## Deviations from Plan
[List any deviations with WHAT and WHY, or "None"]

## Issues Encountered
[List any problems and how they were resolved, or "None"]

## Tests Written

| Test File | Tests | Coverage |
|---|---|---|
| `path/to/test` | N tests | [area covered] |

## Next Steps
- [ ] Code review via `/code-review`
- [ ] Create PR via `/prp-pr`
```

### 更新 PRD（如适用）

如果本次实施是 PRD 阶段的一部分：
1. 将阶段状态从 `in-progress`（进行中）更新为 `complete`（已完成）
2. 添加报告路径作为参考

### 归档计划 (Archive Plan)

```bash
mkdir -p .claude/PRPs/plans/completed
mv "$ARGUMENTS" .claude/PRPs/plans/completed/
```

**检查点 (CHECKPOINT)**：报告已创建。PRD 已更新。计划已归档。

---

## 阶段 6 — 输出 (OUTPUT)

向用户报告：

```
## Implementation Complete

- **Plan**: [plan file path] → archived to completed/
- **Branch**: [current branch name]
- **Status**: [done] All tasks complete

### Validation Summary

| Check | Status |
|---|---|
| Type Check | [done] |
| Lint | [done] |
| Tests | [done] (N written) |
| Build | [done] |
| Integration | [done] or N/A |

### Files Changed
- [N] files created, [M] files updated

### Deviations
[Summary or "None — implemented exactly as planned"]

### Artifacts
- Report: `.claude/PRPs/reports/{name}-report.md`
- Archived Plan: `.claude/PRPs/plans/completed/{name}.plan.md`

### PRD Progress (if applicable)
| Phase | Status |
|---|---|
| Phase 1 | [done] Complete |
| Phase 2 | [next] |
| ... | ... |

> Next step: Run `/prp-pr` to create a pull request, or `/code-review` to review changes first.
```

---

## 处理失败 (Handling Failures)

### 类型检查失败 (Type Check Fails)
1. 仔细阅读错误信息
2. 修复源文件中的类型错误
3. 重新运行类型检查
4. 仅在通过后继续

### 测试失败 (Tests Fail)
1. 判断 bug 在实现中还是在测试中
2. 修复根本原因（通常是实现部分）
3. 重新运行测试
4. 仅在全部通过后继续

### 代码检查失败 (Lint Fails)
1. 先运行自动修复
2. 如果仍有错误，手动修复
3. 重新运行代码检查
4. 仅在通过后继续

### 构建失败 (Build Fails)
1. 通常是类型或导入问题 — 检查错误信息
2. 修复有问题的文件
3. 重新运行构建
4. 仅在成功后继续

### 集成测试失败 (Integration Test Fails)
1. 检查服务器是否正确启动
2. 验证端点/路由是否存在
3. 检查请求格式是否与预期匹配
4. 修复并重新运行

---

## 成功标准 (Success Criteria)

- **TASKS_COMPLETE**：计划中的所有任务已执行
- **TYPES_PASS**：零类型错误
- **LINT_PASS**：零代码检查错误
- **TESTS_PASS**：所有测试通过，已编写新测试
- **BUILD_PASS**：构建成功
- **REPORT_CREATED**：实施报告已保存
- **PLAN_ARCHIVED**：计划已移至 `completed/`

---

## 后续步骤 (Next Steps)

- 运行 `/code-review` 在提交前审查变更
- 运行 `/prp-commit` 提交带有描述性信息的 commit
- 运行 `/prp-pr` 创建拉取请求 (pull request)
- 如果 PRD 还有更多阶段，运行 `/prp-plan <下一阶段>`
