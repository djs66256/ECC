---
name: eval-harness
description: Claude Code 会话的正式评估框架，实现了评估驱动开发（EDD）原则
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Eval Harness 技能

一个用于 Claude Code 会话的正式评估框架，实现了评估驱动开发（EDD）原则。

## 何时激活

- 为 AI 辅助工作流配置评估驱动开发（EDD）
- 定义 Claude Code 中任务完成度的通过/失败标准
- 使用 pass@k 指标衡量 agent 的可靠性
- 为提示或 agent 的变更创建回归测试套件
- 比较不同模型版本间的 agent 性能

## 理念

评估驱动开发将评估视为"AI 开发的单元测试"：
- 在实现**之前**定义预期行为
- 在开发过程中持续运行评估
- 追踪每次变更的回归
- 使用 pass@k 指标衡量可靠性

## 评估类型

### 能力评估
测试 Claude 能否做到以前做不到的事情：
```markdown
[CAPABILITY EVAL: feature-name]
任务：描述 Claude 必须完成的目标
成功标准：
  - [ ] 标准 1
  - [ ] 标准 2
  - [ ] 标准 3
预期输出：描述预期的结果
```

### 回归评估
确保变更不会破坏现有功能：
```markdown
[REGRESSION EVAL: feature-name]
基线：SHA 或检查点名称
测试：
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
结果：X/Y 通过（之前为 Y/Y）
```

## 评估器类型

### 1. 基于代码的评估器
使用代码进行确定性验证：
```bash
# 验证文件是否包含预期模式
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# 验证测试是否通过
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# 验证构建是否成功
npm run build && echo "PASS" || echo "FAIL"
```

### 2. 基于模型的评估器
使用 Claude 对输出进行开放式评估：
```markdown
[MODEL GRADER PROMPT]
评估以下代码变更：
1. 是否解决了所陈述的问题？
2. 结构是否良好？
3. 是否处理了边界情况？
4. 错误处理是否恰当？

评分：1-5（1=差，5=优秀）
推理：[说明]
```

### 3. 人工评估器
标记为需要人工审查：
```markdown
[HUMAN REVIEW REQUIRED]
变更：描述变更内容
原因：为何需要人工审查
风险等级：低/中/高
```

## 指标

### pass@k
"在 k 次尝试中至少成功一次"
- pass@1：首次尝试成功率
- pass@3：在 3 次尝试内成功
- 典型目标：pass@3 > 90%

### pass^k
"所有 k 次试验均成功"
- 对可靠性要求更高
- pass^3：连续 3 次成功
- 用于关键路径

## 评估工作流

### 1. 定义（在编码之前）
```markdown
## EVAL DEFINITION: feature-xyz

### 能力评估
1. 能够创建新的用户账户
2. 能够验证电子邮件格式
3. 能够安全地对密码进行哈希处理

### 回归评估
1. 现有的登录功能仍然可用
2. 会话管理未发生变化
3. 登出流程完好无损

### 成功指标
- 能力评估的 pass@3 > 90%
- 回归评估的 pass^3 = 100%
```

### 2. 实现
编写代码以通过已定义的评估。

### 3. 评估
```bash
# 运行能力评估
[运行每个能力评估，记录 PASS/FAIL]

# 运行回归评估
npm test -- --testPathPattern="existing"

# 生成报告
```

### 4. 报告
```markdown
EVAL REPORT: feature-xyz
========================

能力评估：
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  总计：          3/3 通过

回归评估：
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  总计：          3/3 通过

指标：
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

状态：准备审查（READY FOR REVIEW）
```

## 集成模式

### 实现前
```
/eval define feature-name
```
在 `.claude/evals/feature-name.md` 创建评估定义文件

### 实现期间
```
/eval check feature-name
```
运行当前评估并报告状态

### 实现后
```
/eval report feature-name
```
生成完整的评估报告

## 评估存储

将评估存储在项目中：
```
.claude/
  evals/
    feature-xyz.md      # 评估定义
    feature-xyz.log     # 执行历史
    baseline.json       # 回归基线
```

## 最佳实践

1. **在编码之前定义评估**——强制清晰地思考成功标准
2. **频繁运行评估**——尽早发现回归
3. **长期追踪 pass@k**——监控可靠性趋势
4. **尽可能使用代码评估器**——确定性 > 概率性
5. **安全性需要人工审查**——永远不要完全自动化安全检查
6. **保持评估快速运行**——缓慢的评估不会被运行
7. **将评估与代码一起进行版本控制**——评估是一等公民

## pass@k 指南

- `pass@1`：直接可靠性
- `pass@3`：受控重试下的实际可靠性
- `pass^3`：稳定性测试（3 次执行均必须通过）

建议阈值：
- 能力评估：pass@3 >= 0.90
- 回归评估：对于发布关键路径，pass^3 = 1.00

## 评估反模式

- 过度调整提示以适配已知的评估示例
- 仅测量快乐路径的输出
- 在追求通过率的同时忽略成本和延迟漂移
- 允许不稳定的评估器进入发布关卡
