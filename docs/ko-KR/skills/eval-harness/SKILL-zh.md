---
name: eval-harness
description: 实现评估驱动开发（EDD）原则的 Claude Code 会话官方评估框架
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 评估工具集技能 (Eval Harness Skill)

Claude Code 会话的官方评估框架，实现评估驱动开发（EDD）原则。

## 激活时机

- 在 AI 辅助工作流中设置评估驱动开发 (EDD) 时
- 定义 Claude Code 任务完成的通过/不通过标准时
- 使用 pass@k 指标衡量 agent 可靠性时
- 为提示词或 agent 变更创建回归测试套件时
- 对不同模型版本的 agent 性能进行基准测试时

## 理念

评估驱动开发将评估视为"AI 开发的单元测试"：
- 在实现之前定义预期行为
- 在开发过程中持续运行评估
- 跟踪每次变更的回归情况
- 使用 pass@k 指标衡量可靠性

## 评估类型

### 能力评估 (Capability Eval)
测试 Claude 能否完成之前无法完成的任务：
```markdown
[CAPABILITY EVAL: feature-name]
Task: Description of what Claude should accomplish
Success Criteria:
  - [ ] Criterion 1
  - [ ] Criterion 2
  - [ ] Criterion 3
Expected Output: Description of expected result
```

### 回归评估 (Regression Eval)
验证变更不会破坏已有功能：
```markdown
[REGRESSION EVAL: feature-name]
Baseline: SHA or checkpoint name
Tests:
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
Result: X/Y passed (previously Y/Y)
```

## 评分器类型 (Scorer Types)

### 1. 代码评分器 (Code Scorer)
基于代码的确定性检查：
```bash
# Check if file contains expected pattern
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# Check if tests pass
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# Check if build succeeds
npm run build && echo "PASS" || echo "FAIL"
```

### 2. 模型评分器 (Model Scorer)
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

### 3. 人工评分器 (Human Scorer)
人工审查标记：
```markdown
[HUMAN REVIEW REQUIRED]
Change: Description of what changed
Reason: Why human review is needed
Risk Level: LOW/MEDIUM/HIGH
```

## 指标 (Metrics)

### pass@k
"k 次尝试中至少成功一次"
- pass@1：首次尝试成功率
- pass@3：3 次尝试内成功
- 常见目标：pass@3 > 90%

### pass^k
"k 次执行全部成功"
- 可靠性的更高标准
- pass^3：连续 3 次成功
- 用于核心路径

## 评估工作流

### 1. 定义（编码前）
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

### 2. 实现
编写代码以通过已定义的评估。

### 3. 评估
```bash
# Run capability evals
[Run each capability eval, record PASS/FAIL]

# Run regression evals
npm test -- --testPathPattern="existing"

# Generate report
```

### 4. 报告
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

## 集成模式

### 实现前
```
/eval define feature-name
```
在 `.claude/evals/feature-name.md` 创建评估定义文件

### 实现中
```
/eval check feature-name
```
运行当前评估并报告状态

### 实现后
```
/eval report feature-name
```
生成完整评估报告

## 评估存储

在项目中存储评估：
```
.claude/
  evals/
    feature-xyz.md      # 评估定义
    feature-xyz.log     # 评估执行历史
    baseline.json       # 回归基线
```

## 最佳实践

1. **编码前定义评估** - 强制对成功标准进行清晰思考
2. **频繁运行评估** - 尽早捕获回归问题
3. **跟踪 pass@k 随时间的变化** - 监控可靠性趋势
4. **尽可能使用代码评分器** - 确定性优于概率性
5. **安全相关需人工审查** - 不要完全自动化安全检查
6. **保持评估快速执行** - 缓慢的评估不会被运行
7. **将评估与代码一同纳入版本管理** - 评估是一等产物

## 示例：添加认证功能

```markdown
## EVAL: add-authentication

### Phase 1: 定义（10 分钟）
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

### Phase 2: 实现（时间不定）
[Write code]

### Phase 3: 评估
Run: /eval check add-authentication

### Phase 4: 报告
EVAL REPORT: add-authentication
==============================
Capability: 5/5 passed (pass@3: 100%)
Regression: 3/3 passed (pass^3: 100%)
Status: SHIP IT
```

## 产品评估 (Product Evaluation)（v1.8）

当行为质量无法仅通过单元测试捕获时，请使用产品评估。

### 评分器类型

1. 代码评分器 (Code Scorer)（确定性断言）
2. 规则评分器 (Rule Scorer)（正则/模式约束）
3. 模型评分器 (Model Scorer)（LLM 评委评分标准）
4. 人工评分器 (Human Scorer)（对模糊输出的人工判定）

### pass@k 指南

- `pass@1`：直接可靠性
- `pass@3`：受控重试下的实用可靠性
- `pass^3`：稳定性测试（3 次均需通过）

建议阈值：
- 能力评估：pass@3 >= 0.90
- 回归评估：发布核心路径 pass^3 = 1.00

### 评估反模式

- 对已知评估示例进行提示词过拟合
- 仅测量正常路径输出
- 追求通过率而忽视成本和延迟波动
- 允许不稳定的评分器作为发布门禁

### 最小评估产物布局

- `.claude/evals/<feature>.md` 定义
- `.claude/evals/<feature>.log` 执行历史
- `docs/releases/<version>/eval-summary.md` 发布快照
