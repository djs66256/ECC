# 验证循环技能 (Verification Loop Skill)

面向 Claude Code 会话的全面验证系统。

## 使用时机 (When to Use)

调用此技能：
- 完成功能或重要代码变更后
- 创建 PR 之前
- 需要确认质量门禁通过时
- 重构之后

## 验证阶段 (Verification Phases)

### 阶段 1: 构建验证 (Build Verification)
```bash
# 确认项目可以构建
npm run build 2>&1 | tail -20
# 或者
pnpm build 2>&1 | tail -20
```

如果构建失败，停止并在继续前修复。

### 阶段 2: 类型检查 (Type Checking)
```bash
# TypeScript 项目
npx tsc --noEmit 2>&1 | head -30

# Python 项目
pyright . 2>&1 | head -30
```

报告所有类型错误。在继续前修复关键错误。

### 阶段 3: Lint 检查 (Lint Checking)
```bash
# JavaScript/TypeScript
npm run lint 2>&1 | head -30

# Python
ruff check . 2>&1 | head -30
```

### 阶段 4: 测试套件 (Test Suite)
```bash
# 运行测试并生成覆盖率报告
npm run test -- --coverage 2>&1 | tail -50

# 确认覆盖率阈值
# 目标: 最低 80%
```

报告内容：
- 测试总数: X
- 成功: X
- 失败: X
- 覆盖率: X%

### 阶段 5: 安全扫描 (Security Scan)
```bash
# 检查密钥泄露
grep -rn "sk-" --include="*.ts" --include="*.js" . 2>/dev/null | head -10
grep -rn "api_key" --include="*.ts" --include="*.js" . 2>/dev/null | head -10

# 检查 console.log
grep -rn "console.log" --include="*.ts" --include="*.tsx" src/ 2>/dev/null | head -10
```

### 阶段 6: 差异审查 (Diff Review)
```bash
# 显示变更内容
git diff --stat
git diff HEAD~1 --name-only
```

审查每个变更文件：
- 非预期的变更
- 缺失的错误处理
- 潜在边界情况

## 输出格式 (Output Format)

执行所有阶段后，生成验证报告：

```
验证报告
==================

构建:       [成功/失败]
类型:       [成功/失败] (X 个错误)
Lint:       [成功/失败] (X 个警告)
测试:       [成功/失败] (X/Y 成功，Z% 覆盖率)
安全:       [成功/失败] (X 个问题)
差异:       [X 个文件变更]

总体:       PR 准备[就绪/未就绪]

需要修复的问题:
1. ...
2. ...
```

## 持续模式 (Continuous Mode)

对于较长的会话，每 15 分钟或在主要变更后执行验证：

```markdown
设置心理检查点:
- 完成每个函数后
- 完成组件后
- 进入下一个任务之前

执行: /verify
```

## 与钩子的集成 (Hook Integration)

此技能补充了 PostToolUse 钩子的功能，但提供更深入的验证。
钩子即时捕获问题；此技能提供全面审查。
