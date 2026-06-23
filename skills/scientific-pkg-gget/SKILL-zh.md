---
name: gget
description: 用于快速基因组数据库查询、序列查找、BLAST 样式搜索、富集检查以及可重现生物信息学证据日志的 gget CLI 和 Python 工作流
metadata:
  origin: community
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# gget

当某个任务需要使用 `gget` CLI 或 Python 包在基因组参考数据库中进行快速生物信息学查找时，使用此技能 (skill)。

## 何时使用 (When to Use)

- 查找 Ensembl ID、基因元数据 (gene metadata)、转录本详情 (transcript details) 或序列 (sequences)。
- 运行快速 BLAST 或 BLAT 查询，而无需搭建完整的本地流程 (pipeline)。
- 从 Ensembl 获取参考基因组链接和注释。
- 通过单一接口查询蛋白质结构 (protein structure)、通路 (pathway)、癌症 (cancer)、表达 (expression) 或疾病关联 (disease-association) 模块。
- 在使用 Biopython、Snakemake、Nextflow、BLAST+ 或特定数据库客户端等较重工具之前，创建可重现的初步证据日志 (evidence log)。

当任务需要受监管的临床解读、高吞吐量生产流程或对数据库版本及本地索引进行精细控制时，应使用专用工作流 (dedicated workflow) 代替 `gget`。

## 安装 (Installation)

使用干净的 Python 环境。

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --upgrade gget
gget --help
```

如果已安装 `uv`：

```bash
uv venv
. .venv/bin/activate
uv pip install gget
```

在依赖较旧的环境之前，请升级 `gget` 并重新检查模块文档。`gget` 所查询的上游数据库会随时间变化。

## 基本模式 (Basic Patterns)

CLI 形式：

```bash
gget <module> [arguments] [options]
```

Python 形式：

```python
import gget

result = gget.search(["BRCA1"], species="human")
print(result)
```

常见工作流 (Common workflow)：

1. 确定所需的物种 (species)、基因组组装 (assembly)、基因 ID 类型和数据库。
2. 查看当前模块文档了解参数 (arguments)。
3. 先运行一个小型查询。
4. 使用明确的文件名和日期保存输出。
5. 记录模块名称、版本、参数和数据库假设。

## 常用模块 (Common Modules)

请使用最新的上游文档了解具体参数。以下是常用的首选模块：

- `gget search`：从搜索词中查找 Ensembl ID。
- `gget info`：检索 Ensembl、UniProt 或相关 ID 的元数据。
- `gget seq`：获取核苷酸 (nucleotide) 或氨基酸 (amino-acid) 序列。
- `gget ref`：获取参考基因组下载链接。
- `gget blast`：运行快速 BLAST 查询。
- `gget blat`：在支持的基因组组装中定位序列。
- `gget muscle`：运行多序列比对 (multiple sequence alignment)。
- `gget diamond`：针对参考序列运行本地序列比对。
- `gget alphafold` 和 `gget pdb`：查看蛋白质结构参考。
- `gget enrichr`、`gget opentargets`、`gget archs4`、`gget bgee`、`gget cbio` 和 `gget cosmic`：探索富集 (enrichment)、靶点 (target)、表达 (expression)、癌症 (cancer) 和疾病关联 (disease association) 数据。

不要假设每个模块都支持所有 Python 版本或依赖集。某些可选科学依赖项 (optional scientific dependencies) 的版本支持范围比核心包更窄。

## 快速示例 (Quick Examples)

查找基因：

```bash
gget search -s human brca1 dna repair -o brca1-search.json
```

获取基因元数据：

```bash
gget info ENSG00000012048 -o brca1-info.json
```

获取序列：

```bash
gget seq ENSG00000012048 -o brca1-seq.fa
```

运行小型 BLAST 查询：

```bash
gget blast "MEEPQSDPSVEPPLSQETFSDLWKLLPEN" -l 10 -o blast-results.json
```

Python 示例：

```python
import gget

genes = gget.search(["BRCA1", "DNA repair"], species="human")
info = gget.info(["ENSG00000012048"])
sequence = gget.seq("ENSG00000012048")
```

## 可重现性日志 (Reproducibility Log)

对于科学输出，请包含足够多的元数据以便重放查询。

```markdown
| Date | gget version | Module | Query | Species/assembly | Output | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-05-11 | `gget --version` | search | `BRCA1 DNA repair` | human | `brca1-search.json` | Docs checked before run |
```

同时记录：

- Python 版本和环境管理器 (environment manager)。
- 通过 `gget setup` 安装的任何可选依赖项。
- 查询返回的数据库特定标识符。
- 输出是 JSON、CSV、FASTA 还是 DataFrame 导出。
- 通过升级 `gget` 解决的所有故障。

## 审查清单 (Review Checklist)

- 你是否已升级或验证了已安装的 `gget` 版本？
- 你在使用参数前是否查看了最新的上游模块文档？
- 物种或基因组组装是否明确？
- 标识符 (identifier) 是否被精确保留，包括 Ensembl/UniProt 前缀？
- 结果是否标注为数据库输出而非临床解读 (clinical interpretation)？
- 查询是否可以通过保存的命令或 Python 代码片段重现？
- 可选依赖项是否安装在隔离环境中？

## 参考 (References)

- [gget documentation](https://pachterlab.github.io/gget/)
- [gget updates](https://pachterlab.github.io/gget/en/updates.html)
- [gget GitHub repository](https://github.com/pachterlab/gget)
- [gget Bioinformatics paper](https://doi.org/10.1093/bioinformatics/btac836)
