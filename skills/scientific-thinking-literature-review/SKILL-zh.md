---
name: literature-review
description: 针对学术、生物医学、技术和科学主题的系统性文献综述工作流，包括检索规划、来源筛选、综合整理、引文核查和证据记录。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 文献综述 (Literature Review)

当任务需要查找、筛选、综合并引用一批学术或技术文献时，请使用本 skill。

## 何时使用 (When to Use)

- 构建系统性综述 (systematic review)、范围综述 (scoping review) 或叙述性综述 (narrative review)。
- 综合某一研究问题的最新技术水平。
- 发现研究空白、矛盾或未来工作方向。
- 为论文或报告准备有引文支撑的背景章节。
- 在同行评审论文、预印本、专利和技术报告之间比较证据。

## 综述类型 (Review Types)

- **叙述性综述 (Narrative review)**：广泛综合，适用于了解概况。
- **范围综述 (Scoping review)**：梳理概念、方法和证据空白。
- **系统性综述 (Systematic review)**：预定义方案、可复现的检索流程、明确的筛选和排除标准。
- **荟萃分析 (Meta-analysis)**：在系统性综述基础上进行定量效应汇总。

请询问用户所需的严谨程度。若未指定，探索性工作默认使用范围综述，出版或临床声明默认使用系统性综述。

## 工作流 (Workflow)

### 1. 定义问题 (Define the Question)

将提示转换为可检索的研究问题。

对于临床或生物医学工作，使用 PICO：

- Population（人群）
- Intervention or exposure（干预或暴露）
- Comparator（对照）
- Outcome（结局）

对于技术性工作，使用：

- system or domain（系统或领域）
- method or intervention（方法或干预）
- comparison baseline（比较基线）
- evaluation metric（评估指标）

### 2. 规划检索 (Plan the Search)

在收集来源之前制定检索方案：

- 待检索的数据库
- 日期范围
- 语言
- 出版物类型
- 纳入标准 (inclusion criteria)
- 排除标准 (exclusion criteria)
- 精确检索字符串 (exact search strings)

最低有效数据库集：

- PubMed：用于生物医学和生命科学文献。
- arXiv：用于计算机科学、数学、物理学、定量生物学及预印本。
- Semantic Scholar 或 Crossref：用于广泛的学术发现。
- 必要时使用领域特定来源，例如临床试验注册库、专利数据库、标准机构或官方技术文档。

### 3. 检索并记录证据 (Search and Log Evidence)

维护一份检索日志，使综述具有可复现性：

```markdown
| Database | Date searched | Query | Filters | Results | Export |
| --- | --- | --- | --- | ---: | --- |
| PubMed | 2026-05-11 | `("CRISPR"[tiab] OR "Cas9"[tiab]) AND "sickle cell"[tiab]` | 2020:2026, English | 86 | PMID list |
| arXiv | 2026-05-11 | `CRISPR sickle cell gene editing` | q-bio, 2020:2026 | 9 | BibTeX |
```

将原始 ID、URL、DOI、摘要和注释与最终正文分开保存。

### 4. 去重 (Deduplicate)

按以下顺序去重：

1. DOI
2. PMID 或 arXiv ID
3. 完整标题 (exact title)
4. 标准化标题 + 第一作者与年份

记录去重数量。

### 5. 筛选来源 (Screen Sources)

分阶段筛选：

1. 标题 (title)
2. 摘要 (abstract)
3. 全文 (full text)

对于系统性工作，记录排除原因：

- 人群不符
- 干预不符
- 结局不符
- 非原始研究
- 重复
- 无法获取全文
- 超出日期范围

### 6. 提取数据 (Extract Data)

使用结构化提取表：

```markdown
| Study | Design | Population/Data | Method | Comparator | Outcome | Key finding | Limitations |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Author Year | RCT/cohort/review/etc. | sample or corpus | method | baseline | measured outcome | result | caveat |
```

对于技术论文，应包含数据集、基准、指标、基线和可复现性说明。

### 7. 综合整理 (Synthesize)

按主题分组证据，而非逐篇总结论文。

有用的综合视角：

- 最强证据
- 矛盾证据
- 方法论缺陷
- 人群或数据集限制
- 时效性与可复现性
- 实际意义
- 未解答的问题

按置信度区分论断：

- **高置信度 (High confidence)**：跨来源可复现的高质量证据。
- **中置信度 (Medium confidence)**：可能合理，但受样本、方法或时效性限制。
- **低置信度 (Low confidence)**：早期、推测性、单一来源或测量薄弱。

### 8. 核实引文 (Verify Citations)

在定稿前：

- 核实 DOI、PMID、arXiv ID 或官方 URL
- 核对着者姓名和出版年份
- 不引用论文中未提及的论断
- 将预印本标记为预印本
- 区分综述与原始证据

## 输出模板 (Output Template)

```markdown
# Literature Review: <Topic>

Generated: <date>
Review type: <narrative | scoping | systematic | meta-analysis>
Search window: <dates>
Databases: <list>

## Research Question

## Search Strategy

## Inclusion and Exclusion Criteria

## Evidence Summary

## Thematic Synthesis

## Gaps and Limitations

## References

## Search Log
```

## 常见陷阱 (Pitfalls)

- 不要将检索摘要视为证据。
- 不要在不加标注的情况下混用预印本、综述和原始研究。
- 不要忽略负面或矛盾的研究发现。
- 在没有可复现方案的情况下，不要声称具有系统性综述的严谨性。
- 不得仅使用单一数据库支撑广泛论断，除非明确将范围限定为该数据库。
