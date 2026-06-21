---
description: 针对实现任务，执行带有限迭代和评分的生成器/评估器构建循环。
translated_from: gan-build.md
translated_at: 2026-06-21
---

$ARGUMENTS 中解析以下参数:
1. `brief` — 用户对构建目标的一行描述
2. `--max-iterations N` — （可选，默认 15）生成器-评估器（Generator-Evaluator）循环的最大次数
3. `--pass-threshold N` — （可选，默认 7.0）通过所需的加权分数
4. `--skip-planner` — （可选）跳过规划器，假定 spec.md 已存在
5. `--eval-mode MODE` — （可选，默认 "playwright"）可选值: playwright, screenshot, code-only

## GAN 风格构建框架 (GAN-Style Harness Build)

此命令编排一个三智能体构建循环，灵感来源于 Anthropic 于 2026 年 3 月提出的框架设计论文。

### 阶段 0: 设置 (Phase 0: Setup)
1. 在项目根目录创建 `gan-harness/` 目录
2. 创建子目录: `gan-harness/feedback/`、`gan-harness/screenshots/`
3. 如果 git 尚未初始化，则进行初始化
4. 记录开始时间与配置

### 阶段 1: 规划 (Phase 1: Planning)（规划器智能体）
如果未设置 `--skip-planner`:
1. 通过 Task 工具使用用户提供的 brief 启动 `gan-planner` 智能体
2. 等待生成 `gan-harness/spec.md` 和 `gan-harness/eval-rubric.md`
3. 向用户显示规格概要
4. 进入阶段 2

### 阶段 2: 生成器-评估器循环 (Phase 2: Generator-Evaluator Loop)
```
iteration = 1
while iteration <= max_iterations:

    # 生成
    通过 Task 工具启动 gan-generator 智能体:
    - 读取 spec.md
    - iteration > 1 时: 读取 feedback/feedback-{iteration-1}.md
    - 构建/改进应用程序
    - 确认开发服务器正在运行
    - 提交变更

    # 等待生成器完成

    # 评估
    通过 Task 工具启动 gan-evaluator 智能体:
    - 读取 eval-rubric.md 和 spec.md
    - 测试在线应用程序（模式: playwright/screenshot/code-only）
    - 根据评估标准进行评分
    - 将反馈写入 feedback/feedback-{iteration}.md

    # 等待评估器完成

    # 分数检查
    读取 feedback/feedback-{iteration}.md
    提取加权总分

    if score >= pass_threshold:
        记录 "在第 {iteration} 次迭代中以 {score} 分通过"
        中断

    if iteration >= 3 且最近 2 次迭代分数无改善:
        记录 "检测到平台期 — 提前停止"
        中断

    iteration += 1
```

### 阶段 3: 总结 (Phase 3: Summary)
1. 读取所有反馈文件
2. 显示最终分数与迭代历史
3. 显示分数变化趋势: `iteration 1: 4.2 → iteration 2: 5.8 → ... → iteration N: 7.5`
4. 列出最终评估中遗留的问题
5. 报告总耗时与预估成本

### 输出 (Output)

```markdown
## GAN 构建框架报告 (GAN Harness Build Report)

**Brief:** [原始提示]
**结果:** PASS/FAIL
**迭代次数:** N / max
**最终分数:** X.X / 10

### 分数变化趋势
| Iter | Design | Originality | Craft | Functionality | Total |
|------|--------|-------------|-------|---------------|-------|
| 1 | ... | ... | ... | ... | X.X |
| 2 | ... | ... | ... | ... | X.X |
| N | ... | ... | ... | ... | X.X |

### 遗留问题
- [来自最终评估的问题]

### 已创建的文件
- gan-harness/spec.md
- gan-harness/eval-rubric.md
- gan-harness/feedback/feedback-001.md ～ feedback-NNN.md
- gan-harness/generator-state.md
- gan-harness/build-report.md
```

完整报告将写入 `gan-harness/build-report.md`。
