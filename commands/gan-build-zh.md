---
description: 运行生成器/评估器构建循环，用于实现任务，支持有限迭代和评分。
translated_from: gan-build.md
translated_at: 2026-06-21
---

从 $ARGUMENTS 中解析以下参数：
1. `brief` — 用户对构建内容的一行描述
2. `--max-iterations N` — （可选，默认 15）生成器-评估器最大循环次数
3. `--pass-threshold N` — （可选，默认 7.0）通过所需的加权评分
4. `--skip-planner` — （可选）跳过规划器，假设 spec.md 已存在
5. `--eval-mode MODE` — （可选，默认 "playwright"）可选值：playwright、screenshot、code-only

## GAN 风格构建框架 (GAN-Style Harness Build)

该命令编排一个三智能体构建循环，灵感来源于 Anthropic 2026 年 3 月的框架设计论文 (harness design paper)。

### 阶段 0：环境准备 (Setup)
1. 在项目根目录创建 `gan-harness/` 目录
2. 创建子目录：`gan-harness/feedback/`、`gan-harness/screenshots/`
3. 如果尚未初始化 git，则进行初始化
4. 记录开始时间和配置信息

### 阶段 1：规划（规划智能体）
除非设置了 `--skip-planner`：
1. 通过 Task 工具启动 `gan-planner` 智能体，传入用户的需求描述
2. 等待其生成 `gan-harness/spec.md` 和 `gan-harness/eval-rubric.md`
3. 向用户显示规格摘要
4. 进入阶段 2

### 阶段 2：生成器-评估器循环
```
iteration = 1
while iteration <= max_iterations:

    # 生成
    通过 Task 工具启动 gan-generator 智能体：
    - 读取 spec.md
    - 如果 iteration > 1：读取 feedback/feedback-{iteration-1}.md
    - 构建/改进应用程序
    - 确保开发服务器正在运行
    - 提交变更

    # 等待生成器完成

    # 评估
    通过 Task 工具启动 gan-evaluator 智能体：
    - 读取 eval-rubric.md 和 spec.md
    - 测试运行中的应用程序（模式：playwright/screenshot/code-only）
    - 根据评估标准评分
    - 将反馈写入 feedback/feedback-{iteration}.md

    # 等待评估器完成

    # 检查评分
    读取 feedback/feedback-{iteration}.md
    提取加权总分

    if score >= pass_threshold:
        记录 "在第 {iteration} 次迭代中以 {score} 分通过"
        跳出循环

    if iteration >= 3 且评分在过去 2 次迭代中未有提升:
        记录 "检测到平台期 (PLATEAU) — 提前停止"
        跳出循环

    iteration += 1
```

### 阶段 3：总结
1. 读取所有反馈文件
2. 显示最终评分和迭代历史
3. 展示评分进展：`第 1 次迭代: 4.2 → 第 2 次迭代: 5.8 → ... → 第 N 次迭代: 7.5`
4. 列出最终评估中遗留的问题
5. 报告总用时和预估成本

### 输出

```markdown
## GAN 构建框架报告 (GAN Harness Build Report)

**需求描述 (Brief):** [原始提示]
**结果 (Result):** 通过/失败
**迭代次数 (Iterations):** N / 最大
**最终评分 (Final Score):** X.X / 10

### 评分进展 (Score Progression)
| 迭代 | 设计 | 原创性 | 工艺 | 功能 | 总分 |
|------|------|--------|------|------|------|
| 1 | ... | ... | ... | ... | X.X |
| 2 | ... | ... | ... | ... | X.X |
| N | ... | ... | ... | ... | X.X |

### 遗留问题
- [最终评估中发现的任何问题]

### 已创建的文件
- gan-harness/spec.md
- gan-harness/eval-rubric.md
- gan-harness/feedback/feedback-001.md 至 feedback-NNN.md
- gan-harness/generator-state.md
- gan-harness/build-report.md
```

将完整报告写入 `gan-harness/build-report.md`。
