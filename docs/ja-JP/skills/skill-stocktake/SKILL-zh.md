---
name: skill-stocktake
description: "用于审计 Claude 技能和命令质量的工具。支持仅对已变更技能进行快速扫描的高速模式，以及使用顺序子智能体批量评估的完全盘点模式。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# skill-stocktake (技能盘点)

使用质量检查清单加 AI 整体判断来审查所有 Claude 技能和命令的斜杠命令（`/skill-stocktake`）。支持两种模式：对最近变更的技能进行高速扫描，以及用于全面审查的完全盘点。

## 范围 (Scope)

此命令以**调用命令的目录为基准**，针对以下路径：

| 路径 | 说明 |
|------|------|
| `~/.claude/skills/` | 全局技能（所有项目） |
| `{cwd}/.claude/skills/` | 项目级别技能（如果目录存在） |

**在阶段 1 开始时，命令会明确列出已找到并扫描的路径。**

### 针对特定项目

要包含项目级别的技能，请从该项目根目录执行：

```bash
cd ~/path/to/my-project
/skill-stocktake
```

如果项目没有 `.claude/skills/` 目录，则仅评估全局技能和命令。

## 模式 (Modes)

| 模式 | 触发条件 | 耗时 |
|------|---------|---------|
| 高速扫描 (Quick Scan) | `results.json` 存在（默认） | 5~10 分钟 |
| 完全盘点 (Full Stocktake) | `results.json` 不存在，或 `/skill-stocktake full` | 20~30 分钟 |

**结果缓存：** `~/.claude/skills/skill-stocktake/results.json`

## 高速扫描流程 (Quick Scan Flow)

仅重新评估自上次执行以来发生变更的技能（5~10 分钟）。

1. 读取 `~/.claude/skills/skill-stocktake/results.json`
2. 执行 `bash ~/.claude/skills/skill-stocktake/scripts/quick-diff.sh \   ~/.claude/skills/skill-stocktake/results.json`
   （项目目录从 `$PWD/.claude/skills` 自动检测，仅在需要时显式传递）
3. 如果输出为 `[]`：报告"自上次执行以来无变更。"并停止
4. 仅对变更的文件使用相同的阶段 2 标准重新评估
5. 从上次结果中继承未变更的技能
6. 仅输出差异部分
7. 执行 `bash ~/.claude/skills/skill-stocktake/scripts/save-results.sh \   ~/.claude/skills/skill-stocktake/results.json <<< "$EVAL_RESULTS"`

## 完全盘点流程 (Full Stocktake Flow)

### 阶段 1 — 盘点 (Inventory)

执行 `bash ~/.claude/skills/skill-stocktake/scripts/scan.sh`

脚本将枚举技能文件、提取前置元数据 (frontmatter) 并收集 UTC 修改时间。
项目目录从 `$PWD/.claude/skills` 自动检测，仅在需要时显式传递。
从脚本输出中显示扫描摘要和盘点表：

```
正在扫描：
  ✓ ~/.claude/skills/         (17 个文件)
  ✗ {cwd}/.claude/skills/    (未找到 — 仅全局技能)
```

| 技能 | 7 日使用次数 | 30 日使用次数 | 说明 |
|-------|--------|---------|-------------|

### 阶段 2 — 质量评估 (Quality Evaluation)

启动一个**通用智能体 (General-Purpose Agent)** 工具的子智能体，其中包含完整的盘点和检查项：

```text
Agent(
  subagent_type="general-purpose",
  prompt="
请根据检查清单评估以下技能盘点。

[INVENTORY]

[CHECKLIST]

请为每个技能返回 JSON：
{ \"verdict\": \"Keep\"|\"Improve\"|\"Update\"|\"Retire\"|\"Merge into [X]\", \"reason\": \"...\" }
"
)
```

子智能体读取每个技能、应用检查项，并为每个技能返回 JSON 结果：

`{ "verdict": "Keep"|"Improve"|"Update"|"Retire"|"Merge into [X]", "reason": "..." }`

**分块指导：** 每个子智能体调用处理约 20 个技能，以保持上下文可管理。每个块之后将中间结果保存到 `results.json`（`status: "in_progress"`）。

所有技能评估完成后：设置 `status: "completed"` 并进入阶段 3。

**恢复检测：** 启动时如果发现 `status: "in_progress"`，则从第一个未评估的技能处恢复。

每个技能根据以下检查清单进行评估：

```
- [ ] 已确认与其他技能的内容重复情况
- [ ] 已确认与 MEMORY.md / CLAUDE.md 的重复情况
- [ ] 已确认技术引用的时效性（如果存在工具名称/CLI 参数/API，通过 WebSearch 验证）
- [ ] 已考虑使用频率
```

判定标准：

| 判定 | 含义 |
|---------|---------|
| Keep (保留) | 有用且最新 |
| Improve (改进) | 有保留价值，但需要特定改进 |
| Update (更新) | 引用的技术已过时（通过 WebSearch 验证） |
| Retire (淘汰) | 质量低、已过时、或成本不对称 |
| Merge into \[X\] (合并到\[X\]) | 与另一技能有大量重叠。需命名合并目标 |

评估基于**AI 整体判断**——而非数值评分规则。指导维度：

* **可执行性 (Actionability)**：能够立即执行的代码示例、命令或步骤
* **范围适配性 (Scope Fit)**：名称、触发条件、内容相互匹配。不过宽也不过窄
* **独特性 (Uniqueness)**：无法被 MEMORY.md / CLAUDE.md / 其他技能替代的价值
* **时效性 (Timeliness)**：技术引用在当前环境中仍然有效

**理由质量要求** — `reason` 字段需能够自包含地支撑决策：

* 不要只写"无变更"——始终重申核心证据
* 对于 **Retire**：(1) 说明发现的具体缺陷，(2) 说明覆盖相同需求的替代方案
  * 差：`"Superseded"`
  * 好：`"disable-model-invocation: true already set; superseded by continuous-learning-v2 which covers all the same patterns plus confidence scoring. No unique content remains."`
* 对于 **Merge**：命名目标并说明合并内容
  * 差：`"Overlaps with X"`
  * 好：`"42-line thin content; Step 4 of chatlog-to-article already covers the same workflow. Integrate the 'article angle' tip as a note in that skill."`
* 对于 **Improve**：说明需要哪些具体变更（哪个章节、什么操作、适用时含目标大小）
  * 差：`"Too long"`
  * 好：`"276 lines; Section 'Framework Comparison' (L80–140) duplicates ai-era-architecture-principles; delete it to reach ~150 lines."`
* 对于 **Keep**（高速扫描中仅 mtime 变更时）：重述原始判定理由，不要写"无变更"
  * 差：`"Unchanged"`
  * 好：`"mtime updated but content unchanged. Unique Python reference explicitly imported by rules/python/; no overlap found."`

### 阶段 3 — 汇总表 (Summary Table)

| 技能 | 7 日使用次数 | 判定 | 理由 |
|-------|--------|---------|--------|

### 阶段 4 — 整合 (Consolidation)

1. **Retire / Merge**：在用户确认前，针对每个文件提供详细理由：
   * 发现的具体问题（重复、过时、链接失效等）
   * 覆盖相同功能的替代方案（Retire 时：哪些现有技能/规则；Merge 时：目标文件以及合并什么）
   * 删除的影响（是否存在依赖的技能、MEMORY.md 引用、受影响的工作流）
2. **Improve**：提供具体的改进建议及理由：
   * 修改什么以及为什么（例如："X/Y 章节与 python-patterns 重复，因此将 430 行压缩到 200 行"）
   * 由用户决定是否执行
3. **Update**：从已验证的来源提供更新后的内容
4. 检查 MEMORY.md 的行数，如果超过 100 行则建议压缩

## 结果文件结构 (Result File Schema)

`~/.claude/skills/skill-stocktake/results.json`：

**`evaluated_at`**：必须设置为评估完成时的实际 UTC 时间。
使用 Bash 获取：`date -u +%Y-%m-%dT%H:%M:%SZ`。绝对不要使用仅日期的近似值如 `T00:00:00Z`。

```json
{
  "evaluated_at": "2026-02-21T10:00:00Z",
  "mode": "full",
  "batch_progress": {
    "total": 80,
    "evaluated": 80,
    "status": "completed"
  },
  "skills": {
    "skill-name": {
      "path": "~/.claude/skills/skill-name/SKILL.md",
      "verdict": "Keep",
      "reason": "Concrete, actionable, unique value for X workflow",
      "mtime": "2026-01-15T08:30:00Z"
    }
  }
}
```

## 注意事项 (Caveats)

* 评估是盲评：无论来源（ECC、自建、自动提取）如何，对所有技能应用相同的检查清单
* 归档/删除操作始终需要用户明确确认
* 不要根据技能来源不同而采用不同的判定标准
