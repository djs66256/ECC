---
name: benchmark-optimization-loop
description: 当用户要求让某功能更快、尝试多种变体、运行递归优化、对延迟/吞吐量/成本进行基准测试，或通过重复测量测试选择最佳实现时使用。
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: benchmark-optimization-loop/SKILL.md
translated_at: 2026-06-22
---

# 基准测试优化循环 (Benchmark Optimization Loop)

使用此技能将"让它快 20 倍"或"尝试 50 次递归优化"之类的需求转化为一个有边界的、可测量的循环，从而真正改进系统。

## 必要基准 (Required Baseline)

在以下条件就绪之前，不要开始优化：

- 被优化的操作；
- 必须保持通过的正确性门控 (correctness gate)；
- 指标：墙钟时间 (wall time)、p95 延迟、行/秒、每次运行成本、内存、错误率；
- 当前基线 (baseline)；
- 搜索预算 (search budget)：最大变体数、最大时间、最大花费、最大数据影响。

如果用户要求一个不切实际的目标，保留其雄心，但让循环变得有边界且可衡量。

## 循环 (Loop)

1. 测量基线。
2. 根据证据识别瓶颈。
3. 生成变体 (variant)，每个变体只测试一个假设。
4. 使用相同的输入形态运行所有变体。
5. 拒绝未通过正确性、安全性或可重现性检查的变体。
6. 提升最快的安全变体。
7. 将获胜路径固化为脚本、命令、测试、配置或文档。
8. 重新运行基线和获胜者以确认差异。

## 变体表 (Variant Table)

按下表格式追踪变体：

```text
Variant | Hypothesis | Command | Time | Correct? | Notes
baseline | current path | npm run job | 120s | yes | stable
batch-500 | fewer round trips | npm run job -- --batch 500 | 42s | yes | winner
parallel-8 | more workers | npm run job -- --workers 8 | 31s | no | rate limited
```

## 递归搜索 (Recursive Search)

对于递归或超参数 (hyperparameter) 相关的工作：

- 将每次运行持久化到记录账本 (ledger) 中；
- 与之前被接受的获胜者进行比较，而不仅仅是与前一次运行比较；
- 保留一个预留集 (holdout) 或回放检查；
- 当以下任一情况发生时停止：改进幅度在噪声范围内、正确性测试失败、成本超出预算，或搜索开始改变的变量数量超过其可解释的范围。

使用"最佳可测量的安全变体 (best measured safe variant)"之类的措辞，而非"全局最优 (global optimum)"，除非搜索空间确实是穷举的。

## 提升门控 (Promotion Gate)

一个变体要成为新的默认方案，必须满足以下条件：

- 正确性测试通过；
- 性能差异可重复或有合理解释；
- 回滚路径清晰明确；
- 变更已记录在源码控制或可持续运行手册 (durable runbook) 中；
- 最终总结包含确切的命令和测量数据。
