---
description: 针对前端或视觉工作，执行有限迭代和评分机制的生成器/评估器设计循环。
translated_from: gan-design.md
translated_at: 2026-06-21
---

从 $ARGUMENTS 解析以下内容：
1. `brief` — 用户对要创建的设计的描述
2. `--max-iterations N` — （可选，默认10）设计-评估循环的最大次数
3. `--pass-threshold N` — （可选，默认7.5）通过的加权分数（针对设计默认值较高）

## GAN 风格设计框架（GAN Style Design Harness）

专注于前端设计质量的双代理循环（生成器 Generator + 评估器 Evaluator）。无需规划器 — 简报本身就是规范。

这与 Anthropic 在前端设计实验中使用的模式相同，曾产生过诸如通过 CSS 透视和门道导航实现的 3D 荷兰美术馆（3D Dutch Museum）这样的创意突破。

### 设置（Setup）

1. 创建 `gan-harness/` 目录
2. 将简报直接写入 `gan-harness/spec.md`
3. 编写设计专用的 `gan-harness/eval-rubric.md`，为 Design Quality 和 Originality 增加额外权重

### 设计专用的评估评分准则（Design-Specific Evaluation Rubric）

```markdown
### Design Quality（重み: 0.35）
### Originality（重み: 0.30）
### Craft（重み: 0.25）
### Functionality（重み: 0.10）
```

注意：Originality 的权重较高（0.30 vs 0.20），以促进创意突破。Functionality 权重较低，因为设计模式专注于视觉质量。

### 循环（Loop）

与 `/project:gan-build` 的第 2 阶段相同，但有以下区别：

- 跳过规划器（Planner）
- 使用设计专用的评分准则
- 生成器提示更强调视觉质量而非功能完整性
- 评估器提示更强调"能否获得设计奖？"而非"所有功能是否正常运行？"

### 与 gan-build 的主要区别

生成器会被指示如下："你的首要目标是视觉卓越性。一个惊艳但半完成的应用，胜过功能齐全但外观糟糕的应用。追求创意飞跃 — 非传统的布局、自定义动画、独特的配色方案。"
