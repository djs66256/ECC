# Harness Adapter 兼容性矩阵 (Harness Adapter Compliance Matrix)

本矩阵是面向希望在多个编码 Harness 中跨平台使用 ECC 的团队的公共接入文档。它将跨 Harness 架构转化为一张实用评分卡：哪些功能目前可用，哪些仅支持指令，哪些需要适配器，以及操作者在信任某个环境之前应收集哪些证据。

ECC 的持久单元保留在共享源中：

- `skills/*/SKILL.md`
- `rules/`
- `commands/`
- `hooks/hooks.json`
- `scripts/hooks/`
- MCP 参考配置
- 会话与可观测性契约

各 Harness 专属文件应仅适配加载方式、事件结构、命令名称或平台限制。

## 合规状态 (Compliance States)

| 状态 | 含义 |
| --- | --- |
| 原生 (Native) | ECC 可直接为该 Harness 安装或验证其功能表面。 |
| 适配器驱动 (Adapter-backed) | ECC 拥有轻量适配器、插件或包表面，但各 Harness 之间的功能对等性存在差异。 |
| 指令驱动 (Instruction-backed) | ECC 可提供指导和文件，但该 Harness 未暴露 ECC 执行强制策略所需的运行时 Hook/会话表面。 |
| 仅作参考 (Reference-only) | 该工具作为设计参考或外部运行时有价值，但 ECC 尚未为其提供直接安装器或适配器。 |

## 兼容性矩阵 (Matrix)

以下矩阵由 `scripts/lib/harness-adapter-compliance.js` 渲染生成，并通过 `npm run harness:adapters -- --check` 验证。

<!-- harness-adapter-compliance:matrix-start -->
| Harness 或运行时 | 状态 | 已支持的资产 | 不支持或存在差异的功能表面 | 安装或接入方式 | 验证命令 | 风险说明 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code | 原生 (Native) | Claude 插件资产；skills（技能）；commands（命令）；hooks（钩子）；MCP 配置；本地规则；面向状态栏的工作流 | Claude 原生 Hook 并不意味着在其他 Harness 中具有同等功能 | `./install.sh --profile minimal --target claude`；Claude 插件安装 | `npm run harness:audit -- --format json`；`node scripts/session-inspect.js --list-adapters` | 避免默认加载所有 skill；保持 hooks 为可选加入并可审计。 |
| Codex | 指令驱动 (Instruction-backed) | `AGENTS.md`；Codex 插件元数据；skills；MCP 参考配置；命令模式 | 原生 Hook 强制机制和 Claude 斜杠命令语义不等价 | `./install.sh --profile minimal --target codex`；仓库本地 `AGENTS.md` 审查 | `npm run harness:audit -- --format json` | 除非存在 Codex 原生 Hook 表面，否则将 hooks 视为策略文本。 |
| OpenCode | 适配器驱动 (Adapter-backed) | OpenCode 包/插件元数据；共享 skills；MCP 配置；事件适配器模式 | 事件名称、插件打包和命令分发与 Claude Code 不同 | 本仓库中的 OpenCode 包或插件表面 | `node tests/scripts/build-opencode.test.js`；`npm run harness:audit -- --format json` | 将 hook 逻辑保留在共享脚本中，仅在边缘适配事件结构。 |
| Cursor | 适配器驱动 (Adapter-backed) | Cursor 规则；项目本地 skills；hook 适配器；共享脚本 | Cursor hook 事件和规则加载机制与 Claude Code 不同 | `./install.sh --profile minimal --target cursor` | `node tests/lib/install-targets.test.js`；`npm run harness:audit -- --format json` | Cursor 适配器必须保留现有项目规则，避免静默覆盖。 |
| Gemini | 指令驱动 (Instruction-backed) | Gemini 项目本地指令；共享 skills；规则；兼容性文档 | 不具备完整的 ECC Hook 对等性；生态移植版本必须记录与上游 ECC 的差异 | `./install.sh --profile minimal --target gemini` | `node tests/lib/install-targets.test.js` | 在 Gemini CLI 内完成端到端验证之前，将 Gemini 移植版本视为生态适配器。 |
| Zed | 适配器驱动 (Adapter-backed) | Zed 项目设置；扁平化项目规则；共享 skills；commands；agents | Zed 外部 agent 和原生 Agent Panel 权限机制并非 Claude hooks | `./install.sh --profile minimal --target zed` | `node tests/lib/install-targets.test.js`；`npm run harness:audit -- --format json` | 保持项目设置保守，不要将 BYOK/OpenRouter 密钥复制到 `.zed/` 中。 |
| dmux | 适配器驱动 (Adapter-backed) | 会话快照；tmux/worktree 编排状态；交接导出 | dmux 是一个编排运行时，并非 skills/rules 的安装目标 | `node scripts/session-inspect.js --list-adapters`；dmux 会话目标检查 | `node tests/lib/session-adapters.test.js` | 将 dmux 事件视为会话/运行时信号，而非仓库验证的替代品。 |
| Orca | 仅作参考 (Reference-only) | worktree 生命周期；审查状态；通知；提供者身份设计参考 | 目前尚无 ECC 安装器或直接适配器 | 用作 worktree/会话状态需求的对比参考 | `npm run observability:ready` | 不要引入产品特定假设；将经验转化为 ECC 事件字段。 |
| Superset | 仅作参考 (Reference-only) | 工作区预设；并行 agent 审查循环；worktree 隔离设计参考 | 目前尚无 ECC 安装器或直接适配器 | 用作工作区预设分类的对比参考 | `npm run observability:ready` | 保持 ECC 的可移植性；不要求桌面工作区即可获取基本价值。 |
| Ghast | 仅作参考 (Reference-only) | 终端原生窗格分组；cwd 分组；搜索；通知 | 目前尚无 ECC 安装器或直接适配器 | 用作终端优先会话分组的对比参考 | `node scripts/session-inspect.js --list-adapters` | 在添加可视化 UI 假设之前，优先保持终端人机工效。 |
| 纯终端 (Terminal-only) | 原生 (Native) | skills；rules；commands；scripts；harness 审计；可观测性就绪；交接 | 无外部 UI，除非显式运行脚本，否则无自动会话控制 | 克隆仓库；直接运行命令；对项目安装使用 minimal 配置 | `npm run harness:audit -- --format json`；`npm run observability:ready` | 这是回退契约；每个更高层级的适配器都应能够降级至此模式。 |
<!-- harness-adapter-compliance:matrix-end -->

## 评分卡接入路径 (Scorecard Onramp)

在请求 ECC 让团队或仓库环境更加自主之前，请按以下顺序执行：

```bash
npm run harness:adapters -- --check
npm run harness:audit -- --format json
npm run observability:ready
node scripts/session-inspect.js --list-adapters
node scripts/loop-status.js --json --write-dir .ecc/loop-status
```

将结果视为环境评分卡，而非产品徽章：

- `harness:adapters -- --check` 验证本公开矩阵仍然与适配器源数据和所需的证据字段保持一致。
- `harness:audit` 对工具覆盖率、上下文效率、质量门禁、记忆持久性、评估覆盖率、安全防护和成本效率进行评分。
- `observability:ready` 验证仓库仍然暴露本地状态、会话、工具活动、风险台账和发布接入等信号。
- `session-inspect --list-adapters` 显示当前环境中哪些会话表面实际上是可检查的。
- `loop-status --json` 为更长时间的自主运行创建机器可读的交接/状态负载。

## 数据驱动的评分卡契约 (Data-Backed Scorecard Contract)

每个适配器记录包含以下字段：

- `id`
- `state`
- `supported_assets`
- `unsupported_surfaces`
- `install_or_onramp`
- `verification_commands`
- `risk_notes`
- `last_verified_at`
- `owner`
- `source_docs`

如果某个公开适配器声明缺少安装路径、验证命令、风险说明、负责人、源文档或验证日期，验证器将判定为失败。

## 操作规则 (Operating Rules)

- 优先选择小型、可累加的适配器，而非为每个 Harness 创建专属分支。
- 在适配器拥有安装路径和验证命令之前，不得将其 Harness 称为"原生 (Native)"。
- 在强制策略仅基于指令而非运行时的情况下，如实标注 Codex、Gemini 和 Zed 的功能表面。
- 在 ECC 拥有直接适配器之前，将"仅作参考 (Reference-only)"的工具视为设计参考。
- 保持纯终端路径的健康状态；这是可移植性的底线。
