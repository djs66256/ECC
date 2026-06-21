---
name: eval-harness
description: Claude Code 会话的正式评估框架，实现了评估驱动开发（EDD）原则
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Eval Harness 技能

Claude Code 会话的正式评估框架，实现了评估驱动开发（EDD）原则。

## 理念

评估驱动开发将评估视为"AI 开发的单元测试"：
- 在实现之前定义预期行为
- 在开发过程中持续运行评估
- 追踪每次变更的回归情况
- 使用 pass@k 指标测量可靠性

## 评估类型

### 能力评估
测试 Claude 能否完成之前无法做到的事情：
```markdown
[CAPABILITY EVAL: feature-name]
任务: 对 Claude 应达成目标的说明
成功标准:
  - [ ] 标准1
  - [ ] 标准2
  - [ ] 标准3
预期输出: 对预期结果的说明
```

### 回归评估
确认变更不会破坏现有功能：
```markdown
[REGRESSION EVAL: feature-name]
基线: SHA 或检查点名称
测试:
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
  - existing-test-3: PASS/FAIL
结果: X/Y 成功（之前为 Y/Y）
```

## 评估者类型

### 1. 基于代码的评估者
使用代码进行确定性检查：
```bash
# 检查文件是否包含预期模式
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"

# 检查测试是否通过
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"

# 检查构建是否成功
npm run build && echo "PASS" || echo "FAIL"
```

### 2. 基于模型的评估者
使用 Claude 评估自由格式的输出：
```markdown
[MODEL GRADER PROMPT]
请评估以下代码变更：
1. 是否解决了所描述的问题？
2. 是否结构清晰？
3. 是否处理了边界情况？
4. 错误处理是否得当？

评分: 1-5（1=差，5=优秀）
理由: [说明]
```

### 3. 人工评估者
标记以进行人工审核：
```markdown
[HUMAN REVIEW REQUIRED]
变更内容: 对变更内容的说明
理由: 需要人工审核的原因
风险等级: LOW/MEDIUM/HIGH
```

## 指标

### pass@k
"k 次尝试中至少成功 1 次"
- pass@1: 首次尝试的成功率
- pass@3: 3 次以内的成功率
- 一般目标: pass@3 > 90%

### pass^k
"k 次尝试全部成功"
- 更高可靠性的标准
- pass^3: 连续 3 次成功
- 用于关键路径

## 评估工作流

### 1. 定义（编码前）
```markdown
## 评估定义: feature-xyz

### 能力评估
1. 能够创建新用户账户
2. 能够验证邮箱格式
3. 能够安全地对密码进行哈希处理

### 回归评估
1. 现有登录功能继续正常工作
2. 会话管理未发生变更
3. 登出流程保持不变

### 成功指标
- 能力评估中 pass@3 > 90%
- 回归评估中 pass^3 = 100%
```

### 2. 实现
编写通过已定义评估的代码。

### 3. 评估
```bash
# 运行能力评估
[运行各项能力评估，记录 PASS/FAIL]

# 运行回归评估
npm test -- --testPathPattern="existing"

# 生成报告
```

### 4. 报告
```markdown
评估报告: feature-xyz
========================

能力评估:
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  整体:            3/3 成功

回归评估:
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  整体:            3/3 成功

指标:
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

状态: 审核准备就绪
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
生成完整的评估报告

## 评估的存储

在项目内存储评估：
```
.claude/
  evals/
    feature-xyz.md      # 评估定义
    feature-xyz.log     # 评估执行历史
    baseline.json       # 回归基线
```

## 最佳实践

1. **编码前定义评估** - 迫使自己明确思考成功标准
2. **频繁运行评估** - 尽早发现回归问题
3. **追踪 pass@k 随时间的变化** - 监控可靠性趋势
4. **尽可能使用基于代码的评估者** - 确定性优于概率性
5. **安全相关交给人审核** - 不要完全自动化安全检查
6. **保持评估快速执行** - 慢的评估不会被运行
7. **将评估与代码一起进行版本管理** - 评估是一等产物

## 示例：添加认证功能

```markdown
## EVAL: add-authentication

### 阶段 1: 定义（10分钟）
能力评估:
- [ ] 用户可以通过邮箱/密码注册
- [ ] 用户可以使用有效凭据登录
- [ ] 无效凭据会被拒绝并返回适当错误
- [ ] 会话在页面重新加载后持续有效
- [ ] 登出可以清除会话

回归评估:
- [ ] 公开路由仍然可访问
- [ ] API 响应未发生变更
- [ ] 数据库模式保持兼容

### 阶段 2: 实现（时间可变）
[编写代码]

### 阶段 3: 评估
运行: /eval check add-authentication

### 阶段 4: 报告
评估报告: add-authentication
==============================
能力: 5/5 成功（pass@3: 100%）
回归: 3/3 成功（pass^3: 100%）
状态: 可发布
```
