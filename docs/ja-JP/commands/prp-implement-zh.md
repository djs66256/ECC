---
description: 在严格验证循环中执行实施计划
argument-hint: <path/to/plan.md>
translated_from: prp-implement.md
translated_at: 2026-06-21
---

> 改编自 PRPs-agentic-eng（Wirasm）。属于 PRP 工作流系列的一部分。

# PRP 实施

按步骤执行计划文件，并进行持续验证。所有更改都会立即得到验证。不得积累损坏状态。

**基本理念**：验证循环可以及早发现错误。每次更改后都要执行检查。问题应立即修复。

**黄金规则**：如果验证失败，请在继续之前修复问题。不得积累损坏状态。

---

## 阶段 0 — 检测

### 包管理器检测

| 文件存在 | 包管理器 | 运行器 |
|---|---|---|
| `bun.lockb` | bun | `bun run` |
| `pnpm-lock.yaml` | pnpm | `pnpm run` |
| `yarn.lock` | yarn | `yarn` |
| `package-lock.json` | npm | `npm run` |
| `pyproject.toml` 或 `requirements.txt` | uv / pip | `uv run` 或 `python -m` |
| `Cargo.toml` | cargo | `cargo` |
| `go.mod` | go | `go` |

### 验证脚本

检查 `package.json`（或等效文件）中可用的脚本：

```bash
# Node.js 项目
cat package.json | grep -A 20 '"scripts"'
```

查看可用命令：类型检查、代码检查（lint）、测试、构建。

---

## 阶段 1 — 加载

加载计划文件：

```bash
cat "$ARGUMENTS"
```

从计划中提取以下部分：
- **概述** — 要构建什么
- **需要镜像的模式** — 要遵循的代码约定
- **要更改的文件** — 要创建或修改的内容
- **逐步任务** — 实施顺序
- **验证命令** — 如何验证正确性
- **验收标准** — 完成的定义

如果文件不存在或不是有效的计划：
```
Error: Plan file not found or invalid.
Run /prp-plan <feature-description> to create a plan first.
```

**检查点**：计划加载完成。已识别所有部分。已提取任务。

---

## 阶段 2 — 准备

### Git 状态

```bash
git branch --show-current
git status --porcelain
```

### 分支判断

| 当前状态 | 操作 |
|---|---|
| 在功能分支上 | 使用当前分支 |
| 在 main 分支上，工作区干净 | 创建功能分支：`git checkout -b feat/{plan-name}` |
| 在 main 分支上，工作区有未提交更改 | **停止** — 询问用户是否先 stash 或提交 |
| 已在此功能的 Git 工作树内 | 使用该工作树 |

### 与远程同步

```bash
git pull --rebase origin $(git branch --show-current) 2>/dev/null || true
```

**检查点**：位于正确分支。工作区准备就绪。已与远程同步。

---

## 阶段 3 — 执行

按顺序处理计划中的每个任务。

### 每个任务的循环

对于**逐步任务**中的每个任务：

1. **阅读 MIRROR 参考** — 打开任务 MIRROR 字段中引用的模式文件。在编写代码之前了解约定。

2. **实施** — 严格按照模式编写代码。应用 GOTCHA 警告。使用指定的 IMPORTS。

3. **立即验证** — 每次文件更改后：
   ```bash
   # 运行类型检查（根据项目调整命令）
   [type-check command from Phase 0]
   ```
   如果类型检查失败 → 在继续下一个文件之前修复错误。

4. **跟踪进度** — 记录：`[done] Task N: [task name] — complete`

### 处理偏离

如果实施需要偏离计划：
- 记录**什么**发生了变化
- 记录**为什么**发生了变化
- 以修正后的方法继续
- 这些偏离将记录在报告中

**检查点**：所有任务执行完毕。已记录偏离。

---

## 阶段 4 — 验证

执行计划中的所有验证级别。在每个级别修复问题后再继续。

### 级别 1：静态分析

```bash
# 类型检查 — 必须零错误
[project type-check command]

# 代码检查 — 尽可能自动修复
[project lint command]
[project lint-fix command]
```

自动修复后如果仍有 lint 错误，则手动修复。

### 级别 2：单元测试

为所有新函数编写测试（按计划中的测试策略指定）。

```bash
[project test command for affected area]
```

- 每个函数至少需要一个测试
- 覆盖计划中列出的边界情况
- 如果测试失败 → 修复实施方案（除非测试本身有误，否则修复实施而非测试）

### 级别 3：构建检查

```bash
[project build command]
```

构建必须成功，零错误。

### 级别 4：集成测试（如适用）

```bash
# 启动服务器，运行测试，停止服务器
[project dev server command] &
SERVER_PID=$!

# 等待服务器就绪（根据需要调整端口）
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

### 级别 5：边界情况测试

从计划的测试策略检查列表中执行边界情况。

**检查点**：所有 5 个验证级别均已通过。零错误。

---

## 阶段 5 — 报告

### 创建实施报告

```bash
mkdir -p .claude/PRPs/reports
```

将报告写入 `.claude/PRPs/reports/{plan-name}-report.md`：

```markdown
# Implementation Report: [Feature Name]

## Summary
[实施了什么]

## Assessment vs Reality

| 指标 | 预测（计划） | 实际 |
|---|---|---|
| 复杂度 | [来自计划] | [实际] |
| 置信度 | [来自计划] | [实际] |
| 更改文件数 | [来自计划] | [实际数量] |

## Tasks Completed

| # | 任务 | 状态 | 备注 |
|---|---|---|---|
| 1 | [task name] | [done] Complete | |
| 2 | [task name] | [done] Complete | Deviated — [原因] |

## Validation Results

| 级别 | 状态 | 备注 |
|---|---|---|
| 静态分析 | [done] Pass | |
| 单元测试 | [done] Pass | 创建了 N 个测试 |
| 构建 | [done] Pass | |
| 集成 | [done] Pass | 或 N/A |
| 边界情况 | [done] Pass | |

## Files Changed

| 文件 | 操作 | 行数 |
|---|---|---|
| `path/to/file` | CREATED | +N |
| `path/to/file` | UPDATED | +N / -M |

## Deviations from Plan
[偏离列表（什么、为什么），或"无"]

## Issues Encountered
[遇到的问题及其解决方法列表，或"无"]

## Tests Written

| 测试文件 | 测试数 | 覆盖率 |
|---|---|---|
| `path/to/test` | N 个测试 | [覆盖的领域] |

## Next Steps
- [ ] 使用 `/code-review` 进行代码审查
- [ ] 使用 `/prp-pr` 创建 PR
```

### 更新 PRD（如适用）

如果此次实施是 PRD 阶段的一部分：
1. 将阶段状态从 `in-progress` 更新为 `complete`
2. 添加报告路径作为引用

### 归档计划

```bash
mkdir -p .claude/PRPs/plans/completed
mv "$ARGUMENTS" .claude/PRPs/plans/completed/
```

**检查点**：报告创建完成。PRD 更新完成。计划已归档。

---

## 阶段 6 — 输出

向用户报告：

```
## 实施完成

- **计划**: [plan file path] → 已归档至 completed/
- **分支**: [current branch name]
- **状态**: [done] 所有任务完成

### 验证概要

| 检查 | 状态 |
|---|---|
| 类型检查 | [done] |
| 代码检查 | [done] |
| 测试 | [done] (创建 N 个) |
| 构建 | [done] |
| 集成 | [done] 或 N/A |

### 更改的文件
- 创建了 [N] 个文件，更新了 [M] 个文件

### 偏离
[概要 或"无 — 按计划实施"]

### 产出物
- 报告: `.claude/PRPs/reports/{name}-report.md`
- 已归档计划: `.claude/PRPs/plans/completed/{name}.plan.md`

### PRD 进度（如适用）
| 阶段 | 状态 |
|---|---|
| 阶段 1 | [done] 完成 |
| 阶段 2 | [next] |
| ... | ... |

> 下一步：使用 `/prp-pr` 创建拉取请求，或先使用 `/code-review` 审查更改。
```

---

## 失败时的处理

### 类型检查失败
1. 仔细阅读错误消息
2. 修复源文件中的类型错误
3. 重新运行类型检查
4. 清理干净后再继续

### 测试失败
1. 确定 bug 是在实施中还是测试中
2. 修复根本原因（通常是实施侧）
3. 重新运行测试
4. 测试通过后再继续

### 代码检查失败
1. 首先运行自动修复
2. 如果仍有错误，手动修复
3. 重新运行代码检查
4. 清理干净后再继续

### 构建失败
1. 通常是类型或导入问题 — 查看错误消息
2. 修复有问题的文件
3. 重新运行构建
4. 成功后继续

### 集成测试失败
1. 确认服务器是否正常启动
2. 确认端点/路由是否存在
3. 确认请求格式是否符合预期
4. 修复并重新运行

---

## 成功标准

- **TASKS_COMPLETE**: 执行了计划中的所有任务
- **TYPES_PASS**: 零类型错误
- **LINT_PASS**: 零 lint 错误
- **TESTS_PASS**: 所有测试通过，创建了新测试
- **BUILD_PASS**: 构建成功
- **REPORT_CREATED**: 已保存实施报告
- **PLAN_ARCHIVED**: 计划已移至 `completed/`

---

## 下一步

- 运行 `/code-review` 在提交前审查更改
- 运行 `/prp-commit` 使用描述性消息提交
- 运行 `/prp-pr` 创建拉取请求
- 运行 `/prp-plan <next-phase>`（如果 PRD 中还有更多阶段）
