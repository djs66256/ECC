---
name: pubmed-database
description: 生物医学文献、MeSH 查询、PMID 检索、引用获取及基于 API 的文献监控的 PubMed 与 NCBI E-utilities 直接检索工作流。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# PubMed Database

当任务需要从 PubMed 而非通用网络搜索获取生物医学文献时，使用本技能。

## 使用时机

- 检索 MEDLINE 或生命科学文献。
- 使用 MeSH 术语、字段标签、日期或文献类型构建 PubMed 查询。
- 查找 PMID、摘要、出版元数据或相关引用。
- 执行系统性综述（Systematic Review）的检索路径，需要可重现的检索字符串。
- 通过 Python、Shell 或其他 HTTP 客户端直接使用 NCBI E-utilities。

## 构建查询

从研究问题出发，将其拆分为概念，并用布尔运算符组合概念。

```text
concept_1 AND concept_2 AND filter
synonym_a OR synonym_b
NOT exclusion_term
```

常用的 PubMed 字段标签：

- `[ti]`: 标题（Title）
- `[ab]`: 摘要（Abstract）
- `[tiab]`: 标题或摘要
- `[au]`: 作者（Author）
- `[ta]`: 期刊标题缩写（Journal Title Abbreviation）
- `[mh]`: MeSH 术语（MeSH Term）
- `[majr]`: 主要 MeSH 主题（Major MeSH Topic）
- `[pt]`: 出版类型（Publication Type）
- `[dp]`: 出版日期（Date of Publication）
- `[la]`: 语言（Language）

示例：

```text
diabetes mellitus[mh] AND treatment[tiab] AND systematic review[pt] AND 2023:2026[dp]
(metformin[nm] OR insulin[nm]) AND diabetes mellitus, type 2[mh] AND randomized controlled trial[pt]
smith ja[au] AND cancer[tiab] AND 2026[dp] AND english[la]
```

## MeSH 与副主题词

当概念具有稳定的受控词汇术语时，优先使用 MeSH。如果主题较新或术语多样，则将 MeSH 与标题/摘要词汇结合使用。

正确的副主题词语法中，副主题词应放在字段标签之前：

```text
diabetes mellitus, type 2/drug therapy[mh]
cardiovascular diseases/prevention & control[mh]
```

`[majr]` 仅在需要确保某主题为论文核心主题时使用。它可提高精确度，但可能会遗漏相关研究。

## 过滤器

出版类型：

- `clinical trial[pt]`（临床试验）
- `meta-analysis[pt]`（荟萃分析）
- `randomized controlled trial[pt]`（随机对照试验）
- `review[pt]`（综述）
- `systematic review[pt]`（系统综述）
- `guideline[pt]`（指南）

日期过滤器：

```text
2026[dp]
2020:2026[dp]
2026/03/15[dp]
```

可用性过滤器：

```text
free full text[sb]
hasabstract[text]
```

## E-utilities 工作流

NCBI E-utilities 支持可重现的 API 工作流：

1. `esearch.fcgi`：执行搜索并返回 PMID。
2. `esummary.fcgi`：返回轻量级文章元数据。
3. `efetch.fcgi`：以 XML、MEDLINE 或纯文本格式获取摘要或完整记录。
4. `elink.fcgi`：查找相关文章和链接资源。

生产环境脚本应使用邮箱地址和 API 密钥（API Key）。API 密钥存储在环境变量中，切勿放入提交的文件或命令历史记录。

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

对于批量操作，如果 PMID 列表非常长，应优先使用 NCBI 历史服务器参数（History Server Parameters）（`usehistory=y`、`WebEnv`、`query_key`），而不是将所有 ID 直接放入 URL。

## 记录输出

针对每条检索路径，记录以下内容：

- 精确的检索字符串
- 检索的数据库
- 检索日期
- 使用的过滤器
- 结果数量
- 导出格式
- 手动排除项

示例：

```markdown
| 数据库 | 检索日期 | 查询 | 过滤器 | 结果 |
| --- | --- | --- | --- | ---: |
| PubMed | 2026-05-11 | `sickle cell disease[mh] AND CRISPR[tiab]` | 2020:2026[dp], English | 42 |
```

## 审查清单

- 字段标签是否为有效的 PubMed 标签？
- 对于新主题，MeSH 术语是否与自由文本同义词配对使用？
- 日期范围是否明确且合适？
- 检索日志是否包含足以重现查询的详细信息？
- API 密钥是否从环境变量中读取？
- HTTP 代码在解析前是否调用了 `raise_for_status()` 或处理了非 200 响应？
- 是否遵守了速率限制？

## 参考文献

- [PubMed 帮助](https://pubmed.ncbi.nlm.nih.gov/help/)
- [NCBI E-utilities 文档](https://www.ncbi.nlm.nih.gov/books/NBK25501/)
- [NCBI API 密钥指南](https://support.nlm.nih.gov/kbArticle/?pn=KA-05317)
- NCBI 支持：<eutilities@ncbi.nlm.nih.gov>
