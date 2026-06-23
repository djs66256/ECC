---
name: uspto-database
description: 用于官方记录查询、PatentSearch查询、TSDR检查、转让数据及可复现IP研究日志的USPTO专利与商标数据工作流。
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# USPTO 数据库 (USPTO Database)

当任务需要来自美国专利商标局 (USPTO) 系统的正式美国专利或商标记录时，使用本技能。

## 何时使用 (When to Use)

- 搜索已授权专利或授权前公开 (pre-grant publications)。
- 查询专利申请状态、文件档案 (file-wrapper) 数据、转让 (assignments) 记录或公开审查历史 (public prosecution history)。
- 查找商标状态、文件或转让历史。
- 构建可复现的现有技术 (prior-art)、投资组合 (portfolio) 或知识产权 (IP) 景观研究日志。
- 将 USPTO 记录与 Google Patents、Lens.org、Semantic Scholar 或公司专利页面等辅助工具进行对比。

请勿使用本技能提供法律建议。将其视为数据收集和记录验证工作流。

## 来源选择 (Source Selection)

优先使用官方 USPTO 或 USPTO 支持的来源：

- **开放数据门户 (Open Data Portal, ODP)**：已迁移的 USPTO 数据集和 API 的当前主站。
- **专利文件档案 (Patent File Wrapper)**：公开的专利申请书目数据和文件档案记录。
- **PatentSearch API**：用于已授权专利和授权前公开数据集的 PatentsView 搜索 API。
- **TSDR 数据 API (TSDR Data API)**：商标状态和文件检索。
- **专利与商标转让查询 (Patent and Trademark Assignment Search)**：所有权转移记录。
- **ODP 中的 PTAB 数据**：专利审判与上诉委员会 (Patent Trial and Appeal Board) 审理记录。

仅将辅助来源用作便利索引。当答案至关重要时，请交叉核对官方记录。

## 认证与密钥 (Authentication and Secrets)

许多 USPTO API 流程需要 API 密钥。请将密钥存储在环境变量或密钥管理器中，切勿将其提交到文件或粘贴到对话记录中。

常用的环境变量名称：

```bash
export USPTO_API_KEY="..."
export PATENTSVIEW_API_KEY="..."
```

对于 PatentSearch，使用 `X-Api-Key` 请求头发送密钥。对于 TSDR，请遵循当前 USPTO API 管理器的说明以及速率限制 (rate-limit) 指南。

## PatentSearch 工作流 (PatentSearch Workflow)

当问题涉及趋势、发明人 (inventors)、受让人 (assignees)、分类 (classifications)、日期或投资组合切片时，使用 PatentSearch 进行广泛的专利和授权前公开搜索。

工作流：

1. 从当前的 PatentSearch 参考文档或 Swagger UI 中确定端点 (endpoint)。
2. 构建包含明确过滤条件的 JSON 查询。
3. 仅请求分析所需的字段。
4. 确定性 (deterministically) 地排序和分页。
5. 记录端点、查询体 (query body)、日期、数据时效备注以及结果数量。

Python 请求框架 (skeleton)：

```python
import os
import requests

API_KEY = os.environ["PATENTSVIEW_API_KEY"]
BASE = "https://search.patentsview.org/api/v1"

payload = {
    "q": {
        "_and": [
            {"patent_date": {"_gte": "2024-01-01"}},
            {"assignees.assignee_organization": {"_text_any": ["Google", "Alphabet"]}},
        ]
    },
    "f": ["patent_id", "patent_title", "patent_date"],
    "s": [{"patent_date": "desc"}],
    "o": {"per_page": 100, "page": 1},
}

response = requests.post(
    f"{BASE}/patent/",
    headers={"X-Api-Key": API_KEY, "Content-Type": "application/json"},
    json=payload,
    timeout=30,
)
response.raise_for_status()
print(response.json())
```

在重用查询之前，请验证实时 PatentSearch 文档中的当前端点名称、字段路径、请求参数和 API 密钥可用性。

## 商标/TSDR 工作流 (Trademark/TSDR Workflow)

当任务需要商标案例状态、文件、图片、所有人历史或审查事件时，使用 TSDR。

工作流：

1. 标准化序列号 (serial number) 或注册号 (registration number)。
2. 查看当前 TSDR API 说明和所需的 API 密钥请求头。
3. 先获取状态，仅在必要时再获取文件。
4. 遵守 PDF、ZIP 和多案例下载的较低速率限制。
5. 在输出中记录检索日期和序列号/注册标识符。

对于大规模商标数据拉取，优先使用有文档支持的批量数据流程 (bulk-data flows)，而非爬取公开页面。

## 文件档案与审查历史 (File Wrapper and Prosecution History)

对于申请状态、事务历史和审查文件：

- 从 ODP 专利文件档案搜索 (Patent File Wrapper search) 开始。
- 尽可能使用精确标识符：申请号 (application number)、公开号 (publication number)、专利号 (patent number) 或当事人名称。
- 记录该记录是已授权专利、授权前公开还是待决申请 (pending application)。
- 在引用文档日期和状态之前，请与记录详情页面进行交叉核对。

## 转让工作流 (Assignment Workflow)

对于专利或商标所有权：

1. 通过专利号/申请号/注册号、转让人 (assignor)、受让人 (assignee) 或卷框号 (reel/frame)（如可用）搜索官方转让数据。
2. 记录转让文书 (conveyance text)、签署日期、登记日期及当事人信息。
3. 区分转让记录与当前法定所有权结论。
4. 如果所有权问题具有实质性影响，请标记结果供律师或主题专家审阅。

## 可复现的输出 (Reproducible Output)

每次 USPTO 研究过程都应包含一个日志表格：

```markdown
| Source | Date searched | Identifier/query | Filters | Results | Notes |
| --- | --- | --- | --- | ---: | --- |
| PatentSearch | 2026-05-11 | `assignee=Alphabet AND date>=2024` | patent endpoint | 118 | API docs checked before run |
| TSDR | 2026-05-11 | `serial=90000000` | status only | 1 | API-key flow, no document bulk pull |
```

在最终文稿中，请将以下内容分开：

- 官方记录事实 (official record facts)
- 推断分析 (inferred analysis)
- 辅助来源便利匹配 (secondary-source convenience matches)
- 未解决的缺口或需要法律审阅的记录

## 审阅清单 (Review Checklist)

- 你是否首先使用了官方 USPTO 或 USPTO 支持的来源？
- 运行代码前是否验证了当前的端点和字段名称？
- API 密钥是否已妥善保管，未出现在文件、shell 历史记录和输出日志中？
- 查询日志是否包含搜索日期和精确的请求结构？
- 是否遵守了速率限制？
- 是否避免了法律结论，或已明确上报？
- 辅助来源是否被标记为辅助来源？

## 参考资料 (References)

- [USPTO APIs catalog](https://developer.uspto.gov/api-catalog)
- [USPTO Open Data Portal](https://data.uspto.gov/)
- [PatentSearch API reference](https://search.patentsview.org/docs/docs/Search%20API/SearchAPIReference/)
- [PatentSearch API updates](https://search.patentsview.org/docs/)
- [TSDR API bulk download FAQ](https://developer.uspto.gov/faq/tsdr-api-bulk-download)
