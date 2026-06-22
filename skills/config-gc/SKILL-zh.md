---
name: config-gc
description: 针对你的 Claude Code 配置进行垃圾回收。定期扫描 ~/.claude（技能、记忆、钩子、权限、MCP 服务器、缓存），寻找冗余、过时、孤立或低价值的项目，然后引导用户逐个确认删除。当用户说"清理我的配置"、"配置 GC"、"技能太多"、"审计我的设置"、"我的 .claude 太臃肿"或要求定期配置审查时使用。
metadata:
  origin: ECC
translated_from: config-gc/SKILL.md
translated_at: 2026-06-22
---

# Config GC — Claude Code 配置的垃圾回收

借鉴自运行时垃圾回收（Garbage Collection）：定期扫描那些不再被引用、冗余、过期或低价值的对象，并回收空间。关键区别在于：**这里的回收需要人类参与。绝不能自主删除。**

## 何时激活

- 用户要求清理、审计或精简其 Claude Code 配置
- 用户抱怨技能（skills）太多、钩子（hooks）嘈杂或会话启动缓慢
- 需要进行每月/定期配置审查
- 在安装大型技能包后（例如本仓库），用于调和与现有设置的重复

不适用于：清理项目源代码（那是重构）、清除聊天记录或卸载 Claude Code 本身。

## 设计理念

1. **只增不减的配置会泄漏。** 技能（skills）、记忆文件（memory files）、钩子（hooks）和权限（permissions）条目只会被不断添加。没有定期审查，它们就会悄然腐烂。
2. **定期审查优于一次性清理。** 大约每 30 天扫描一次，每次提出一小批候选对象。
3. **按渠道制定策略。** 每种积累类型（技能、钩子、权限……）都有各自的过期信号——不要一刀切。
4. **先软删除（Soft-delete）。** 重命名为 `.disabled` > 移动到 `~/.claude/_gc_trash/` > 真正删除。始终保留撤销路径。
5. **强制人类参与。** 每个候选对象都有独立的 `[y/n/skip]` 确认，没有"全部同意"的快捷方式。
6. **保留日志。** 每次 GC 运行都会追加到 `~/.claude/gc_log.md`：哪些被处理了、为什么以及如何撤销。

## 扫描渠道

| # | 渠道 | 路径 | 过时/冗余信号 |
|---|------|------|--------------------------------|
| 1 | 技能 (Skills) | `~/.claude/skills/*/` | 名称严重重复；近期对话记录中从未触发；与用户实际工作领域不匹配；SKILL.md 损坏或为空 |
| 2 | 记忆 (Memory) | `~/.claude/**/memory/*.md` + 索引文件 | 同一主题有多个索引条目；内容与较新条目矛盾；日期已过期；未在索引中的孤立文件；应合并的不足 100 词的片段 |
| 3 | 钩子 (Hooks) | `~/.claude/hooks/` + 设置 | 磁盘上存在但未被任何钩子配置引用的脚本；被重写取代的旧版本 |
| 4 | 权限 (Permissions) | `permissions.allow` 在 `settings.json` / `settings.local.json` 中 | 重复条目；已被通配符覆盖的特定条目（例如当 `Bash(*)` 已被允许时的 `Bash(git push)`）；过去实验的一次性授权 |
| 5 | MCP 服务器 (MCP Servers) | `~/.claude.json` 或项目 `.mcp.json` | 无法连接的服务器；功能重复的服务器；长期未使用的服务器 |
| 6 | 定时提醒/任务 (Scheduled Reminders/Jobs) | 用户存放的位置 | 已触发且超过 30 天的一次性任务；目标脚本已不存在的任务 |
| 7 | 项目历史 (Project History) | `~/.claude/projects/*/` | 过时的交接快照；被较新状态取代的会话记录 |
| 8 | 运行时缓存 (Runtime Caches) | `cache/`、`file-history/`、`logs/`、`shell-snapshots/` | 按大小和修改时间排序；推荐超过 30 天且体积较大的项目 |

## 工作流程

1. **扫描**所有渠道（或用户指定的子集）。收集候选对象信息：路径、渠道、标记信号、大小、最后修改时间。
2. **排序**按置信度（损坏/孤立 = 高；仅过期 = 低），并以编号表格形式呈现。每次运行上限约 20 个候选对象——GC 是周期性的，而非穷举性的。
3. **逐一确认。** 对每个候选对象展示证据，然后询问 `[y/n/skip]`。用户可以随时停止。
4. **软删除已确认项目**：对技能/钩子优先使用 `.disabled` 重命名，对文件优先使用 `_gc_trash/<date>/` 移动。权限条目存在于 JSON 中（无法添加注释）：备份设置文件，在 `gc_log.md` 中逐字记录每个被移除的条目，然后使用 `jq` 将其从 `allow` 数组中移除。仅在用户明确要求时才进行硬删除。
5. **记录**运行到 `~/.claude/gc_log.md`：时间戳、处理的项目、撤销说明。
6. **报告**：回收的空间大小、仍然健康的渠道、建议的下次审查日期。

## 示例扫描命令

孤立钩子脚本（渠道 3）——磁盘上存在但没有任何钩子配置引用的脚本：

```bash
for f in ~/.claude/hooks/*; do
  name=$(basename "$f")
  grep -rq "$name" ~/.claude/settings.json ~/.claude/settings.local.json 2>/dev/null \
    || echo "ORPHAN: $f"
done
```

冗余权限条目（渠道 4）——重复条目，以及被通配符遮蔽的特定授权：

```bash
jq -r '.permissions.allow[]' ~/.claude/settings.local.json | sort | uniq -d
if jq -e '.permissions.allow | index("Bash(*)")' ~/.claude/settings.local.json >/dev/null; then
  jq -r '.permissions.allow[]' ~/.claude/settings.local.json \
    | grep '^Bash(' | grep -vF 'Bash(*)'
fi
```

最大过时缓存（渠道 8）——使用 `du -k` 而非仅 GNU 支持的 `find -printf`，以便在 macOS/BSD 上也能运行：

```bash
find ~/.claude/file-history ~/.claude/shell-snapshots -type f -mtime +30 \
  -exec du -k {} + 2>/dev/null | sort -rn | head -20
```

带撤销路径的软删除（一次性捕获日期，使日志与目录保持一致）：

```bash
gc_date=$(date +%Y-%m-%d)
mkdir -p ~/.claude/_gc_trash/$gc_date
mv ~/.claude/skills/dead-skill ~/.claude/_gc_trash/$gc_date/
echo "$(date -Iseconds) moved skills/dead-skill -> _gc_trash/$gc_date/ (undo: mv back)" >> ~/.claude/gc_log.md
```

移除已确认冗余的权限条目（JSON 不支持注释——备份、记录、然后编辑）：

```bash
cp ~/.claude/settings.local.json ~/.claude/settings.local.json.bak
echo "$(date -Iseconds) removed permission entry: Bash(git push) (undo: restore from .bak or re-add)" >> ~/.claude/gc_log.md
jq '.permissions.allow -= ["Bash(git push)"]' ~/.claude/settings.local.json.bak \
  > ~/.claude/settings.local.json
```

## 反模式

- **批量批准。** 询问"全部 15 个都删除？[y/n]"违背了设计初衷。一个项目，一次决策。
- **首次通过就硬删除。** 如果没有 `_gc_trash/` 副本或 `.disabled` 重命名，那就是做错了。
- **将"旧"视为"死"。** 一个 60 天未触及的技能可能是季节性的（报税季、季度审查）。时长是一个信号，而非定论——这就是需要人类确认的原因。
- **通过截断来清理记忆。** 合并两个相互矛盾的记忆文件需要阅读两者并保留较新的事实，而不是删除较长的那个。
- **触碰 `~/.claude`**（或项目的 `.claude/`）之外的任何内容。配置 GC 从不进入源码树。

## 最佳实践

- 在大规模添加之后运行，而非仅按日历执行：安装一个包含 50 个技能包时，正是与现有技能出现重复的时刻。
- 当两个技能重叠时，优先禁用触发描述较弱的那一个——它可能本来也从未被触发过。
- 权限清理是每分钟投入价值最高的渠道：冗余的允许条目会使安全审查更加困难。
- 永远保留 `gc_log.md`。它很小，而且"我什么时候禁用了那个钩子以及为什么"这个问题出现的频率比你想象的要高。

## 相关技能

- `skill-stocktake`（技能盘点）——审计技能的*质量*；config-gc 审计技能的*存在性*。对 GC 后存留的技能进行盘点。
- `workspace-surface-audit`（工作空间表面审计）——补充性对应工具：推荐需要安装的内容。config-gc 是同一生命周期中的减法部分。
- `configure-ecc`——使用它安装技能后，运行 config-gc 来调和与已有设置的重复。
- `continuous-learning`（持续学习）——产生本技能后续审计的记忆文件。
- `security-review`（安全审查）——与权限渠道配合良好。
