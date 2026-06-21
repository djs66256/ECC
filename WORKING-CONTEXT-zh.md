# 工作上下文

最后更新：2026-04-08

## 目的

面向 agent、skill、command、hook、规则、安装面以及 ECC 2.0 平台建设的公共 ECC 插件仓库。

## 当前状态

- 默认分支：`main`
- 公开发布面已对齐至 `v1.10.0`
- 公共目录实际数据为 `47` 个 agent、`79` 个 command 和 `181` 个 skill
- 公共插件 slug 现为 `ecc`；为保持兼容性，仍支持旧版 `everything-claude-code` 安装路径
- 发布讨论：#1272
- ECC 2.0 已在仓库中构建并可用，但仍处于 alpha 阶段，尚未正式发布
- 主要日常运营工作：
  - 保持默认分支绿色通过
  - 公共 PR 积压已清零，继续从 `main` 进行基于 issue 的修复
  - 继续 ECC 2.0 控制面和操作面的建设

## 当前约束

- 不得仅凭标题或提交摘要进行合并。
- 已发布的 ECC 面中不得安装任意外部运行时。
- 当重叠确实存在且无需运行时分离时，应合并重叠的 skill、hook 或 agent。

## 活跃队列

- PR 积压：已减少但仍活跃；仅持续进行安全的 ECC 原生变更的直接移植，并关闭重叠、过时的生成器及未经审计的外部运行时通道
- 上游分支积压仍需选择性挖掘和清理：
  - `origin/feat/hermes-generated-ops-skills` 仍有三个独立提交，但只应从中回收可复用的 ECC 原生 skill
  - 多个 `origin/ecc-tools/*` 自动化分支已过时，确认无独特价值后应予清理
- 产品：
  - 选择性安装清理
  - 控制面原语
  - 操作面
  - 自改进 skill
  - 保持 `agent.yaml` 的导出与已发布的 `commands/` 和 `skills/` 目录一致，确保现代安装面不会静默丢失命令注册
- Skill 质量：
  - 重写面向内容的 skill，使其使用基于源的语音建模
  - 移除通用大模型修辞、模板化 CTA 模式和强加的平台刻板印象
  - 继续逐一审计重叠或低信号 skill 内容
  - 将仓库指导和贡献流程迁移到 skill 优先模式，command 仅保留为显式兼容垫片
  - 添加封装连接面的操作 skill，而非仅暴露原始 API 或割裂的原语
  - 落地规范语音系统、网络优化通道和可复用 Manim 解释器通道
- 安全：
  - 保持依赖项状态干净
  - 保持自包含的 hook 和 MCP 行为

## 开放 PR 分类

- 在 2026-04-01 依据积压清理/合并策略关闭：
  - `#1069` `feat: add everything-claude-code ECC bundle`
  - `#1068` `feat: add everything-claude-code-conventions ECC bundle`
  - `#1080` `feat: add everything-claude-code ECC bundle`
  - `#1079` `feat: add everything-claude-code-conventions ECC bundle`
  - `#1064` `chore(deps-dev): bump @eslint/js from 9.39.2 to 10.0.1`
  - `#1063` `chore(deps-dev): bump eslint from 9.39.2 to 10.1.0`
- 在 2026-04-01 关闭，因为内容来自外部生态系统，应仅通过手动 ECC 原生重新移植落地：
  - `#852` openclaw-user-profiler
  - `#851` openclaw-soul-forge
  - `#640` harper skills
- 需要全面差异审计的候选原生支持：
  - `#1055` Dart / Flutter 支持
  - `#1043` C# 审查和 .NET skill
- 审计后落地的直接移植候选：
  - `#1078` 管控的 Claude hook 重新安装的去重 hook-id
  - `#844` ui-demo skill
  - `#1110` 安装时 Claude hook 根路径解析
  - `#1106` 可移植的 Codex Context7 密钥提取
  - `#1107` Codex 基线合并及示例 agent-role 同步
  - `#1119` 过时的 CI/lint 清理，仍包含安全的低风险修复
- 全面审计后在 ECC 内部移植或重建：
  - `#894` Jira 集成
  - `#814` + `#808` 重建为统一的单条通知通道，面向 Opencode 及跨框架面

## 接口

- 公共事实来源：GitHub Issues 和 PR
- 内部执行事实来源：ECC 项目下关联的 Linear 工作项
- 当前关联的 Linear 项：
  - `ECC-206` 生态系统 CI 基线
  - `ECC-207` PR 积压审计和合并策略执行
  - `ECC-208` 上下文卫生
  - `ECC-210` skill 优先工作流迁移与 command 兼容性退役

## 更新规则

仅保留当前冲刺、阻塞项和下一步行动的详细信息。已完成的工作在不再直接影响执行时，应汇总到存档或仓库文档中。

## 最新执行记录

- 2026-04-05：继续 `#1213` 重叠清理，将 `coding-standards` 缩小到跨项目约定基线层而非直接删除。该 skill 现在明确将详细的 React/UI 指引指向 `frontend-patterns`，后端/API 结构指向 `backend-patterns` / `api-design`，仅保留可复用的命名、可读性、不变性和代码质量期望。
- 2026-04-05：针对 OpenCode 发布路径添加了打包回归防护，因为 `#1287` 显示已发布的 `v1.10.0` 构件仍为过时版本。`tests/scripts/build-opencode.test.js` 现在断言 `npm pack --dry-run` 的 tarball 包含 `.opencode/dist/index.js` 以及编译后的插件/工具入口点，以确保未来发布不会静默遗漏已构建的 OpenCode 负载。
- 2026-04-05：为 `#829` 落地了 `skills/agent-introspection-debugging`，作为 ECC 原生的自我调试框架。它有意采用指引优先而非虚假运行时自动化：捕获故障状态、对模式进行分类、应用最小的受控恢复操作，然后生成结构化自省报告并在适当时移交给 `verification-loop` / `continuous-learning-v2`。
- 2026-04-05：修复了最新直接移植后 `main` 分支 npm CI 的中断。`package-lock.json` 在 `globals` 开发依赖项（`^17.1.0` vs `^17.4.0`）上落后于 `package.json`，导致所有基于 npm 的 GitHub Actions 工作在 `npm ci` 时失败。已刷新锁文件，验证了 `npm ci --ignore-scripts`，其余混合锁工作空间保持不变。
- 2026-04-05：从 `#1221` 直接移植了有用的可发现性部分，未重复创建第二个医疗合规系统。添加了 `skills/hipaa-compliance/SKILL.md` 作为轻量级 HIPAA 专用入口点，指向规范的 `healthcare-phi-compliance` / `healthcare-reviewer` 通道，并将两个医疗隐私 skill 接入 `security` 安装模块以支持选择性安装。
- 2026-04-05：将经过审计的区块链/web3 安全通道从 `#1222` 直接移植到 `main`，作为四个自包含 skill：`defi-amm-security`、`evm-token-decimals`、`llm-trading-agent-security` 和 `nodejs-keccak256`。这些现已成为 `security` 安装模块的一部分，而非以未合并的分支 PR 存在。
- 2026-04-05：直接在 `main` 上完成了对 `#1203` 的有用回收。`skills/security-bounty-hunter`、`skills/api-connector-builder` 和 `skills/dashboard-builder` 现在以 ECC 原生重写形式存在于仓库中，取代了较薄的原始社区草稿。原 PR 应视为已被取代而非合并。
- 2026-04-02：`ECC-Tools/main` 发布了 `9566637`（`fix: prefer commit lookup over git ref resolution`）。通过在 `git.getRef` 之前优先使用显式提交解析，并添加了对 pull ref 和纯分支 ref 的回归覆盖，PR 分析问题现已在应用仓库中修复。此仓库中镜像的公共跟踪 issue `#1184` 已作为上游已解决关闭。
- 2026-04-02：将 `#1043` 中干净的原生支持核心直接移植到 `main`：`agents/csharp-reviewer.md`、`skills/dotnet-patterns/SKILL.md` 和 `skills/csharp-testing/SKILL.md`。这填补了现有 C# 规则/文档提及与实际已发布 C# 审查/测试指引之间的空白。
- 2026-04-02：将 `#1055` 中干净的原生支持核心直接移植到 `main`：`agents/dart-build-resolver.md`、`commands/flutter-build.md`、`commands/flutter-review.md`、`commands/flutter-test.md`、`rules/dart/*` 和 `skills/dart-flutter-patterns/SKILL.md`。skill 路径已接入当前 `framework-language` 模块，而非重放旧版 PR 中单独的 `flutter-dart` 模块布局。
- 2026-04-02：经差异审计后关闭了 `#1081`。该 PR 仅向规范的 `x-api` skill 中添加了外部 X/Twitter 后端（`Xquik` / `x-twitter-scraper`）的厂商营销文档，而非贡献 ECC 原生能力。
- 2026-04-02：从 `#894` 直接移植了有用的 Jira 通道，但做了清理以符合当前供应链策略。`commands/jira.md`、`skills/jira-integration/SKILL.md` 以及 `mcp-configs/mcp-servers.json` 中固定的 `jira` MCP 模板已入库，而该 skill 不再告知用户通过 `curl | bash` 安装 `uv`。`jira-integration` 归类在 `operator-workflows` 下以供选择性安装。
- 2026-04-02：经全面差异审计后关闭了 `#1125`。该 bundle/skill-router 通道硬编码了许多不存在或非规范的面，并创建了第二个路由抽象而非轻量的 ECC 原生索引层。
- 2026-04-02：经全面差异审计后关闭了 `#1124`。新增的 agent 名录写得颇有见地，但它用第二个竞争的目录（`dispatch`、`explore`、`verifier`、`executor` 等）重复了现有 ECC agent 面，而非加强已在仓库中的规范 agent。
- 2026-04-02：经全面差异审计后关闭了整个 Argus 集群 `#1098`、`#1099`、`#1100`、`#1101` 和 `#1102`。五个 PR 的共同失败模式相同：将外部多 CLI 调度视为已发布 ECC 面的一级运行时依赖。任何有用的协议思路应稍后重新移植到 ECC 原生的编排、审查或反思通道中，且不带外部 CLI 扇出假设。
- 2026-04-02：之前待处理的原生支持/集成队列（`#1081`、`#1055`、`#1043`、`#894`）现已通过直接移植或关闭策略完全解决。活跃的公共 PR 队列当前为零；下一个重点仍然是基于 issue 的主线修复和 CI 健康，而非积压 PR 的接收。
- 2026-04-01：`main` 分支的 CI 已在本地恢复，`1723/1723` 测试全部通过，并完成了锁文件和 hook 验证修复。
- 2026-04-01：自动生成的 ECC bundle PR `#1068` 和 `#1069` 已关闭而非合并；有用的想法必须经过显式差异审计后手动移植。
- 2026-04-01：主版本 ESLint 升级 PR `#1063` 和 `#1064` 已关闭；仅在计划中的 ESLint 10 迁移通道内重新审视。
- 2026-04-01：通知 PR `#808` 和 `#814` 被识别为重叠，应重建为一个统一功能而非以并行分支形式落地。
- 2026-04-01：外部来源的 skill PR `#640`、`#851` 和 `#852` 已根据新引入策略关闭；稍后从经过审计的来源复制想法，而非直接合并品牌化/来源导入的 PR。
- 2026-04-01：`ecc2/Cargo.lock` 上剩余的 GitHub 低级安全建议已通过将 `ratatui` 升级到 `0.30`（搭配 `crossterm_0_28`）解决，这同时将传递依赖 `lru` 从 `0.12.5` 更新到 `0.16.3`。`cargo build --manifest-path ecc2/Cargo.toml` 仍可通过。
- 2026-04-01：将 `#834` 的安全核心直接移植到 `main`，而非整体合并 PR。这包括更严格的安装计划验证、跳过不支持的模块树的反重力目标过滤、英语及 zh-CN 文档的跟踪目录同步，以及专用的 `catalog:sync` 写入模式。
- 2026-04-01：仓库目录数据现已在跟踪的英语和 zh-CN 文档上同步为 `36` 个 agent、`68` 个 command 和 `142` 个 skill。
- 2026-04-01：文档、脚本和测试中的遗留表情符号和非必要符号使用已规范化，以保持 unicode 安全检查通道绿色通过且不削弱检查本身。
- 2026-04-01：`#834` 中剩余的自包含部分 `docs/zh-CN/skills/browser-qa/SKILL.md` 已直接移植到仓库中。提交后，`#834` 应作为已被直接移植取代而关闭。
- 2026-04-01：内容 skill 清理从 `content-engine`、`crosspost`、`article-writing` 和 `investor-outreach` 开始。新方向是源优先的语音捕获、显式的反套路禁令以及无强制的平台角色切换。
- 2026-04-01：`node scripts/ci/check-unicode-safety.js --write` 清理了剩余带表情符号的 Markdown 文件，包括多个 `remotion-video-creation` 规则文档和一个旧的本地计划笔记。
- 2026-04-01：核心英语仓库面已转向 skill 优先姿态。README、AGENTS、插件元数据和贡献者指引现在将 `skills/` 视为规范来源，`commands/` 在迁移期间作为传统的斜杠命令兼容层。
- 2026-04-01：后续 bundle 清理关闭了 `#1080` 和 `#1079`，这些是生成的 `.claude/` bundle PR，重复了 command 优先的脚手架而非发布规范的 ECC 源变更。
- 2026-04-01：将 `#1078` 的有用核心直接移植到 `main`，但收紧实现使得旧的无 ID hook 安装在第一次重新安装时就能干净去重，而非第二次。向 `hooks/hooks.json` 添加了稳定的 hook ID，在 `mergeHookEntries()` 中添加了语义回退别名，以及涵盖从前 ID 设置升级的回归测试。
- 2026-04-01：将明显的 command/skill 重复项折叠为轻量遗留垫片，使得 `skills/` 现在持有 NanoClaw、context-budget、DevFleet、docs lookup、E2E、evals、编排、提示优化、规则提炼、TDD 和验证的维护主体。
- 2026-04-01：将 `#844` 的自包含核心直接移植到 `main` 作为 `skills/ui-demo/SKILL.md`，并在 `media-generation` 安装模块下注册，而非整体合并 PR。
- 2026-04-01：添加了首个连接工作流操作通道作为 ECC 原生 skill，而非将面保留为原始插件或 API：`workspace-surface-audit`、`customer-billing-ops`、`project-flow-ops` 和 `google-workspace-ops`。这些在新的 `operator-workflows` 安装模块下跟踪。
- 2026-04-01：将未解决的 hook 路径 PR 通道中的真实修复直接移植到活动安装程序中。Claude 安装现在在 `settings.json` 和复制的 `hooks/hooks.json` 中都将 `${CLAUDE_PLUGIN_ROOT}` 替换为具体的安装根路径，这确保了 PreToolUse/PostToolUse hook 在插件管理的环境注入之外也能正常工作。
- 2026-04-01：将 `scripts/sync-ecc-to-codex.sh` 中仅 GNU 支持的 `grep -P` 解析器替换为用于 Context7 密钥提取的可移植 Node 解析器。添加了源码级回归覆盖，以确保 BSD/macOS 的同步不会回退到不可移植的解析方式。
- 2026-04-01：直接移植后的目标回归套件全部绿色通过：`tests/scripts/install-apply.test.js`、`tests/scripts/sync-ecc-to-codex.test.js` 和 `tests/scripts/codex-hooks.test.js`。
- 2026-04-01：将 `#1107` 的有用核心直接移植到 `main` 作为仅追加的 Codex 基线合并。`scripts/sync-ecc-to-codex.sh` 现在从 `.codex/config.toml` 填充缺失的非 MCP 默认值，将示例 agent 角色文件同步到 `~/.codex/agents`，并保留用户配置而非替换它。添加了对稀疏配置和隐式父表的回归覆盖。
- 2026-04-01：将 `#1119` 中安全的低风险清理直接移植到 `main`，而非保留过时的 CI PR。这包括 `.mjs` 的 eslint 处理、更严格的 null 检查、bash-log 测试中的 Windows home-dir 覆盖以及更长的 Trae shell-test 超时时间。
- 2026-04-01：添加了 `brand-voice` 作为规范的源派生写作风格系统，并将内容通道改为将其视为共享语音事实来源，而非在多个 skill 之间重复部分风格启发式规则。
- 2026-04-01：添加了 `connections-optimizer` 作为面向 X 和 LinkedIn 的审查优先社交图谱重组工作流，包含显式修剪模式、浏览器回退预期和 Apple Mail 草稿撰写指引。
- 2026-04-01：添加了 `manim-video` 作为可复用的技术解释器通道，并为其初始化了一个起始网络图场景，使得启动和系统动画不再依赖一次性临时脚本。
- 2026-04-02：重新提取了 `social-graph-ranker` 作为独立原语，因为加权桥衰减模型在完整线索工作流之外也可复用。`lead-intelligence` 现在指向它以获得规范的图谱排名，而非内联携带完整算法说明；而 `connections-optimizer` 仍作为更广泛的操作层，负责修剪、添加和对外审查包。
- 2026-04-02：将相同的合并规则应用于写作通道。`brand-voice` 仍为规范语音系统，而 `content-engine`、`crosspost`、`article-writing` 和 `investor-outreach` 现在仅保留工作流特定的指引，而非重复第二个 Affaan/ECC 语音模型或在多处重复完整的禁令列表。
- 2026-04-02：根据现有策略关闭了新自动生成的 bundle PR `#1182` 和 `#1183`。来自生成器输出的有用想法必须手动移植到规范仓库面，而非整体合并 `.claude`/bundle PR。
- 2026-04-02：将 `#1164` 中安全的一文件 macOS observer 修复直接移植到 `main`，作为 `continuous-learning-v2` 懒启动锁定的 POSIX `mkdir` 回退方案，然后将该 PR 作为已被直接移植取代关闭。
- 2026-04-02：将 `#1153` 的安全核心直接移植到 `main`：orchestration/docs 面的 markdownlint 清理，以及 `install-apply` / `repair` 测试中的 Windows `USERPROFILE` 和路径规范化修复。安装仓库依赖后的本地验证：`node tests/scripts/install-apply.test.js`、`node tests/scripts/repair.test.js` 和针对性的 `yarn markdownlint` 全部通过。
- 2026-04-02：将 `#1122` 中安全的 web/前端规则通道直接移植到 `rules/web/`，但调整了 `rules/web/hooks.md` 以优先使用项目本地工具并避免远程一次性包执行示例。
- 2026-04-02：将 `#1127` 中的设计质量提醒适配到当前 ECC hook 架构，包含本地 `scripts/hooks/design-quality-check.js`、Claude 的 `hooks/hooks.json` 接线、Cursor 的 `after-file-edit.js` 接线以及 `tests/hooks/design-quality-check.test.js` 中的专用 hook 覆盖。
- 2026-04-02：在 `main` 上通过 `16e9b17` 修复了 `#1141`。Observer 生命周期现在感知会话而非完全分离：`SessionStart` 写入项目范围的租约，`SessionEnd` 移除该租约并在最终租约消失时停止 observer，`observe.sh` 记录项目活动，`observer-loop.sh` 现在在没有租约时退出空闲状态。通过 `bash -n`、`node tests/hooks/observer-memory.test.js`、`node tests/integration/hooks.test.js`、`node scripts/ci/validate-hooks.js hooks/hooks.json` 和 `node scripts/ci/check-unicode-safety.js` 完成了目标验证。
- 2026-04-02：修复了 `#1070` 背后剩余的仅 Windows hook 回归，方法是让 `scripts/lib/utils.js#getHomeDir()` 在回退到 `os.homedir()` 之前优先考虑显式的 `HOME` / `USERPROFILE` 覆盖。这恢复了 Windows 上 hook 集成运行的测试隔离 observer 状态路径。在 `tests/lib/utils.test.js` 中添加了回归覆盖。通过 `node tests/lib/utils.test.js`、`node tests/integration/hooks.test.js`、`node tests/hooks/observer-memory.test.js` 和 `node scripts/ci/check-unicode-safety.js` 完成了目标验证。
- 2026-04-02：将 `#1022` 的 NestJS 支持直接移植到 `main` 作为 `skills/nestjs-patterns/SKILL.md`，并将其接入 `framework-language` 安装模块。之后同步了仓库目录（`38` 个 agent、`72` 个 command、`156` 个 skill）并更新了文档，使 NestJS 不再被列为未填补的框架空白。
- 2026-04-05：发布了 `846ffb7`（`chore: ship v1.10.0 release surface refresh`）。这更新了 README/插件元数据/包版本，同步了显式插件 agent 清单，更新了过时的 star/fork/贡献者数量，创建了 `docs/releases/1.10.0/*`，标记并发布了 `v1.10.0`，并在 #1272 发布了公告讨论。
- 2026-04-05：在 `6eba30f` 中回收了可复用的 Hermes 分支操作 skill，而未重放整个分支。添加了 `skills/github-ops`、`skills/knowledge-ops` 和 `skills/hookify-rules`，将其接入安装模块，并重新同步仓库至 `159` 个 skill。`knowledge-ops` 明确适配了当前工作空间模型：实时代码在克隆仓库中，活跃事实在 GitHub/Linear 中，更广泛的非代码上下文在 KB/归档层中。
- 2026-04-05：在 `db6d52e` 中修复了剩余的 OpenCode npm-publish 空白。根包现在在 `prepack` 期间构建 `.opencode/dist`，在发布的 tarball 中包含编译后的 OpenCode 插件资源，并带有专用回归测试（`tests/scripts/build-opencode.test.js`），使得该包不再仅为该面发布原始 TypeScript 源码。
- 2026-04-05：添加了 `skills/council`，从 `#1193` 直接移植了安全的 `code-tour` 通道，并将仓库重新同步至 `162` 个 skill。`code-tour` 保持自包含，仅生成带有真实文件/行锚点的 `.tours/*.tour` 产物；skill 内部不假设任何外部运行时或扩展安装。
- 2026-04-05：在部署了 `ECC-Tools/main` 修复 `f615905` 后，关闭了最新一轮自动生成的 ECC bundle PR（`#1275`-`#1281`），该修复现在阻止仓库级别的 issue-comment `/analyze` 请求打开重复的 bundle PR，同时仍允许 PR 线程的重试分析针对不可变的 head SHA 运行。
- 2026-04-05：通过将 `agents/seo-specialist.md` 和 `skills/seo/SKILL.md` 直接移植到 `main` 填补了 SEO 空白，然后将 `skills/seo` 接入 `business-content`。这解决了 `team-builder` 中对 SEO 专家的过时引用，并将公共目录提升至 `39` 个 agent 和 `163` 个 skill，无需整体合并过时 PR。
- 2026-04-05：将 `#1214` 中有用的通用规则变更直接回收至 `rules/common/coding-style.md` 和 `rules/common/testing.md`（KISS/DRY/YAGNI 提醒、命名约定、代码异味指导、AAA 风格测试指导），然后关闭了原始的混合删除 PR。该 PR 中广泛的 skill 删除被有意不予重放。
- 2026-04-05：通过 `bf5961e` 修复了 `.github/workflows/monthly-metrics.yml` 中的过时行 bug。该工作流现在刷新 issue `#1087` 中当前月份的行，而非在月份已存在时提前返回；已派发的运行将 4 月快照更新为当前的 star/fork/发布数量。
- 2026-04-05：从分叉的 Hermes 分支中回收了有用的成本控制工作流，作为轻量 ECC 原生操作 skill，而非重放整个分支。`skills/ecc-tools-cost-audit/SKILL.md` 现已接入 `operator-workflows`，专注于兄弟仓库 `ECC-Tools` 中的 webhook -> queue -> worker 追踪、燃烧控制、配额绕过、高级模型泄漏和重试扇出。
- 2026-04-05：在 `753da37` 中添加了 `skills/council/SKILL.md`，作为 ECC 原生的四语音决策工作流。保留了 PR `#1254` 中有用的协议，但显式移除了影子 `~/.claude/notes` 写入路径，转而使用 `knowledge-ops`、`/save-session` 或直接的 GitHub/Linear 更新（当决策变更重要时）。
- 2026-04-05：从 PR `#1243` 将安全的 `globals` 升级直接移植到 `main` 作为 council 通道的一部分，并将该 PR 作为已被取代关闭。
- 2026-04-05：经全面审计后关闭了 PR `#1232`。提议的 `skill-scout` 工作流与当前的 `search-first`、`/skill-create` 和 `skill-stocktake` 重叠；如果后续需要专用的市场发现层，应基于当前安装/目录模型重建，而非以并行发现路径落地。
- 2026-04-05：从 PR `#1209` 将安全的本地化 README 切换器修复直接移植到 `main`，而非整体合并文档 PR。导航现在在本地化 README 切换器中一致地包含 `Português (Brasil)` 和 `Türkçe`，同时保持较新的本地化正文内容不变。
- 2026-04-05：从 `main` 移除了过时的 InsAIts 已发布面。ECC 不再发布外部 Python MCP 入口、选择加入的 hook 接线、包装器/监控脚本或 `insa-its` 的当前文档提及；变更日志历史保留，但实时产品面现已完全回归 ECC 原生。
- 2026-04-05：回收了可复用的 Hermes 生成的操作工作流通道，未重放整个分支。添加了六个 ECC 原生顶级 skill 替代旧的嵌套 `skills/hermes-generated/*` 树：`automation-audit-ops`、`email-ops`、`finance-billing-ops`、`messages-ops`、`research-ops` 和 `terminal-ops`。`research-ops` 现在封装现有研究栈，其他五个扩展了 `operator-workflows`，且不引入任何外部运行时假设。
- 2026-04-05：添加了 `skills/product-capability` 以及 `docs/examples/product-capability-template.md`，作为 issue `#1185` 的规范 PRD-to-SRS 通道。这是 ECC 原生能力契约步骤，介于模糊的产品意图与实现之间，位于 `business-content` 中而非衍生出并行的规划子系统。
- 2026-04-05：收紧了 `product-lens` 使其不再与新的能力契约通道重叠。`product-lens` 现在明确负责产品诊断/概览验证，而 `product-capability` 负责实现就绪的能力计划和 SRS 风格约束。
- 2026-04-05：继续 `#1213` 清理：从导出的清单/文档中移除对已删除的 `project-guidelines-example` skill 的过时引用，并将 `continuous-learning` v1 标记为受支持的遗留路径，带有显式移交到 `continuous-learning-v2`。
- 2026-04-05：从 `docs/ko-KR` 和 `docs/zh-CN` 移除了最后一个孤立的本地化 `project-guidelines-example` 文档。该模板现在仅存在于 `docs/examples/project-guidelines-template.md`，匹配当前仓库面并避免为已删除的 skill 发布翻译文档。
- 2026-04-05：添加了 `docs/HERMES-OPENCLAW-MIGRATION.md` 作为 issue `#1051` 的当前公共迁移指南。它将 Hermes/OpenClaw 重新定义为需要提炼的来源系统而非最终运行环境，并将调度器、调度、内存、skill 和服务层映射到已有的 ECC 原生面和 ECC 2.0 积压项上。
- 2026-04-05：从 issue `#916` 落地了 `skills/agent-sort` 和遗留的 `/agent-sort` 垫片，作为 ECC 原生的选择性安装工作流。它使用具体的仓库证据将 agent、skill、command、规则、hook 和附加项分类为 DAILY 与 LIBRARY 两个桶，然后将安装变更移交给 `configure-ecc` 而非创建并行的安装器。目录数据现为 `39` 个 agent、`73` 个 command 和 `179` 个 skill。
- 2026-04-05：将安全的仅 README 切片 `#1285` 直接移植到 `main`，而非合并分支：添加了一个小的 `Community Projects` 部分，使下游团队可以链接基于 ECC 构建的公共工作，而不改变安装、安全或运行时面。在审查中拒绝了 `#1286`，因为它添加了一个外部第三方 GitHub Action（`hashgraph-online/codex-plugin-scanner`），不符合当前供应链策略。
- 2026-04-05：通过全面差异重新审计了 `origin/feat/hermes-generated-ops-skills`。该分支仍不可合并：它删除了当前 ECC 原生面、回退了打包/安装元数据并移除了较新的 `main` 内容。继续选择性回收策略，而非分支合并。
- 2026-04-05：从 Hermes 分支选择性回收了 `skills/frontend-design` 作为自包含的 ECC 原生 skill，镜像到 `.agents`，接入 `framework-language`，并在验证后将目录同步至 `180` 个 skill。该分支本身仍仅作参考，直到每个剩余的独特文件被有意移植或拒绝。
- 2026-04-05：从 Hermes 分支选择性回收了 `hookify` 命令包以及配套的 `conversation-analyzer` agent。`hookify-rules` 已作为规范 skill 存在；本次恢复面向用户的命令面（`/hookify`、`/hookify-help`、`/hookify-list`、`/hookify-configure`），且不引入任何外部运行时或分支范围的回归。目录数据现为 `40` 个 agent、`77` 个 command 和 `180` 个 skill。
- 2026-04-05：从 Hermes 分支选择性回收了自包含的审查/开发包：`review-pr`、`feature-dev` 以及配套的分析器/架构 agent（`code-architect`、`code-explorer`、`code-simplifier`、`comment-analyzer`、`pr-test-analyzer`、`silent-failure-hunter`、`type-design-analyzer`）。这添加了围绕 PR 审查和功能规划的 ECC 原生命令面，无需合并分支更广泛的回归。目录数据现为 `47` 个 agent、`79` 个 command 和 `180` 个 skill。
- 2026-04-05：从 Hermes 分支移植了 `docs/HERMES-SETUP.md`，作为迁移通道的清理后操作拓扑文档。这是 issue `#1051` 的仅文档支持，不是运行时变更，也不表示 Hermes 分支本身可合并。
- 2026-04-05：完成了对 `origin/feat/hermes-generated-ops-skills` 的有用回收。剩余独特文件被明确拒绝：
  - 重复的 git 辅助命令（`commit`、`commit-push-pr`、`clean-gone`）与当前的 checkpoint/publish 流程重叠
  - `scripts/hooks/security-reminder*` 添加了新的 Python 支持的 hook 路径，当前运行时策略不支持
  - `skills/oura-health` 和 `skills/pmx-guidelines` 是用户或项目特定的，非规范 ECC 面
  - `docs/releases/2.0.0-preview/*` 是过早的辅助材料，应稍后根据当前产品事实重建
  - 嵌套的 `skills/hermes-generated/*` 已被已移植到 `main` 的顶级 ECC 原生操作 skill 取代
- 2026-04-08：修复了 `#1327` 中报告的命令导出回归，方法是在 `agent.yaml` 中恢复规范的 `commands:` 部分，并添加 `tests/ci/agent-yaml-surface.test.js` 以强制 YAML 导出面与真实 `commands/` 目录之间的完全一致。通过完整的仓库测试扫描验证：`1764/1764` 全部通过。
