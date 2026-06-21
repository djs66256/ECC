---
name: uspto-database
description: 用于搜索官方记录、PatentSearch 查询、TSDR 检查、转让数据以及可复现的 IP 调查日志的 USPTO 专利和商标数据工作流。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# USPTO Database

当需要从 USPTO 系统获取美国官方专利和商标记录时，请使用此技能。

## 使用时机

- 检索已授权专利或专利申请前公开。
- 查看专利申请状态、文件档案数据、转让或公开的审查历史。
- 检索商标状态、文件或转让历史。
- 构建可复现的现有技术、专利组合或 IP 布局调查日志。
- 将 USPTO 记录与 Google Patents、Lens.org、Semantic Scholar 或企业专利页面等辅助工具进行对比。

请勿将此技能用于法律建议。请将其视为数据收集和记录确认的工作流。

## 来源选择

优先使用官方 USPTO 或 USPTO 支持的界面：

- Open Data Portal (ODP): USPTO 已迁移数据集和 API 的当前主页。
- Patent File Wrapper (专利文件档案): 公开专利申请的著录数据和文件档案记录。
- PatentSearch API: 面向已授权专利和专利申请前公开数据集的 PatentsView 搜索 API。
- TSDR Data API: 商标状态与文件获取。
- Patent and Trademark Assignment Search: 所有权转移记录。
- ODP 的 PTAB 数据: 专利审判和上诉委员会程序。

辅助资源仅用作便利索引。如果答案至关重要，请与官方记录进行核对。

## 认证与密钥

许多 USPTO API 流程需要 API 密钥。请将密钥保存在环境变量或密钥管理器中，切勿放入已提交的文件或粘贴的转录文本中。

常见的环境变量名称：

```bash
export USPTO_API_KEY="..."
export PATENTSVIEW_API_KEY="..."
```

PatentSearch 通过 `X-Api-Key` 头部发送密钥。对于 TSDR，请遵循当前 USPTO API 管理器的指示和速率限制指南。

## PatentSearch 工作流

如果问题涉及趋势、发明人、受让人、分类、日期或专利组合切片，请使用 PatentSearch 对专利和专利申请前公开进行广泛搜索。

工作流：

1. 从当前的 PatentSearch 参考文档或 Swagger UI 中确定端点。
2. 构建包含显式过滤器的 JSON 查询。
3. 仅请求分析所需的字段。
4. 使用确定性排序并进行分页。
5. 记录端点、查询体、日期、数据时效性说明以及结果数量。

Python 请求骨架：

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

在复用查询之前，请查阅最新的 PatentSearch 文档以确认当前的端点名称、字段路径、请求参数和 API 密钥可用性。

## 商标/TSDR 工作流

当任务需要商标的案件状态、文件、图像、所有者历史或审查事件时，请使用 TSDR。

工作流：

1. 标准化序列号或注册号。
2. 查看当前 TSDR API 的指示和所需的 API 密钥头部。
3. 首先获取状态，仅在必要时获取文件。
4. 遵守针对 PDF、ZIP 和多案件下载的更低速率限制。
5. 在输出中记录数据获取日期和序列号/注册标识符。

对于大规模商标获取，请优先使用有文档记录的批量数据流程，而非抓取公开页面。

## 文件档案与审查历史

关于申请状态、交易历史和审查文件：

- 从 ODP Patent File Wrapper 搜索开始。
- 在可用时使用精确的标识符：申请号、公开号、专利号或当事人名称。
- 记录该记录属于已授权专利、专利申请前公开还是待审申请。
- 在引用文件日期和状态之前，与记录详情页面进行核对。

## 转让工作流

关于专利或商标的所有权：

1. 通过专利号/申请号/注册号、转让人、受让人，或在可用时通过卷号/帧号搜索官方转让数据。
2. 记录转让文书、执行日期、记录日期和当事人。
3. 区分转让记录与当前法律所有权的结论。
4. 如果所有权至关重要，请标记结果以供律师或专家审阅。

## 可复现的输出

所有 USPTO 调查路径均应包含日志表格：

```markdown
| 来源 | 搜索日期 | 标识符/查询 | 过滤器 | 结果 | 备注 |
| --- | --- | --- | --- | ---: | --- |
| PatentSearch | 2026-05-11 | `assignee=Alphabet AND date>=2024` | patent endpoint | 118 | 运行前请确认 API 文档 |
| TSDR | 2026-05-11 | `serial=90000000` | status only | 1 | API 密钥流程，无批量文件获取 |
```

在最终输出中，请区分以下内容：

- 官方记录的事实
- 推断得出的分析
- 辅助资源的便利匹配
- 未解决的差距或需要法律审查的记录

## 审查清单

- 是否优先使用了官方 USPTO 或 USPTO 支持的来源？
- 是否在运行代码前确认了当前的端点和字段名称？
- API 密钥是否已从文件、shell 历史和输出日志中排除？
- 查询日志是否包含搜索日期和精确的请求格式？
- 速率限制是否得到遵守？
- 是否避免了法律结论，或已明确上报？
- 辅助资源是否已明确标记为辅助来源？

## 参考资料

- [USPTO APIs 目录](https://developer.uspto.gov/api-catalog)
- [USPTO Open Data Portal](https://data.uspto.gov/)
- [PatentSearch API 参考文档](https://search.patentsview.org/docs/docs/Search%20API/SearchAPIReference/)
- [PatentSearch API 更新](https://search.patentsview.org/docs/)
- [TSDR API 批量下载 FAQ](https://developer.uspto.gov/faq/tsdr-api-bulk-download)
