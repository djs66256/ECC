---
name: verification-loop
description: "适用于 Claude Code 会话的全面验证系统。"
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# Verification Loop Skill (验证循环技能)

适用于 Claude Code 会话的全面验证系统。

## 何时使用 (When to Use)

在以下场景调用此技能：
- 完成某个功能或重大代码变更后
- 创建 PR 之前
- 希望确保通过质量关卡时
- 重构之后

## 验证阶段 (Verification Phases)

### 阶段 1：构建验证 (Phase 1: Build Verification)
```bash
# Check if project builds
npm run build 2>&1 | tail -20
# OR
pnpm build 2>&1 | tail -20
```

如果构建失败，请**停止**并修复问题后再继续。

### 阶段 2：类型检查 (Phase 2: Type Check)
```bash
# TypeScript projects
npx tsc --noEmit 2>&1 | head -30

# Python projects
pyright . 2>&1 | head -30
```

报告所有类型错误。修复关键错误后再继续。

### 阶段 3：代码检查 (Phase 3: Lint Check)
```bash
# JavaScript/TypeScript
npm run lint 2>&1 | head -30

# Python
ruff check . 2>&1 | head -30
```

### 阶段 4：测试套件 (Phase 4: Test Suite)
```bash
# Run tests with coverage
npm run test -- --coverage 2>&1 | tail -50

# Check coverage threshold
# Target: 80% minimum
```

报告：
- 总测试数：X
- 通过：X
- 失败：X
- 覆盖率：X%

### 阶段 5：安全扫描 (Phase 5: Security Scan)
```bash
# Check for secrets
grep -rn "sk-" --include="*.ts" --include="*.js" . 2>/dev/null | head -10
grep -rn "api_key" --include="*.ts" --include="*.js" . 2>/dev/null | head -10

# Check for console.log
grep -rn "console.log" --include="*.ts" --include="*.tsx" src/ 2>/dev/null | head -10
```

### 阶段 6：差异审查 (Phase 6: Diff Review)
```bash
# Show what changed
git diff --stat
git diff HEAD~1 --name-only
```

审查每个变更文件，检查：
- 非预期的更改
- 缺失的错误处理
- 潜在的边缘情况

## 输出格式 (Output Format)

运行所有阶段后，生成一份验证报告：

```
VERIFICATION REPORT
==================

Build:     [PASS/FAIL]
Types:     [PASS/FAIL] (X errors)
Lint:      [PASS/FAIL] (X warnings)
Tests:     [PASS/FAIL] (X/Y passed, Z% coverage)
Security:  [PASS/FAIL] (X issues)
Diff:      [X files changed]

Overall:   [READY/NOT READY] for PR

Issues to Fix:
1. ...
2. ...
```

## 持续模式 (Continuous Mode)

对于长时间会话，建议每 15 分钟或重大变更后运行一次验证：

```markdown
Set a mental checkpoint:
- After completing each function
- After finishing a component
- Before moving to next task

Run: /verify
```

## 与钩子的集成 (Integration with Hooks)

此技能可补充 PostToolUse 钩子，但提供更深层次的验证。
钩子能即时发现 issues；此技能则提供全面的审查。
