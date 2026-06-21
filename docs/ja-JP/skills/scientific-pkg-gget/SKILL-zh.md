---
name: gget
description: 用于基因组数据库快速搜索、序列检索、BLAST 风格搜索、富集检查以及可重现生物信息学证据日志的 gget CLI 和 Python 工作流。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# gget

对于需要使用 `gget` CLI 或 Python 包跨基因组参考数据库进行快速生物信息学搜索的任务，请使用此技能。

## 使用时机

- 搜索 Ensembl ID、基因元数据、转录本详情或序列。
- 无需构建完整本地管道即可执行快速 BLAST 或 BLAT 搜索。
- 从 Ensembl 获取参考基因组链接和注释。
- 通过单一接口查询蛋白质结构、通路、癌症、表达或疾病相关模块。
- 在迁移到 Biopython、Snakemake、Nextflow、BLAST+ 或数据库专用客户端等重型工具之前，创建可重现的初步证据日志。

如果任务需要受监管的临床解读、高通量生产管道，或要求对数据库版本和本地索引进行精细控制，请使用专用工作流代替 `gget`。

## 安装

使用干净的 Python 环境。

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --upgrade gget
gget --help
```

如果 `uv` 可用：

```bash
uv venv
. .venv/bin/activate
uv pip install gget
```

在使用旧环境之前，请升级 `gget` 并重新检查模块文档。`gget` 查询的上游数据库会随时间变化。

## 基本模式

CLI 格式：

```bash
gget <module> [arguments] [options]
```

Python 格式：

```python
import gget

result = gget.search(["BRCA1"], species="human")
print(result)
```

通用工作流：

1. 确定所需的物种、组装、基因 ID 类型和数据库。
2. 查看参数相关的当前模块文档。
3. 首先执行小型查询。
4. 使用明确文件名和日期保存输出。
5. 记录模块名称、版本、参数和数据库前提条件。

## 主要模块

有关确切参数，请使用当前的上游文档。这些模块是常见的初始选择：

- `gget search`：从搜索词查找 Ensembl ID。
- `gget info`：获取 Ensembl、UniProt 或相关 ID 的元数据。
- `gget seq`：获取核苷酸或氨基酸序列。
- `gget ref`：获取参考基因组下载链接。
- `gget blast`：执行快速 BLAST 查询。
- `gget blat`：将序列比对到支持的基因组组装。
- `gget muscle`：执行多序列比对。
- `gget diamond`：对参考序列执行局部序列比对。
- `gget alphafold` 和 `gget pdb`：查看蛋白质结构参考。
- `gget enrichr`、`gget opentargets`、`gget archs4`、`gget bgee`、`gget cbio`、`gget cosmic`：探索富集、靶点、表达、癌症和疾病相关数据。

并非所有模块都支持所有 Python 版本或依赖项集。部分可选的科学依赖项的核心包版本支持范围较窄。

## 快速示例

搜索基因：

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

执行小型 BLAST 查询：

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

## 可重现性日志

对于科学输出，请包含足以重现查询的元数据。

```markdown
| 日期 | gget 版本 | 模块 | 查询 | 物种/组装 | 输出 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-05-11 | `gget --version` | search | `BRCA1 DNA repair` | human | `brca1-search.json` | 执行前查看文档 |
```

还需记录：

- Python 版本和环境管理器。
- 通过 `gget setup` 安装的可选依赖项。
- 查询返回的数据库专用标识符。
- 输出格式为 JSON、CSV、FASTA 或 DataFrame 导出。
- 通过升级 `gget` 解决的故障。

## 审核检查清单

- 是否已升级或确认已安装的 `gget` 版本？
- 在使用参数之前是否查看了当前上游模块文档？
- 物种或组装是否明确指定？
- 包含 Ensembl/UniProt 前缀的标识符是否准确保留？
- 结果是否标记为数据库输出而非临床解读？
- 是否可以从保存的命令或 Python 代码片段重现查询？
- 可选依赖项是否安装在隔离环境中？

## 参考

- [gget 文档](https://pachterlab.github.io/gget/)
- [gget 更新](https://pachterlab.github.io/gget/en/updates.html)
- [gget GitHub 仓库](https://github.com/pachterlab/gget)
- [gget Bioinformatics 论文](https://doi.org/10.1093/bioinformatics/btac836)
