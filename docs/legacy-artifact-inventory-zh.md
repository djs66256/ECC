# 遗留工件清单 (Legacy Artifact Inventory)

本清单旨在防止遗留和过时工件的清理工作变成隐性问题。在发布工作将队列视为干净状态之前，每项工件都应归类为已落地（landed）、里程碑跟踪（milestone-tracked）、抢救分支（salvage branch）或归档/无需操作（archive/no-action）。

## 分类状态 (Classification States)

| 状态 | 含义 |
| --- | --- |
| 已落地 (Landed) | 有用的工作已移植到当前 `main` 分支并通过验证。 |
| 里程碑跟踪 (Milestone-tracked) | 有用的工作仍然存在，但归属于某个已命名的路线图里程碑。 |
| 抢救分支 (Salvage branch) | 有用的工作应通过一个新的维护者分支进行移植，并注明出处。 |
| 翻译/人工审查 (Translator/manual review) | 内容可能有用，但无法安全地自动导入。 |
| 归档/无需操作 (Archive/no-action) | 工件被有意保留或跳过；没有计划进行主动移植。 |

## 当前仓库扫描 (Current Repository Scan)

截至 2026-05-12，跟踪的仓库中没有 `_legacy-documents-*` 目录。

全新检查：

```sh
find . -type d -name '_legacy-documents-*' -print
```

预期结果：无输出。

目前通过文件名扫描找到的唯一遗留目录是 `legacy-command-shims/`。

ECC 工作区（umbrella workspace）还包含此跟踪检出（tracked checkout）之外的同级遗留 git 仓库。这些仓库被单独清查是有意为之，因为它们可能包含原始操作者上下文、本地设置、私人草稿或不应整体复制到公共仓库的未跟踪文件。

从 ECC 工作区目录进行的工作区级别全新检查：

```sh
find .. -maxdepth 1 -type d -name '_legacy-documents-*' -print | sort
```

预期结果：

```text
../_legacy-documents-ecc-context-2026-04-30
../_legacy-documents-ecc-everything-claude-code-2026-04-30
```

## 清单 (Inventory)

| 工件 (Artifact) | 状态 (State) | 依据 (Evidence) | 操作 (Action) |
| --- | --- | --- | --- |
| `_legacy-documents-*` 目录 | 归档/无需操作 (Archive/no-action) | 截至 2026-05-12，跟踪检出中不存在匹配的目录。 | 在发布前重新运行扫描。如果出现任何目录，在发布前将其添加到本表格中。 |
| `legacy-command-shims/` | 归档/无需操作 (Archive/no-action) | `legacy-command-shims/README.md` 说明这些已退役的短名称 shim 是选择性加入的，不再由默认插件命令界面加载。 | 保留作为显式兼容性归档。在没有迁移决策的情况下，不要将这些内容移回默认插件界面。 |
| 已关闭过时 PR 抢救台账 (Closed-stale PR salvage ledger) | 已落地 (Landed) | `docs/stale-pr-salvage-ledger.md` 记录了通过维护者 PR 恢复的有用过时工作。 | 继续使用台账模式处理未来的过时关闭。 |
| #1687 简体中文本地化收尾 | 翻译/人工审查 (Translator/manual review) | 大量安全子集已在 #1746-#1752 中落地；剩余部分已附加到 Linear ITO-55 等待语言所有者审查。 | 不要盲目 cherry-pick。如果有翻译审查通道开启，则按文档（docs）、命令（commands）、Agent、技能（skills）拆分；没有自动导入会成为发布阻塞。 |
| #1609 波斯语 README 翻译 | 翻译/人工审查 (Translator/manual review) | 记录在过时抢救台账中，已附加到 Linear ITO-55 等待语言所有者审查。 | 在没有波斯语审查员和当前目录更新的情况下，不要导入过时的 README/版本/计数文本。 |
| #1563 繁体中文 README 同步 | 翻译/人工审查 (Translator/manual review) | 记录在过时抢救台账中，已附加到 Linear ITO-55 等待语言所有者审查。 | 在没有繁体中文审查员和当前目录更新的情况下，不要导入过时的 README/版本/计数文本。 |
| #1564 土耳其语 README 同步 | 翻译/人工审查 (Translator/manual review) | 记录在过时抢救台账中，已附加到 Linear ITO-55 等待语言所有者审查。 | 在没有土耳其语审查员和当前目录更新的情况下，不要导入过时的 README/版本/计数文本。 |
| #1565 葡萄牙语（巴西）README 同步 | 翻译/人工审查 (Translator/manual review) | 记录在过时抢救台账中，已附加到 Linear ITO-55 等待语言所有者审查。 | 在没有葡萄牙语（巴西）审查员和当前目录更新的情况下，不要导入过时的 README/版本/计数文本。 |

## 工作区级别的遗留仓库 (Workspace-Level Legacy Repos)

这些同级仓库位于跟踪的 `everything-claude-code` 检出之外。它们是未来抢救工作的素材来源，而非可安装的发布资产。

| 工件 (Artifact) | 状态 (State) | 依据 (Evidence) | 操作 (Action) |
| --- | --- | --- | --- |
| `../_legacy-documents-ecc-everything-claude-code-2026-04-30` | 归档/无需操作 (Archive/no-action) | 独立遗留检出，位于 `fix/configure-ecc-skill-copy-paths-1483` 分支，提交 `b78ddbd0`；有用的 configure-ecc 和 install-path 概念已被当前安装文档和测试取代。该检出还包含未跟踪的本地化项目指南示例以及 Finder 重复文件 `skills/social-graph-ranker/SKILL 2.md`。 | 不要整体导入。如果 configure-ecc copy-root 回归问题再次出现，仅将此分支用作标明出处的考古参考，并通过新的维护者分支进行移植。将 Finder 重复文件排除在版本控制之外。 |
| `../_legacy-documents-ecc-context-2026-04-30` | 里程碑跟踪 (Milestone-tracked) | 归档的 `ECC-context` 仓库比其源仓库领先四个提交，包含上下文、行动计划（gameplan）、知识、营销、AgentShield 和 ECC 工具规划材料。它还包含本地/私有内容，如 `.env` 和本地设置。 | 保留作为路线图、发布、AgentShield 和 ECC 工具工作的净化提取源。切勿将原始上下文、密钥、个人路径、私有设置或未发布的草稿复制到此仓库。仅移植聚焦的、公开安全的内容并注明出处。 |

## 工作区遗留导入规则 (Workspace Legacy Import Rules)

在挖掘工作区级别的遗留仓库时：

1. 不要读取、打印、暂存或复制 `.env` 文件、令牌、OAuth 密钥、本地设置、个人路径或私有操作者上下文。
2. 不要导入原始的营销草稿、行动计划或聊天/上下文转储。
3. 仅将聚焦的、公开安全的想法提取到当前文档或代码中。
4. 在新的 PR 中注明来源的遗留仓库、分支、提交或过时 PR。
5. 使用与原生工作相同的测试和发布检查来验证结果。

## 遗留命令 Shims 内容 (Legacy Command Shim Contents)

兼容性归档当前包含 12 个已退役的命令 shim：

| Shim | 推荐的当前方向 |
| --- | --- |
| `agent-sort.md` | 在可用的情况下使用已维护的命令或技能路由。 |
| `claw.md` | 使用已维护的 `scripts/claw.js` / `npm run claw` 界面。 |
| `context-budget.md` | 使用已维护的令牌/上下文预算技能。 |
| `devfleet.md` | 使用已维护的 Agent/编排（orchestration）文档和技能。 |
| `docs.md` | 使用当前的文档和发布检查清单工作流。 |
| `e2e.md` | 使用已维护的 E2E 测试技能和测试脚本。 |
| `eval.md` | 使用评估框架（eval-harness）和验证循环（verification-loop）技能。 |
| `orchestrate.md` | 使用已维护的编排状态和工作树脚本。 |
| `prompt-optimize.md` | 使用提示优化器（prompt-optimizer）技能。 |
| `rules-distill.md` | 使用当前的规则和技能提取工作流。 |
| `tdd.md` | 使用 TDD 工作流和特定语言的测试技能。 |
| `verify.md` | 使用验证循环和特定包的验证技能。 |

## 发布规则 (Release Rule)

在任何 GA 或 rc 发布之前：

1. 重新运行 `_legacy-documents-*` 扫描。
2. 重新运行已关闭过时抢救台账检查。
3. 确认每个新发现的遗留工件都在本文件中有所体现。
4. 通过新的维护者 PR 移植有用的工作并注明出处。
5. 将归档/无需操作的工件排除在默认安装和插件加载之外。
