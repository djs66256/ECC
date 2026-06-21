# Eval 命令

管理面向评估（eval）的开发工作流。

## 用法

`/eval [define|check|report|list] [nombre-feature]`

## 定义评估（Define Eval）

`/eval define nombre-feature`

创建新的评估定义：

1. 使用模板创建 `.claude/evals/nombre-feature.md`：

```markdown
## EVAL: nombre-feature
Created: $(date)

### Capability Evals
- [ ] [能力 1 描述]
- [ ] [能力 2 描述]

### Regression Evals
- [ ] [现有行为 1 仍正常工作]
- [ ] [现有行为 2 仍正常工作]

### Success Criteria
- pass@3 > 90% 用于 capability evals
- pass^3 = 100% 用于 regression evals
```

2. 要求用户填写具体标准

## 检查评估（Check Eval）

`/eval check nombre-feature`

执行某个功能（feature）的评估：

1. 从 `.claude/evals/nombre-feature.md` 读取评估定义
2. 对每个 capability eval：
   - 尝试验证标准
   - 记录 PASS/FAIL
   - 将尝试结果保存到 `.claude/evals/nombre-feature.log`
3. 对每个 regression eval：
   - 执行相关测试
   - 与基线比较
   - 记录 PASS/FAIL
4. 报告当前状态：

```
EVAL CHECK: nombre-feature
========================
Capability: X/Y 通过
Regression: X/Y 通过
状态：进行中 / 就绪
```

## 评估报告（Eval Report）

`/eval report nombre-feature`

生成全面的评估报告：

```
EVAL REPORT: nombre-feature
=========================
Generated: $(date)

CAPABILITY EVALS
----------------
[eval-1]: PASS (pass@1)
[eval-2]: PASS (pass@2) - 需要重试
[eval-3]: FAIL - 请查看备注

REGRESSION EVALS
----------------
[test-1]: PASS
[test-2]: PASS
[test-3]: PASS

METRICS
-------
Capability pass@1: 67%
Capability pass@3: 100%
Regression pass^3: 100%

NOTES
-----
[任何问题、边界情况或观察]

RECOMMENDATION
--------------
[发布 / 需要改进 / 阻塞]
```

## 列出评估（List Evals）

`/eval list`

显示所有评估定义：

```
EVAL DEFINITIONS
================
feature-auth      [3/5 通过] 进行中
feature-search    [5/5 通过] 就绪
feature-export    [0/4 通过] 未开始
```

## 参数

$ARGUMENTS:
- `define <nombre>` - 创建新的评估定义
- `check <nombre>` - 执行并验证评估
- `report <nombre>` - 生成完整报告
- `list` - 显示所有评估
- `clean` - 删除旧的评估日志（保留最近 10 次执行记录）
