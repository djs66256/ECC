---
name: eval-harness
description: 基于评估驱动开发（EDD）原则，为 Claude Code 会话提供正式评估框架
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Eval Harness Skill（评估工具技能）

基于评估驱动开发（eval-driven development，EDD）原则，为 Claude Code 会话提供正式评估框架。

## 何时激活

- 为 AI 驱动的工作流设置评估驱动开发（EDD）时
- 为 Claude Code 任务完成定义通过/失败标准时
- 使用 pass@k 指标衡量 agent 可靠性时
- 为 prompt 或 agent 变更创建回归测试套件时
- 在不同模型版本间对 agent 性能进行基准测试时

## 核心理念

评估驱动开发将 eval 视为"AI 开发的单元测试"：
- 在实现之**前**定义预期行为
- 在开发过程中持续运行 eval
- 监控每次变更带来的回归问题
- 使用 pass@k 指标衡量可靠性

## Eval 类型

### Capability Eval（能力评估）
测试 Claude 是否能完成之前无法完成的任务：
```markdown
[CAPABILITY EVAL: feature-name]
任务：描述 Claude 需要完成的事项
成功标准：
  - [ ] 标准 1
  - [ ] 标准 2
  - [ ] 标准 3
预期输出：描述预期结果
```

### Regression Eval（回归评估）
确保变更不会破坏现有功能：
```markdown
[REGRESSION EVAL: feature-name]
基线：SHA 或 checkpoint 名称
测试：
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
结果：X/Y 通过（之前 Y/Y）
```

## 评分器类型

### 1. Code-Based Grader（基于代码的评分器）
使用代码进行确定性检查：
```bash
# 检查文件是否包含预期模式
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# 检查测试是否通过
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# 检查构建是否成功
npm run build && echo "PASS" || echo "FAIL"
```

### 2. Model-Based Grader（基于模型的评分器）
使用 Claude 评估开放式输出：
```markdown
[MODEL GRADER PROMPT]
评估以下代码变更：
1. 是否解决了指定问题？
2. 结构是否良好？
3. 是否处理了边缘情况（edge case）？
4. 错误处理是否得当？

评分：1-5（1=差，5=优秀）
理由：[说明]
```

### 3. Human Grader（人工评分器）
标记需要人工审核：
```markdown
[HUMAN REVIEW REQUIRED]
变更：变更内容说明
原因：为何需要人工审核
风险等级：低/中/高
```

## 指标

### pass@k
"k 次尝试中至少一次成功"
- pass@1：首次尝试成功率
- pass@3：3 次尝试中成功
- 典型目标：pass@3 > 90%

### pass^k
"所有 k 次尝试均成功"
- 对可靠性要求更高的标准
- pass^3：连续 3 次成功
- 用于关键路径

## Eval 工作流

### 1. 定义（编码前）
```markdown
## EVAL DEFINITION: feature-xyz

### Capability Eval（能力评估）
1. 可以创建新用户账户
2. 可以验证邮箱格式
3. 可以安全地哈希密码

### Regression Eval（回归评估）
1. 现有登录功能仍可用
2. 会话管理未变动
3. 登出流程完好

### 成功指标
- capability eval 的 pass@3 > 90%
- regression eval 的 pass^3 = 100%
```

### 2. 实现
编写代码以通过已定义的 eval。

### 3. 评估
```bash
# 运行 capability eval
[运行每个 capability eval，记录 PASS/FAIL]

# 运行 regression eval
npm test -- --testPathPattern="existing"

# 生成报告
```

### 4. 报告
```markdown
EVAL REPORT: feature-xyz
========================

Capability Eval（能力评估）:
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  总体：           3/3 通过

Regression Eval（回归评估）:
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  总体：           3/3 通过

指标:
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

状态：待审查
```

## 集成模式

### 实现前
```
/eval define feature-name
```
在 `.claude/evals/feature-name.md` 位置创建 eval 定义文件

### 实现中
```
/eval check feature-name
```
运行现有 eval 并报告状态

### 实现后
```
/eval report feature-name
```
生成完整 eval 报告

## Eval 存储

将 eval 存放在项目中：
```
.claude/
  evals/
    feature-xyz.md      # Eval 定义
    feature-xyz.log     # Eval 运行历史
    baseline.json       # 回归基线
```

## 最佳实践

1. **编码前定义 eval** — 迫使你清晰思考成功标准
2. **频繁运行 eval** — 尽早发现回归问题
3. **持续追踪 pass@k** — 观察可靠性趋势
4. **尽可能使用 code grader（代码评分器）** — 确定性优于概率性
5. **安全性需人工审核** — 绝不完全自动化安全审查
6. **保持 eval 快速** — 慢的 eval 不会被运行
7. **对 eval 进行版本管理** — eval 是一等公民组件

## 示例：添加身份验证

```markdown
## EVAL: add-authentication

### 阶段 1：定义（10 分钟）
Capability Eval（能力评估）：
- [ ] 用户可以使用邮箱/密码注册
- [ ] 用户可以使用有效凭据登录
- [ ] 无效凭据应被拒绝并返回适当错误
- [ ] 会话在页面重新加载后保持持久
- [ ] 登出可清除会话

Regression Eval（回归评估）：
- [ ] 公开路由仍可访问
- [ ] API 响应未变更
- [ ] 数据库模式兼容

### 阶段 2：实现（时间不定）
[编写代码]

### 阶段 3：评估
运行：/eval check add-authentication

### 阶段 4：报告
EVAL REPORT: add-authentication
==============================
Capability：5/5 通过 (pass@3: 100%)
Regression：3/3 通过 (pass^3: 100%)
状态：发布
```

## Product Eval（产品评估，v1.8）

当行为质量无法仅通过单元测试捕捉时，使用产品级 eval。

### 评分器类型

1. Code grader（代码评分器，确定性断言）
2. Rule grader（规则评分器，正则/模式约束）
3. Model grader（模型评分器，LLM-as-judge 评估细则）
4. Human grader（人工评分器，针对模糊输出的人工判定）

### pass@k 指南

- `pass@1`：直接可靠性
- `pass@3`：受控重试下的实际可靠性
- `pass^3`：稳定性测试（3 次运行全部通过）

建议阈值：
- Capability eval（能力评估）：pass@3 >= 0.90
- Regression eval（回归评估）：发布关键路径的 pass^3 = 1.00

### Eval 反模式

- 将 prompt 过度拟合到已知 eval 样本上
- 仅测量快乐路径（happy-path）输出
- 追求通过率时忽略成本和延迟漂移
- 在发布关口允许不稳定的评分器

### 最小 Eval 组件布局

- `.claude/evals/<feature>.md` — 定义
- `.claude/evals/<feature>.log` — 运行历史
- `docs/releases/<version>/eval-summary.md` — 发布快照
