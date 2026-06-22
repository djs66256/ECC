---
name: eval-harness
description: 正式的评估框架，用于 Claude Code 会话，实现评估驱动开发 (EDD, Eval-Driven Development) 原则
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 评估框架技能 (Eval Harness Skill)

一种用于 Claude Code 会话的正式评估框架，实现评估驱动开发 (EDD, Eval-Driven Development) 原则。

## 何时激活 (When to Activate)

- 为 AI 辅助工作流设置评估驱动开发 (EDD)
- 定义 Claude Code 任务完成的通过/失败标准
- 使用 pass@k 指标衡量智能体可靠性
- 为提示词或智能体变更创建回归测试套件
- 跨模型版本对智能体性能进行基准测试

## 理念 (Philosophy)

评估驱动开发 (Eval-Driven Development) 将评估视为"AI 开发的单元测试"：
- 在实现**之前**定义预期行为
- 在开发过程中持续运行评估
- 追踪每次变更带来的回归
- 使用 pass@k 指标衡量可靠性

## 评估类型 (Eval Types)

### 能力评估 (Capability Evals)
测试 Claude 是否能完成之前无法做到的事情：
```markdown
[CAPABILITY EVAL: feature-name]
Task: Description of what Claude should accomplish
Success Criteria:
  - [ ] Criterion 1
  - [ ] Criterion 2
  - [ ] Criterion 3
Expected Output: Description of expected result
```

### 回归评估 (Regression Evals)
确保变更不会破坏现有功能：
```markdown
[REGRESSION EVAL: feature-name]
Baseline: SHA or checkpoint name
Tests:
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
Result: X/Y passed (previously Y/Y)
```

## 评分器类型 (Grader Types)

### 1. 基于代码的评分器 (Code-Based Grader)
使用代码进行确定性检查：
```bash
# Check if file contains expected pattern
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# Check if tests pass
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# Check if build succeeds
npm run build && echo "PASS" || echo "FAIL"
```

### 2. 基于模型的评分器 (Model-Based Grader)
使用 Claude 评估开放式输出：
```markdown
[MODEL GRADER PROMPT]
Evaluate the following code change:
1. Does it solve the stated problem?
2. Is it well-structured?
3. Are edge cases handled?
4. Is error handling appropriate?

Score: 1-5 (1=poor, 5=excellent)
Reasoning: [explanation]
```

### 3. 人工评分器 (Human Grader)
标记需要人工审查：
```markdown
[HUMAN REVIEW REQUIRED]
Change: Description of what changed
Reason: Why human review is needed
Risk Level: LOW/MEDIUM/HIGH
```

## 指标 (Metrics)

### pass@k
"k 次尝试中至少一次成功"
- pass@1：首次尝试成功率
- pass@3：3 次尝试内成功
- 典型目标：pass@3 > 90%

### pass^k
"所有 k 次试验均成功"
- 更高的可靠性要求
- pass^3：连续 3 次成功
- 用于关键路径

## 评估工作流 (Eval Workflow)

### 1. 定义 (Define)（编码前）
```markdown
## EVAL DEFINITION: feature-xyz

### Capability Evals
1. Can create new user account
2. Can validate email format
3. Can hash password securely

### Regression Evals
1. Existing login still works
2. Session management unchanged
3. Logout flow intact

### Success Metrics
- pass@3 > 90% for capability evals
- pass^3 = 100% for regression evals
```

### 2. 实现 (Implement)
编写代码以通过已定义的评估。

### 3. 评估 (Evaluate)
```bash
# Run capability evals
[Run each capability eval, record PASS/FAIL]

# Run regression evals
npm test -- --testPathPattern="existing"

# Generate report
```

### 4. 报告 (Report)
```markdown
EVAL REPORT: feature-xyz
========================

Capability Evals:
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  Overall:         3/3 passed

Regression Evals:
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  Overall:         3/3 passed

Metrics:
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

Status: READY FOR REVIEW
```

## 集成模式 (Integration Patterns)

### 实现前 (Pre-Implementation)
```
/eval define feature-name
```
在 `.claude/evals/feature-name.md` 创建评估定义文件

### 实现过程中 (During Implementation)
```
/eval check feature-name
```
运行当前评估并报告状态

### 实现后 (Post-Implementation)
```
/eval report feature-name
```
生成完整评估报告

## 评估存储 (Eval Storage)

在项目中存储评估：
```
.claude/
  evals/
    feature-xyz.md      # Eval definition
    feature-xyz.log     # Eval run history
    baseline.json       # Regression baselines
```

## 最佳实践 (Best Practices)

1. **在编码前定义评估** - 强制清晰思考成功标准
2. **频繁运行评估** - 及早发现回归
3. **长期追踪 pass@k** - 监控可靠性趋势
4. **尽可能使用代码评分器** - 确定性优于概率性
5. **安全相关需人工审查** - 永远不要完全自动化安全检查
6. **保持评估快速运行** - 慢的评估不会被执行
7. **将评估与代码一起版本管理** - 评估是一等制品

## 示例：添加身份认证 (Example: Adding Authentication)

```markdown
## EVAL: add-authentication

### Phase 1: Define (10 min)
Capability Evals:
- [ ] User can register with email/password
- [ ] User can login with valid credentials
- [ ] Invalid credentials rejected with proper error
- [ ] Sessions persist across page reloads
- [ ] Logout clears session

Regression Evals:
- [ ] Public routes still accessible
- [ ] API responses unchanged
- [ ] Database schema compatible

### Phase 2: Implement (varies)
[Write code]

### Phase 3: Evaluate
Run: /eval check add-authentication

### Phase 4: Report
EVAL REPORT: add-authentication
==============================
Capability: 5/5 passed (pass@3: 100%)
Regression: 3/3 passed (pass^3: 100%)
Status: SHIP IT
```

## 产品评估 (Product Evals, v1.8)

当行为质量无法仅通过单元测试 (unit tests) 衡量时，使用产品评估。

### 评分器类型 (Grader Types)

1. 代码评分器 (Code grader) — 确定性断言
2. 规则评分器 (Rule grader) — 正则/模式约束
3. 模型评分器 (Model grader) — 大模型作为评判标准 (LLM-as-judge rubric)
4. 人工评分器 (Human grader) — 对模糊输出进行人工裁决

### pass@k 指导 (pass@k Guidance)

- `pass@1`：直接可靠性
- `pass@3`：受控重试下的实际可靠性
- `pass^3`：稳定性测试（全部 3 次运行必须通过）

推荐阈值：
- 能力评估 (Capability evals)：pass@3 >= 0.90
- 回归评估 (Regression evals)：发布关键路径的 pass^3 = 1.00

### 评估反模式 (Eval Anti-Patterns)

- 过度拟合提示词以匹配已知评估示例
- 仅测量正常路径输出
- 在追求通过率时忽略成本和延迟变化
- 在发布关卡中使用不稳定的评分器

### 最小评估制品布局 (Minimal Eval Artifact Layout)

- `.claude/evals/<feature>.md` 定义文件
- `.claude/evals/<feature>.log` 运行历史
- `docs/releases/<version>/eval-summary.md` 发布快照
