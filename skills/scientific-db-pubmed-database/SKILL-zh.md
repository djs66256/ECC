---
name: pubmed-database
description: 面向生物医学文献的 PubMed 和 NCBI E-utilities 直接搜索工作流，涵盖 MeSH 查询、PMID 检索、引文获取以及基于 API 的文献监控。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# PubMed 数据库 (PubMed Database)

当任务需要从 PubMed 获取生物医学文献而非使用通用网络搜索时，使用本技能。

## 何时使用 (When to Use)

- 检索 MEDLINE 或生命科学文献。
- 使用 MeSH 术语 (MeSH terms)、字段标签 (field tags)、日期或文章类型构建 PubMed 查询。
- 查询 PMID、摘要、出版物元数据或相关引文。
- 执行系统综述 (systematic review) 检索步骤，需要可重复的检索字符串。
- 通过 Python、终端或其他 HTTP 客户端直接使用 NCBI E-utilities。

## 查询构建 (Query Construction)

从研究问题出发，将其拆分为概念，然后使用布尔运算符组合概念。

```text
concept_1 AND concept_2 AND filter
synonym_a OR synonym_b
NOT exclusion_term
```

常用的 PubMed 字段标签 (field tags)：

- `[ti]`：标题 (title)
- `[ab]`：摘要 (abstract)
- `[tiab]`：标题或摘要 (title or abstract)
- `[au]`：作者 (author)
- `[ta]`：期刊名称缩写 (journal title abbreviation)
- `[mh]`：MeSH 术语 (MeSH term)
- `[majr]`：主要 MeSH 主题 (major MeSH topic)
- `[pt]`：出版类型 (publication type)
- `[dp]`：出版日期 (date of publication)
- `[la]`：语言 (language)

示例：

```text
diabetes mellitus[mh] AND treatment[tiab] AND systematic review[pt] AND 2023:2026[dp]
(metformin[nm] OR insulin[nm]) AND diabetes mellitus, type 2[mh] AND randomized controlled trial[pt]
smith ja[au] AND cancer[tiab] AND 2026[dp] AND english[la]
```

## MeSH 与副主题词 (MeSH and Subheadings)

当概念具有稳定的受控词汇 (controlled-vocabulary) 术语时，优先使用 MeSH。当主题较新或术语变化较大时，将 MeSH 与标题/摘要术语结合使用。

正确的副主题词 (subheading) 语法是将副主题词放在字段标签之前：

```text
diabetes mellitus, type 2/drug therapy[mh]
cardiovascular diseases/prevention & control[mh]
```

仅在主题必须为论文核心内容时使用 `[majr]`。它可以提高精确度，但也可能遗漏相关研究。

## 过滤器 (Filters)

出版类型 (Publication types)：

- `clinical trial[pt]`（临床试验）
- `meta-analysis[pt]`（荟萃分析）
- `randomized controlled trial[pt]`（随机对照试验）
- `review[pt]`（综述）
- `systematic review[pt]`（系统综述）
- `guideline[pt]`（指南）

日期过滤器 (Date filters)：

```text
2026[dp]
2020:2026[dp]
2026/03/15[dp]
```

可用性过滤器 (Availability filters)：

```text
free full text[sb]
hasabstract[text]
```

## E-utilities 工作流 (E-utilities Workflow)

NCBI E-utilities 支持可重复的 API 工作流：

1. `esearch.fcgi`：搜索并返回 PMID。
2. `esummary.fcgi`：返回轻量级文章元数据。
3. `efetch.fcgi`：以 XML、MEDLINE 或文本格式获取摘要或完整记录。
4. `elink.fcgi`：查找相关文章和链接资源。

在生成环境脚本 (production scripts) 中使用邮箱和 API 密钥。将 API 密钥存储在环境变量中，**切勿**将其放入提交的文件或命令历史中。

```python
import os
import time
import requests

BASE = "https://eutils.ncbi.nlm.nih.gov/entrez/eutils"


def esearch(query: str, retmax: int = 20) -> list[str]:
    params = {
        "db": "pubmed",
        "term": query,
        "retmode": "json",
        "retmax": retmax,
        "tool": "ecc-pubmed-search",
        "email": os.environ.get("NCBI_EMAIL", ""),
    }
    api_key = os.environ.get("NCBI_API_KEY")
    if api_key:
        params["api_key"] = api_key

    response = requests.get(f"{BASE}/esearch.fcgi", params=params, timeout=30)
    response.raise_for_status()
    time.sleep(0.35)
    return response.json()["esearchresult"]["idlist"]


pmids = esearch("hypertension[mh] AND randomized controlled trial[pt] AND 2024:2026[dp]")
print(pmids)
```

对于批量请求，优先使用 NCBI 历史服务器参数（`usehistory=y`、`WebEnv`、`query_key`），而非在 URL 中传递过长的 PMID 列表。

## 输出规范 (Output Discipline)

对于每次检索步骤，记录以下信息：

- 精确的检索字符串
- 检索的数据库
- 检索日期
- 使用的过滤器
- 结果数量
- 导出格式
- 任何人工排除项

示例：

```markdown
| Database | Date searched | Query | Filters | Results |
| --- | --- | --- | --- | ---: |
| PubMed | 2026-05-11 | `sickle cell disease[mh] AND CRISPR[tiab]` | 2020:2026[dp], English | 42 |
```

## 审查清单 (Review Checklist)

- 字段标签是否为有效的 PubMed 标签？
- MeSH 术语是否针对较新主题搭配了自由文本同义词？
- 日期范围是否明确且恰当？
- 检索日志是否包含足够的细节以重现查询？
- API 密钥是否从环境变量加载？
- HTTP 代码在解析之前是否调用了 `raise_for_status()` 或以其他方式处理了非 200 响应？
- 是否遵守了速率限制 (rate limits)？

## 参考资料 (References)

- [PubMed 帮助](https://pubmed.ncbi.nlm.nih.gov/help/)
- [NCBI E-utilities 文档](https://www.ncbi.nlm.nih.gov/books/NBK25501/)
- [NCBI API 密钥指南](https://support.nlm.nih.gov/kbArticle/?pn=KA-05317)
- NCBI 支持：<eutilities@ncbi.nlm.nih.gov>
