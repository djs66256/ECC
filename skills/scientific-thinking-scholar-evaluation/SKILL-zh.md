---
name: scholar-evaluation
description: 对论文、提案、文献综述、方法章节、证据质量、引用支撑及研究写作反馈进行结构化学术工作评估。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 学术评估

使用此技能通过可重复的评估标准来评估学术或科学工作。

## 何时使用

- 审阅研究论文、提案、论文章节或文献综述时。
- 检查论点是否有引用证据支撑时。
- 评估方法论、研究设计、分析或局限性时。
- 比较两篇或多篇论文的质量或相关性时。
- 为修改提供结构化反馈时。

## 评估范围

首先确定待评估物件的类型：

- 实证研究论文
- 理论性论文
- 技术报告
- 系统性或叙述性文献综述
- 研究提案
- 学位论文或博士论文章节
- 会议摘要或短论文

然后选择评估范围：

- **全面评估 (comprehensive)**：涵盖所有评估维度
- **定向评估 (targeted)**：仅评估一至两个维度，例如方法或引用
- **比较评估 (comparative)**：使用同一评估标准对多篇工作打分排序

## 评估标准 (Rubric)

每个适用维度按 1 至 5 分打分：

- 5：优秀；清晰、严谨、可发表
- 4：良好；需小幅改进
- 3：合格；存在明显差距但可用
- 2：薄弱；需大幅修改
- 1：差；存在重大有效性或清晰度问题

对于不适用的维度使用 `N/A`。

### 1. 问题与研究问题 (Problem and Research Question)

- 问题是否清晰且具体？
- 贡献是否有意义？
- 范围和假设是否明确？
- 研究问题是否与声称的贡献匹配？

### 2. 文献与背景 (Literature and Context)

- 是否涵盖了相关的先前工作？
- 是否进行了综合梳理，而非仅仅列出文献？
- 研究空白是否被准确识别？
- 近期文献与基础文献是否平衡？

### 3. 方法论 (Methodology)

- 方法是否能回答研究问题？
- 设计选择是否有充分理由？
- 变量、数据集、参与者或材料是否描述清楚？
- 其他研究者能否复现该工作？
- 是否承认了伦理和实际约束？

### 4. 数据与证据 (Data and Evidence)

- 数据来源是否可信且合适？
- 样本量或语料覆盖面是否充分？
- 纳入、排除和预处理决策是否已记录？
- 是否讨论了缺失数据和偏差风险？

### 5. 分析 (Analysis)

- 统计、定性或计算方法是否合适？
- 基线和对照是否公平？
- 必要时是否包含了不确定性、敏感性或稳健性检验？
- 是否考虑了替代解释？

### 6. 结果与解释 (Results and Interpretation)

- 结果是否清晰呈现？
- 结论是否未超出证据范围？
- 图表和指标是否易于理解？
- 阴性或零结果是否被诚实对待？

### 7. 局限性与有效性威胁 (Limitations and Threats to Validity)

- 局限性是否具体而非泛泛而谈？
- 是否讨论了内部、外部、构念和结论有效性风险？
- 论文是否区分了推测与被证明的结果？

### 8. 写作与结构 (Writing and Structure)

- 论证是否易于理解？
- 章节是否围绕研究问题组织？
- 定义和符号是否清晰？
- 语气是否精确且具有学术性？

### 9. 引用 (Citations)

- 引用的论文是否支持其所关联的论点？
- 是否尽可能使用了原始来源？
- 综述类文献是否被标注为综述？
- 预印本是否被标注为预印本？
- 引用元数据和链接是否正确？

## 审阅流程 (Review Process)

1. 阅读摘要、引言、图表和结论，了解所声称的贡献。
2. 阅读方法和结果部分，评估证据质量。
3. 对照引用的来源，核查最强的论点。
4. 对每个适用维度进行打分。
5. 将关键阻碍因素与修改建议分开。
6. 最后给出具体的下一步修改意见。

## 输出模板 (Output Template)

```markdown
# Scholar Evaluation: <Artifact>

## Overall Assessment

- Overall score: <1-5 or N/A>
- Confidence: <high | medium | low>
- Summary: <3-5 sentences>

## Dimension Scores

| Dimension | Score | Evidence | Revision priority |
| --- | ---: | --- | --- |
| Problem and question |  |  |  |
| Literature and context |  |  |  |
| Methodology |  |  |  |
| Data and evidence |  |  |  |
| Analysis |  |  |  |
| Results and interpretation |  |  |  |
| Limitations |  |  |  |
| Writing and structure |  |  |  |
| Citations |  |  |  |

## Critical Issues

## Recommended Revisions

## Evidence Checks Needed
```

## 常见误区 (Pitfalls)

- 不要用分数替代具体的反馈意见。
- 不要因为论文未涉及自身范围之外的维度而扣分。
- 不要将引用次数、发表渠道或作者声誉视为质量的证明。
- 不要仅仅因为某个未经验证的主张出现在摘要中就予以接受。
