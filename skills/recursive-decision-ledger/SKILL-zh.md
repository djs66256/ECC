---
name: recursive-decision-ledger
description: 当用户要求进行重复 rollout、标记化决策过程、高维搜索、随机优化、局部最优探索、集成比较或带有可见证据轨迹的递归推理时使用。
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: en
translated_at: 2026-06-22
---

# 递归决策账本 (Recursive Decision Ledger)

使用此 skill 当用户试图通过重复 rollout 或 "Prime Gauss" 风格的递归提示 (recursive prompting) 来强制进行更深层的计算时。保留有用的部分：重复试验、先前记忆、新鲜信息和明确的标记。移除不安全的部分：假装循环证明了确定性。

## 账本约定 (Ledger Contract)

每次 rollout 应记录：

- rollout ID 和时间戳 (timestamp)；
- 先前接受的胜出者 (prior accepted winner) 和先前观察列表 (prior watchlist)；
- 摄入的新信息 (fresh information)；
- 搜索空间大小 (search space size)；
- 使用的模型族或启发式方法 (model families or heuristics)；
- 试验次数和有效试验次数 (trial count and effective trial count)；
- 顶级候选 (top candidates)；
- 决策标记 (decision marks)；
- 与先前账本的一致性标记 (coherence marks)；
- 晋升门控结果 (promotion gate result)。

追加式账本优先使用 JSONL，人工摘要优先使用 Markdown。

## Rollout 循环 (Rollout Loop)

1. 加载先前的账本。
2. 在零时刻捕获新信息。
3. 执行有界搜索 (bounded search)。
4. 标记每个候选：接受 (accept)、观察 (watch)、拒绝 (reject)、降级观察 (decay watch) 或需要重放 (needs replay)。
5. 将胜出者与先前的胜出者及最新标记的 rollout 进行比较。
6. 当漂移 (drift)、尾部风险 (tail risk)、过期数据 (stale data) 或重放失败导致先前的标记失效时，对候选进行降级。
7. 在汇总前追加工件 (artifacts)。

## 一致性标记 (Coherence Mark)

包含一个紧凑的一致性标记 (coherence mark)：

```text
Ensemble matches prior winner: true
Recursive matches prior winner: false
Latest rollout match: true
Live promotion allowed: false
Reason: replay and freshness gates not satisfied
```

## 晋升规则 (Promotion Rules)

对于交易、资本分配、生产部署、迁移或破坏性操作，递归置信度 (recursive confidence) 不等于批准。

除非用户明确批准实时操作且仓库/服务门控支持，否则默认为纸面 (paper)、试运行 (dry-run)、只读 (read-only)、预览 (preview) 或阶段 (staged) 模式。

仅在以下条件满足时才能晋升：

- 候选在所选指标上击败先前接受的胜出者；
- 正确性和重放检查通过；
- 风险限制明确；
- 证据具备持久性 (durable)；
- 在需要时用户已批准实时步骤。

## 摘要格式 (Summary Shape)

以决策而非戏剧性开头：

```text
Rollout 15 complete. The prior winner still holds, but edge deteriorated 17%.
Status: watch, not live. Next gate: 20 replay fills with fresh orderbook age
below threshold.
```
