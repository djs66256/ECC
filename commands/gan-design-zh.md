---
description: 以前端或视觉工作为目标，运行生成器/评估器设计循环，支持有限迭代与评分。
translated_from: gan-design.md
translated_at: 2026-06-21
---

从 $ARGUMENTS 中解析以下参数：
1. `brief` — 用户对要创建的设计的描述
2. `--max-iterations N` —（可选项，默认 10）最大设计-评估循环次数
3. `--pass-threshold N` —（可选项，默认 7.5）通过所需的加权分数（设计模式默认值更高）

## GAN 风格设计框架 (GAN-Style Design Harness)

一个专注于前端设计质量的双代理循环（生成器 + 评估器）。无需规划器——需求简报本身就是规格说明。

这与 Anthropic 在前端设计实验中使用的模式相同，他们在该实验中实现了创造性突破，例如使用 CSS 透视 (CSS perspective) 和门廊导航 (doorway navigation) 的 3D 荷兰艺术博物馆。

### 设置 (Setup)
1. 创建 `gan-harness/` 目录
2. 将需求简报直接写入 `gan-harness/spec.md`
3. 编写一份以设计为中心的 `gan-harness/eval-rubric.md`，在 Design Quality（设计质量）和 Originality（原创性）上给予额外权重

### 设计专属评估量规 (Design-Specific Eval Rubric)
```markdown
### Design Quality (weight: 0.35)
### Originality (weight: 0.30)
### Craft (weight: 0.25)
### Functionality (weight: 0.10)
```

注意：原创性权重更高（0.30 vs 0.20），以推动创造性突破。功能性权重较低，因为设计模式侧重于视觉质量。

### 循环 (Loop)
与 `/project:gan-build` 第 2 阶段相同，但：
- 跳过规划器
- 使用以设计为中心的评估量规
- 生成器 (Generator) 提示更强调视觉质量而非功能完整性
- 评估器 (Evaluator) 提示更强调"这个能赢得设计奖吗？"而非"所有功能都正常吗？"

### 与 gan-build 的关键区别 (Key Difference from gan-build)
生成器被告知："你的**首要目标**是视觉卓越。一个令人惊艳的半成品应用胜过功能完整但丑陋的应用。勇于追求创造性飞跃——不寻常的布局、自定义动画、独特的色彩搭配。"
