---
name: data-throughput-accelerator
description: 当大规模数据摄取、回填、导出、ETL、数据仓库加载、清单追赶或表同步需要在保持数据正确性的同时大幅提升速度时使用此技能。
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Data Throughput Accelerator（数据吞吐加速器）

当瓶颈在于移动、转换或保存大量数据时使用此技能。目标不仅仅是速度，而是更快地、正确地将数据落地到正确的位置，并提供可验证的依据。

## 首要区分（First Distinction）

在优化之前先区分以下环节：

- 数据源提取速度（source extraction speed）；
- 网络传输速度（network transfer speed）；
- 数据仓库/加载速度（warehouse/load speed）；
- 转换速度（transform speed）；
- 服务表新鲜度（serving-table freshness）；
- 任务运行期间的实时增量增长（live tail growth）。

一个管道可能"很快"，但如果新数据到达的速度超过最终追赶窗口，它仍然会显得落后。

## 快速路径启发式策略（Fast Path Heuristics）

- 将计算任务转移到数据所在的位置。
- 对于已有的大型落地文件，优先使用数据仓库原生扫描、连接和追加操作。
- 使用清单（manifest）或检查点（checkpoint），以便跳过已完成文件或分区。
- 使用与读取和追加模式匹配的分区（partitioning）和聚簇（clustering）。
- 将小文件、请求和写入进行批量处理。
- 通过唯一键、清单或可替换的暂存区使写入操作具有幂等性（idempotent）。
- 将原始数据、派生数据和服务表分开核算。

## 工作流（Workflow）

1. 阅读当前的源、目标和清单合约。
2. 测量积压量：外部文件数、清单行数、原始行数、派生行数、最小/最大时间戳以及未处理数量。
3. 运行一次安全的追赶或抽样基准测试。
4. 比较不同方案：批处理大小、工作进程数、数据仓库 SQL、文件分组、暂存结构以及清单更新方法。
5. 采纳保持计数和时间戳一致的最快路径。
6. 将该路径固化为 CLI、定时任务、工作流或运行手册（runbook）。
7. 在固化路径执行后，重新运行最终的核算。

## 核算输出（Accounting Output）

使用固定的核算块：

```text
Data throughput result:
- Source files discovered: 294
- Files processed this run: 294
- Raw rows added: 9,683,598
- Derived rows added: 8,917,585
- Remaining tail: 24 files at readback time
- Runtime: 38.7s
- Correctness gate: manifest counts and table max timestamps match
```

## 防护准则（Guardrails）

- 不要为了美化指标而删除原始数据。
- 不要静默跳过失败的文件。
- 不要混淆历史回填状态与实时增量新鲜度。
- 在目标表和清单达成一致之前，不要认为管道已完成。
- 对于金融、医疗、监管或影响客户的数据，保留重放证据和审批关口。
