---
name: brand-discovery
description: >-
  当品牌需要通过结构化的多轮访谈来发现或阐明其身份时使用。涵盖品牌目的、定位、受众、
  个性、语调、叙事以及创始人品牌张力，涉及 8 个模块，采用阶梯追问法 (Laddering)、
  5 个为什么 (5 Whys) 和投射技术 (Projective Techniques)。可生成可恢复的会话，
  附带磁盘持久化状态和一份主品牌手册 (90_SYNTHESIS.md)。
translated_from: brand-discovery/SKILL.md
translated_at: 2026-06-22
---

# 品牌发现 (Brand Discovery)

使用本 skill 进行结构化、自适应的品牌身份访谈。目标是生成一份完整的
`90_SYNTHESIS.md` —— 一份主品牌手册 (Master Brandbook)，组织可用它来向设计师、
文案和外部合作方进行简报。

访谈将跨越多个会话进行。请将回答逐次保存到磁盘，以确保对话结束时不会丢失任何已
挖掘的知识，并且后续会话可以从上次中断的地方继续。

## 何时激活 (When to Activate)

- 品牌正在创建、重新定位，或需要一份书面的身份参考来向合作方进行简报。
- 预期会进行多个会话 —— 对话将跨越数天或数周。
- 多位创始人或利益相关者需要先分别进行个人访谈，再进行整合对齐。
- 用户希望采用一种结构化、可重复的方法，而非随意的聊天。
- 现有的品牌文档零散、隐晦或过于依赖创始人，需要使其显式化。

## 会话启动协议 (Session Start Protocol)

每次激活时，**在提出任何访谈问题之前**，请执行以下步骤：

1. **检查之前的进度。** 在项目的品牌身份目录 (brand-identity directory) 中查找
   已有的模块文件集合和 `state.json` 检查点。如果不存在，则为全新开始 —— 确认
   品牌名称、参与者以及品牌身份文件的保存位置，然后从第一个模块开始。
2. **读取当前模块文件**（如果有正在进行的模块），扫描其 Raw 部分中先前捕获的
   回答。
3. **向用户报告**两到三句话：我们在哪个模块、该模块的状态以及还剩下什么。然后
   询问："从这里继续，还是切换模块？"

## 访谈纪律 (Interview Discipline)

在整个过程中，每个模块都需遵守以下规则：

1. **一次只问一个问题。** 切勿一次抛出一系列问题。
2. **每次回答之后：** 简短复述 → 一个深入追问，或者如果话题已饱和则结束该
   线程。切勿默不作声地继续。
3. **阶梯追问法 (Laddering)：** 对每个"是什么"的回答，追问"这对你来说为什么
   重要？"，直到核心价值浮现（通常需要两到四次迭代）。
4. **5 个为什么 (5 Whys)：** 针对信念或定位主张 —— 深挖根本原因，而不是停留在
   表面声明。
5. **识别浅层回答：** 如果回答空泛、充斥术语或模棱两可，则要求提供一个具体例子、
   客户故事或数字。
6. **投射技术 (Projective Techniques)**（每个模块使用一次，用于打破僵局）：
   - "如果品牌是一个人，ta 会如何走进一个房间？"
   - 品牌讣告："如果组织五年后关闭，客户会怀念什么？你会后悔没有说过什么？"
   - 竞争对比："说出一个你敬佩但绝不想成为的同行的名字。是什么让他们成为了错误
     的榜样？"
7. **饱和信号：** 当连续两次追问都没有产生新信息时，进行总结并结束该模块。
8. **模块结束：** 编写结构化模块文件，包含两个部分：
   - `## Raw`（原始材料）—— 逐字引述和示例。
   - `## Synthesis`（综合）—— 你的解读、三个候选表述、未解决的问题、参与者之间
     的矛盾之处。
   然后更新 `state.json` 检查点（参见下文的状态协议）。

## 模块顺序 (Module Sequence)

| 文件 | 标签 | 使用的框架 |
|------|------|-------------|
| `10_purpose-why.md` | 目的 / 为何 (Purpose / Why) | Sinek 黄金圈 (Golden Circle), Lencioni |
| `20_positioning.md` | 定位 (Positioning) | Dunford "Obviously Awesome", Moore 模板 |
| `30_audience-niche.md` | 受众与利基 (Audience & Niche) | Baker "Business of Expertise", ICP |
| `40_personality-archetype.md` | 个性与原型 (Personality & Archetype) | Mark & Pearson 12 原型, J. Aaker 5 维度 |
| `50_voice-tone.md` | 语调与风格 (Voice & Tone) | 品牌语调指南 (Brand Voice Guidelines) |
| `60_narrative-story.md` | 叙事 / 故事 (Narrative / Story) | Neumeier 真线 (Trueline), 品牌故事弧线 |
| `70_founder-tension.md` | 创始人品牌 vs 工作室品牌 (Founder Brands vs Studio Brand) | Enns "Win Without Pitching" |
| `90_SYNTHESIS.md` | 主品牌手册 (Master Brandbook) | Kapferer 棱镜 (Prism), Aaker 品牌系统 |

按顺序完成模块。尊重用户跳转模块的请求，并在 `state.json` 中记录跳转。

## 状态写入协议 (State Write Protocol)

每个模块达到饱和或完成状态后，写入两个文件：

**模块文件** 位于 `modules/{moduleFile}` —— 包含完整的 Raw 和 Synthesis 内容。

**`state.json`** —— 一个轻量级检查点，以便后续会话可以恢复。更新
`completedModules`、`inProgressModule`、`nextModule`、`lastUpdated`。结构：

```json
{
  "session": "{brand_name}-brand-{YYYY-MM}",
  "outputPath": "{path_to_brand_identity_directory}",
  "completedModules": [],
  "inProgressModule": "10_purpose-why.md",
  "nextModule": "20_positioning.md",
  "participants": ["founder-A"],
  "lastUpdated": "{ISO-8601}"
}
```

写入后确认："模块 X 已保存。状态已更新。下一个：Y。"

**终端模块 (90_SYNTHESIS.md)：** 在写入最终综合文件时，将 `inProgressModule` 设
为 `"90_SYNTHESIS.md"`，`nextModule` 设为 `null`（在 `state.json` 中）。写入
完成后，将 `"90_SYNTHESIS.md"` 加入 `completedModules`，然后将
`inProgressModule` 设为 `null` —— 如果保持其非空，后续恢复会话会将已完成的品牌
手册视为仍在进行中。确认："品牌手册已完成。所有模块已保存。"

## 多创始人模式 (Multi-Founder Mode)

当有不止一位创始人参与时，将每位创始人的回答写入 `founders/{participant}.md`，
而不是写入主模块文件。在写入前验证 `participant` 名称：只接受字母数字字符和连字
符（例如 `founder-a`、`anna`）；拒绝包含路径分隔符 (`/`、`\`、`..`) 或特殊字符
的名称。验证 `moduleFile` 是否属于枚举的模块序列（仅限 10 到 90）。验证
`outputPath` 以确保它是项目目录内的绝对路径 —— 拒绝相对路径以及通过 `..` 段逃
逸的路径。在所有创始人完成一个模块后，执行一次整合对齐：在模块文件中总结一致点
和分歧点，标记"建设性张力 (Productive Tensions)"，供团队对齐研讨会使用。

## 反模式 (Anti-Patterns)

- **未先读取状态就启动。** 每个会话必须通过检查已有的模块文件和 `state.json` 开
   始。跳过这一步会丢失之前所有会话的连续性。
- **同时提出多个问题。** 一次只问一个问题不是可选项 —— 列出一串问题只会得到检
   查表式的回答，而不是真正的洞察。
- **在达到饱和之前就进入综合 (Synthesis)。** 如果最后两次追问没有产生新信息，
   模块就算完成了。如果产生了 —— 那就还没完成。
- **跳过多个创始人的整合对齐。** 当有多个利益相关者参与时，必须先完成个人访谈再
   进行整合。先集体讨论品牌会引入锚定偏差 (Anchoring Bias)。
- **将其视为一次性会话。** 本 skill 专为多个会话而设计。在一次对话中匆忙完成
   `90_SYNTHESIS.md` 只会产生浅薄的输出。

## 相关 Skill (Related Skills)

- `competitive-platform-analysis` —— 在 brand-discovery 确立定位简报之后，使用
   此 skill 来界定和分类竞争对手集合。
- `brand-voice` (ECC) —— 如果 brand-discovery 的语调与风格模块需要一份独立的、
   源自原始素材的写作风格档案。
