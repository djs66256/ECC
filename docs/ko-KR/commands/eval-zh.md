---
translated_from: eval.md
translated_at: 2026-06-21
---

# Eval 命令

管理基于评估的开发工作流。

## 使用方法

`/eval [define|check|report|list|clean] [feature-name]`

## 定义评估

`/eval define feature-name`

创建新的评估定义：

1. 在 `.claude/evals/feature-name.md` 生成模板：

```markdown
## EVAL: feature-name
Created: $(date)

### Capability Evals（能力评估）
- [ ] [对功能 1 的描述]
- [ ] [对功能 2 的描述]

### Regression Evals（回归评估）
- [ ] [原有行为 1 仍然正常]
- [ ] [原有行为 2 仍然正常]

### Success Criteria（成功标准）
- capability eval 需 pass@3 > 90%
- regression eval 需 pass^3 = 100%
```

2. 引导用户输入具体标准

## 检查评估

`/eval check feature-name`

针对功能运行评估：

1. 从 `.claude/evals/feature-name.md` 读取评估定义
2. 对每个 capability eval：
   - 尝试验证标准
   - 记录 PASS/FAIL
   - 将尝试记录到 `.claude/evals/feature-name.log`
3. 对每个 regression eval：
   - 运行相关测试
   - 与基线进行比较
   - 记录 PASS/FAIL
4. 报告当前状态：

```
EVAL CHECK: feature-name
========================
Capability: X/Y passing
Regression: X/Y passing
Status: IN PROGRESS / READY
```

## 评估报告

`/eval report feature-name`

生成全面的评估报告：

```
EVAL REPORT: feature-name
=========================
Generated: $(date)

CAPABILITY EVALS
----------------
[eval-1]: PASS (pass@1)
[eval-2]: PASS (pass@2) - 需要重试
[eval-3]: FAIL - 参见备注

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
[问题、边界情况或观察结果]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 列出评估

`/eval list`

显示所有评估定义：

```
EVAL DEFINITIONS
================
feature-auth      [3/5 passing] IN PROGRESS
feature-search    [5/5 passing] READY
feature-export    [0/4 passing] NOT STARTED
```

## 参数

$ARGUMENTS:
- `define <name>` - 创建新的评估定义
- `check <name>` - 运行并检查评估
- `report <name>` - 生成完整报告
- `list` - 显示所有评估
- `clean` - 清理旧评估日志（保留最近 10 次运行记录）
