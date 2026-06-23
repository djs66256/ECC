---
name: skill-stocktake
description: "用于审计 Claude 技能（skills）和命令（commands）的质量。支持快速扫描模式（仅扫描变更过的技能）和全面盘点模式，通过子代理（subagent）批次顺序评估。"
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# skill-stocktake

斜杠命令（Slash command，即 `/skill-stocktake`），用于使用质量检查清单（checklist）加 AI 整体判断（holistic judgment）来审计所有 Claude 技能（skills）和命令（commands）。支持两种模式：快速扫描（Quick Scan）用于近期变更的技能，全面盘点（Full Stocktake）用于完整审查。

## 范围（Scope）

该命令针对以下路径，**相对于其被调用的目录**：

| Path | Description |
|------|-------------|
| `~/.claude/skills/` | 全局技能（所有项目） |
| `{cwd}/.claude/skills/` | 项目级技能（如果该目录存在） |

**在第一阶段开始时，命令会明确列出已找到并扫描的路径。**

### 针对特定项目

若要包含项目级技能，请在该项目的根目录下运行：

```bash
cd ~/path/to/my-project
/skill-stocktake
```

如果项目没有 `.claude/skills/` 目录，则仅评估全局技能和命令。

## 模式（Modes）

| Mode | Trigger | Duration |
|------|---------|---------|
| Quick Scan (快速扫描) | `results.json` 存在（默认） | 5–10 分钟 |
| Full Stocktake (全面盘点) | `results.json` 不存在，或 `/skill-stocktake full` | 20–30 分钟 |

**结果缓存：** `~/.claude/skills/skill-stocktake/results.json`

## 快速扫描流程（Quick Scan Flow）

仅重新评估自上次运行以来发生变更的技能（5–10 分钟）。

1. 读取 `~/.claude/skills/skill-stocktake/results.json`
2. 运行：`bash ~/.claude/skills/skill-stocktake/scripts/quick-diff.sh \
         ~/.claude/skills/skill-stocktake/results.json`
   （项目目录从 `$PWD/.claude/skills` 自动检测；仅在需要时显式传入）
3. 如果输出为 `[]`：报告"自上次运行以来没有变更。"并停止
4. 仅使用相同的第二阶段标准重新评估那些变更过的文件
5. 保留之前结果中未变更的技能
6. 仅输出差异部分
7. 运行：`bash ~/.claude/skills/skill-stocktake/scripts/save-results.sh \
         ~/.claude/skills/skill-stocktake/results.json <<< "$EVAL_RESULTS"`

## 全面盘点流程（Full Stocktake Flow）

### 第一阶段 — 盘点（Phase 1 — Inventory）

运行：`bash ~/.claude/skills/skill-stocktake/scripts/scan.sh`

该脚本会枚举技能文件、提取前置元数据（frontmatter），并收集 UTC 修改时间。
项目目录从 `$PWD/.claude/skills` 自动检测；仅在需要时显式传入。
展示脚本输出的扫描摘要和盘点表格：

```
Scanning:
  ✓ ~/.claude/skills/         (17 files)
  ✗ {cwd}/.claude/skills/    (not found — global skills only)
```

| Skill | 7d use | 30d use | Description |
|-------|--------|---------|-------------|

### 第二阶段 — 质量评估（Phase 2 — Quality Evaluation）

启动一个 Agent 工具子代理（**通用代理，general-purpose agent**），传入完整的盘点和检查清单：

```text
Agent(
  subagent_type="general-purpose",
  prompt="
Evaluate the following skill inventory against the checklist.

[INVENTORY]

[CHECKLIST]

Return JSON for each skill:
{ \"verdict\": \"Keep\"|\"Improve\"|\"Update\"|\"Retire\"|\"Merge into [X]\", \"reason\": \"...\" }
"
)
```

子代理读取每个技能，应用检查清单，并返回每个技能的 JSON：

`{ "verdict": "Keep"|"Improve"|"Update"|"Retire"|"Merge into [X]", "reason": "..." }`

**分块建议：** 每次子代理调用处理约 20 个技能，以保持上下文可控。每完成一个块后，将中间结果保存到 `results.json`（`status: "in_progress"`）。

所有技能评估完成后：设置 `status: "completed"`，进入第三阶段。

**恢复检测：** 如果启动时发现 `status: "in_progress"`，则从第一个未评估的技能处恢复。

每个技能根据以下检查清单进行评估：

```
- [ ] 检查是否与其他技能内容重叠
- [ ] 检查是否与 MEMORY.md / CLAUDE.md 重叠
- [ ] 验证技术引用的时效性（如果存在工具名称/CLI 标志/API，使用 WebSearch）
- [ ] 考虑使用频率
```

裁决标准：

| Verdict | Meaning |
|---------|---------|
| Keep (保留) | 有用且当前有效 |
| Improve (改进) | 值得保留，但需要特定改进 |
| Update (更新) | 引用的技术已过时（使用 WebSearch 验证） |
| Retire (淘汰) | 质量低、过时或成本不对称 |
| Merge into [X] (合并到[X]) | 与另一技能有大量重叠；指定合并目标 |

评估是 **AI 整体判断（holistic AI judgment）** — 不是数值评分。指导维度包括：
- **可操作性（Actionability）**：包含可立即操作的代码示例、命令或步骤
- **范围匹配（Scope fit）**：名称、触发条件和内容一致；不过宽或过窄
- **独特性（Uniqueness）**：其价值不可被 MEMORY.md / CLAUDE.md / 其他技能替代
- **时效性（Currency）**：在当前环境中技术引用仍然有效

**原因质量要求** — `reason` 字段必须自成体系并能支持决策：
- 不要仅写"unchanged" — 始终重申核心证据
- 对于 **Retire（淘汰）**：说明（1）发现了什么具体缺陷，（2）哪些内容可以替代相同需求
  - 差：`"已被取代"`
  - 好：`"已设置 disable-model-invocation: true；已被 continuous-learning-v2 取代，该技能覆盖了所有相同的模式并增加了置信度评分。无剩余独特内容。"`
- 对于 **Merge（合并）**：命名目标并描述要整合的内容
  - 差：`"与 X 重叠"`
  - 好：`"42 行薄内容；chatlog-to-article 的步骤 4 已覆盖相同的工作流。将'文章角度'提示作为注释整合到该技能中。"`
- 对于 **Improve（改进）**：描述所需的具体变更（哪个部分、什么操作、相关目标大小）
  - 差：`"太长"`
  - 好：`"276 行；'框架对比'章节（L80–140）与 ai-era-architecture-principles 重复；删除该部分以缩减至约 150 行。"`
- 对于 **Keep（保留）**（快速扫描中仅 mtime 变更）：重申原始裁决的理由，不要写"unchanged"
  - 差：`"未变更"`
  - 好：`"mtime 已更新但内容未变。唯一的 Python 引用被 rules/python/ 显式导入；未发现重叠内容。"`

### 第三阶段 — 摘要表格（Phase 3 — Summary Table）

| Skill | 7d use | Verdict | Reason |
|-------|--------|---------|--------|

### 第四阶段 — 整合（Phase 4 — Consolidation）

1. **Retire（淘汰）/ Merge（合并）**：在向用户确认之前，提供每个文件的详细理由：
   - 发现了什么具体问题（重叠、过时、损坏的引用等）
   - 哪些替代内容覆盖了相同的功能（对于 Retire：哪个现有的技能/规则；对于 Merge：目标文件以及要整合的内容）
   - 移除的影响（任何依赖的技能、MEMORY.md 引用或受影响的工作流）
2. **Improve（改进）**：提出具体的改进建议及理由：
   - 要更改什么以及为什么（例如："将 430 行缩减至 200 行，因为 X/Y 部分重复了 python-patterns"）
   - 由用户决定是否执行
3. **Update（更新）**：提供已检查来源的更新内容
4. 检查 MEMORY.md 行数；如果超过 100 行，建议压缩

## 结果文件格式（Results File Schema）

`~/.claude/skills/skill-stocktake/results.json`：

**`evaluated_at`**：必须设置为评估完成时的实际 UTC 时间。
通过 Bash 获取：`date -u +%Y-%m-%dT%H:%M:%SZ`。切勿使用仅包含日期的近似值如 `T00:00:00Z`。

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

## 备注（Notes）

- 评估是盲评的：相同的检查清单适用于所有技能，无论其来源如何（ECC、自创、自动提取）
- 归档/删除操作始终需要用户显式确认
- 不根据技能来源区分裁决
