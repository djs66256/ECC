# ECC v2.0.0-rc.1 发布验证记录 - 2026-05-15

本文档仅为发布就绪性验证记录。它不创建 GitHub 版本（release）、npm 发布、插件标签、市场提交或公告帖子。

## 源代码提交

| 字段 | 证据 |
| --- | --- |
| 上游主分支基点 | `1949d75e18e59a37de269d88b188fc701f5cf122` |
| 验证分支 | `codex/rc1-agentshield-86-evidence` |
| 验证范围 | PR #1932、#1933、#1934、#1935 和 #1936 合并后的当前 `main` 分支；AgentShield #86；以及 ECC-Tools #75 |
| Git 远程仓库 | `https://github.com/affaan-m/everything-claude-code.git` |
| 本地状态注意事项 | 在此文档刷新前，工作树中存在无关的未追踪目录 `docs/drafts/` |

实际版本操作人员应在发布前，从最终的发布提交处使用干净的检出（clean checkout）重新执行所有面向发布的检查。

## 队列与讨论状态

| 层面 | 命令 | 结果 |
| --- | --- | --- |
| 主干仓库 PR 与 Issue | `gh pr list` 和 `gh issue list`（针对 `affaan-m/everything-claude-code`） | 0 个开放 PR，0 个开放 Issue |
| AgentShield PR 与 Issue | `gh pr list` 和 `gh issue list`（针对 `affaan-m/agentshield`） | 0 个开放 PR，0 个开放 Issue |
| JARVIS PR 与 Issue | `gh pr list` 和 `gh issue list`（针对 `affaan-m/JARVIS`） | 0 个开放 PR，0 个开放 Issue |
| ECC Tools PR 与 Issue | `env -u GITHUB_TOKEN gh pr list` 和 `env -u GITHUB_TOKEN gh issue list`（针对 `ECC-Tools/ECC-Tools`） | 0 个开放 PR，0 个开放 Issue |
| ECC 网站 PR 与 Issue | `env -u GITHUB_TOKEN gh pr list` 和 `env -u GITHUB_TOKEN gh issue list`（针对 `ECC-Tools/ECC-website`） | 0 个开放 PR，0 个开放 Issue |
| 主干仓库讨论 | GraphQL 讨论计数及维护人员参与度扫描 | 共 58 个讨论；5 月 15 日维护人员评论后，0 个缺少维护人员参与 |
| 其他仓库讨论 | AgentShield、JARVIS、ECC Tools 和 ECC 网站的 GraphQL 讨论计数 | 讨论功能已禁用或总计为 0 |
| 平台审计 | `node scripts/platform-audit.js --json --allow-untracked docs/drafts/` | 就绪；开放 PR 0/20，开放 Issue 0/20，需维护人员参与的讨论 0，冲突的开放 PR 0，阻塞性脏文件 0 |

ECC Tools 组织可通过已配置的 GitHub 主机凭证访问。在当前 shell 中，导出的 `GITHUB_TOKEN` 会覆盖该凭证，导致对 `ECC-Tools/*` 返回错误的 404/403 错误。在该环境变量覆盖被清理之前，请使用 `env -u GITHUB_TOKEN` 执行 ECC Tools 验证命令。

## Linear 路线图状态

详细的执行路线图现位于 Linear 项目中：

<https://linear.app/itomarkets/project/ecc-platform-roadmap-52b328ee03e1>

该项目包含 16 个问题级（issue-level）泳道和 5 个里程碑：

| 里程碑 | 问题 |
| --- | --- |
| 安全与访问基线 | `ITO-44`、`ITO-57`、`ITO-58` |
| ECC 2.0 预览与发布 | `ITO-45`、`ITO-46`、`ITO-47`、`ITO-56` |
| AgentShield 企业版迭代 | `ITO-48`、`ITO-49` |
| ECC Tools 下一代平台 | `ITO-50`、`ITO-51`、`ITO-52`、`ITO-53`、`ITO-54`、`ITO-59` |
| 遗留系统审计与挽救 | `ITO-55` |

在 Linear 中添加的项目文档：

- 路线图索引与当前执行基线
- 状态更新 2026-05-15
- GitHub 队列快照 2026-05-15
- 完成度审计快照 2026-05-15
- 讨论队列验证记录 2026-05-15
- ECC-Tools 访问验证记录 2026-05-15

## 供应链证据

| 层面 | 证据 |
| --- | --- |
| PR #1921 | 已合并的供应链 IOC（入侵指标，Indicator of Compromise）扩展，用于 Mini Shai-Hulud/TanStack 后续工作 |
| Node IPC 后续 / PR #1924 | 新增 5 月 14 日 `node-ipc` 恶意版本、哈希、DNS 和运行时 IOC 覆盖 |
| PR #1926 | 新增 `platform:audit` 和 `security-ioc-scan` 命令界面以及发布工作流 IOC 门控 |
| PR #1932 | 新增 `scripts/platform-audit.js` 的 JSON/Markdown/文件输出模式，使队列、讨论、路线图和发布验证记录可以作为持久化产物捕获，而不仅仅是终端输出 |
| PR #1933 | 将家庭扫描 IOC 覆盖扩展至 Claude 的 `settings.local.json`、`.claude/hooks/hooks.json`，以及用户级别的 VS Code / Code Insiders `tasks.json`，覆盖 macOS、Linux 和 Windows |
| PR #1934 | 将常规 CI（持续集成，Continuous Integration）依赖缓存切换为仅恢复模式（`actions/cache/restore`），使测试作业不再将可变依赖状态保存回共享缓存 |
| PR #1935 | 通过测试专用的序列化当前目录保护机制，稳定了 `ecc2` 中会修改当前目录的测试，在并行测试执行下保留了 Rust 发布层面门控 |
| PR #1940 | 新增 `.github/workflows/supply-chain-watch.yml`，每 6 小时调度一次，使 TanStack/Mini Shai-Hulud/node-ipc IOC 扫描和 npm 签名/审计检查生成持久的 `supply-chain-ioc-report.json` 产物 |
| PR #1941 | 从 CI 测试工作流中移除了 GitHub Actions 依赖缓存，禁用了 npm/pnpm/Yarn/Bun 安装的包管理器生命周期脚本，清理了现有的 Actions 缓存，并新增了拒绝不安全安装/缓存模式的验证器测试 |
| AgentShield PR #83 | 已合并 Mini Shai-Hulud IOC 覆盖，涵盖 TanStack、Mistral、OpenSearch、Guardrails、UiPath、Squawk、Claude Code / VS Code 持久化以及死亡开关（dead-man switch）产物 |
| AgentShield PR #84 | 已合并更广泛的 Mini Shai-Hulud 全活动受影响包表，包括额外的 `@cap-js`、`@draftlab`、`@tallyui`、`intercom-client`、`lightning` 及相关包/版本 IOC |
| AgentShield PR #85 | 新增了 GitHub Action 供应链验证、门控和证据包，使 AgentShield 的企业扫描器发布路径具备经过验证的注册表签名层面 |
| AgentShield PR #86 | 向 AgentShield 证据包中添加了 `ci-context.json`，包含白名单中的 GitHub Actions 工作流、提交、运行和运行时来源信息，同时将任意环境变量和令牌排除在包外 |
| ECC-Tools PR #75 | 收紧了原生 GitHub 支付公告门控，使得公共计费声明在实时 Marketplace 管理的测试账户回读准备就绪之前保持阻塞状态 |
| 主干合并提交 | `f04702bdac132662c8496e817bcd850c86e2b854`、`ee85e1482e3d6322ddb2706392ea0fc97469bd26`、`13585f1092c92fa3f20ffe0d756e40c5720b0de5`、`553d507ea63bc252e815a924c0d2baea961351a1`、`c0bac4d6ced7f78a5464c6e3fd8cfbb43515a9d5`、`c2c54e7c0b84a213848b9ab3dfeb3ae16fb9844d`、`6b8a49a6eed11cc7df19d8b1f2add085b37cf466`、`1949d75e18e59a37de269d88b188fc701f5cf122`、`6951b8d5d29d13cac6b89b461104ad03838553de`、`f7035b5644ffc857879b71c39353b2141f17c3f0` |
| AgentShield 合并提交 | `f899b27ba3fa60ec7e0dca41cc2dadcb1a1fb75d`、`d1aa5313afd915d0b7296e57aabaeb979b1ea93b`、`908d8f3a52a6a65b21e737339b56906603eb1345`、`69a5e25b675b77666d0c96abc22639a5ba883403` |
| ECC-Tools 合并提交 | `6d00d67043e92cadc80f160bfe947115bfef33b1` |
| 本地 IOC 测试 | `node tests/ci/scan-supply-chain-iocs.test.js` 通过 15/15 |
| Unicode 安全性 | `node scripts/ci/check-unicode-safety.js` 通过 |
| IOC 扫描 | `node scripts/ci/scan-supply-chain-iocs.js --root <ECC-workspace> --home` 通过，在无生命周期安装刷新后检查了 229 个文件 |
| npm 注册表验证 | `npm audit signatures` 验证了 241 个注册表签名和 30 个证明；`npm audit --audit-level=high` 发现 0 个漏洞 |
| Actions 缓存清理 | `gh cache delete --all --succeed-on-no-caches` 完成，`gh cache list --limit 20` 返回无缓存 |
| Rust 发布层面门控 | `cd ecc2 && cargo test` 通过 462/462，存在已有的 14 个死代码/未使用警告 |
| 根测试套件 | `node tests/run-all.js` 通过 2442/2442，0 失败 |
| 仓库扫描 | 定向持久化路径检查未发现活动的 `gh-token-monitor`、`pgsql-monitor`、`transformers.pyz` 或 `pgmonitor.py` 产物 |

5 月 15 日的 IOC 扩展新增了对 OpenSearch/Mistral/Guardrails/UiPath/Squawk 风格活动变体、`opensearch_init.js`、`vite_setup.mjs`、死信/会话协议字符串以及 AI 工具持久化层面的覆盖，同时避免提交会触发机密扫描器的高熵指标。
5 月 15 日的 node-ipc 后续工作屏蔽了 `node-ipc@9.1.6`、`9.2.3`、`10.1.1`、`10.1.2`、`11.0.0`、`11.1.0` 和 `12.0.1`，以及 Socket 报告的 `node-ipc.cjs` 载荷哈希、恶意 tarball 哈希、DNS 外泄域名和运行时标记。
AgentShield PR #83 添加了匹配的扫描端企业覆盖：版本锁定包检测、`.claude` / `.vscode` 自动化层面发现、`gh-token-monitor` 的 LaunchAgent/systemd/本地二进制产物检测、网络/载荷 IOC、构建的 action/CLI 包、1758/1758 本地测试，以及合并前通过的绿色 GitHub Actions 验证。
AgentShield PR #84 通过添加当前 Wiz 表中报告的额外受影响 npm 包作用域和非作用域包、重新构建 `dist/action.js` 和 `dist/index.js`，并在合并前通过 1758/1758 本地测试及完整的 AgentShield GitHub Actions 矩阵，补齐了后期全活动包表的空白。
AgentShield PR #85 及主干 PR #1934、#1940 和 #1941 将响应从 IOC 检测扩展至发布路径加固：AgentShield 现在为其 action 层面记录注册表签名证据，主干拥有定时 IOC 监控工作流，且在供应链加固期间，主干 CI 不再在测试安装矩阵中使用依赖缓存或包管理器生命周期脚本。
AgentShield PR #86 完成了下一个证据包来源信息切片：`agentshield scan --evidence-pack <dir>` 现在写入 `ci-context.json`，将该产物包含在签名包摘要中，在包 README 中予以说明，并验证诸如 `GITHUB_TOKEN` 等携带令牌的环境变量不会被复制到长期安全审查产物中。该 PR 在合并前通过了本地构建、类型检查、代码检查、1764/1764 测试以及跨 Node 18、20 和 22 的完整 GitHub Actions 矩阵。
PR #1933 补全了文档中所述的 Claude Code 和 VS Code 自动化路径（包括在包卸载后仍存留的用户级配置文件）的实际工作站持久化漏洞。

## 预览包状态

`preview-pack-manifest.md` 现已汇总 rc.1 预览包边界：

- 发布说明、快速入门、启动检查清单、发布就绪性、命名矩阵和 5 月 15 日验证记录；
- `docs/HERMES-SETUP.md` 和 `skills/hermes-imports/SKILL.md` 作为公开的 Hermes 专用层面；
- 跨工具链（cross-harness）、工具链适配器（harness-adapter）、可观测性（observability）和进度同步（progress-sync）文档；
- X（Twitter）、LinkedIn、文章、Telegram 和演示材料，需要在版本/包/插件发布后填入最终线上 URL；
- 针对 GitHub 版本、npm `next` 发布、Claude 插件、Codex 插件、ECC Tools 计费/产品就绪性和公告的明确阻塞项。

预览包已为最终干净检出门控组装完毕，但它**仍然不是发布操作**。

## Codex 市场证据

OpenAI 当前的 Codex 插件文档现已区分仓库/个人市场分发与官方插件目录。仓库市场位于 `.agents/plugins/marketplace.json`；`codex plugin marketplace add <source>` 可以添加 GitHub 简写、Git URL、SSH URL 或本地市场根目录。官方插件目录发布和自助管理被记录为"即将推出"：

- <https://developers.openai.com/codex/plugins/build#add-a-marketplace-from-the-cli>
- <https://developers.openai.com/codex/plugins/build#how-codex-uses-marketplaces>
- <https://developers.openai.com/codex/plugins/build#publish-official-public-plugins>

| 层面 | 证据 |
| --- | --- |
| CLI 命令形态 | `codex plugin marketplace add --help` 支持 GitHub 简写、Git URL、SSH URL、本地市场根目录、`--ref` 和仅 Git 的 `--sparse` |
| 仓库市场 | `.agents/plugins/marketplace.json` 公开了 `ecc@2.0.0-rc.1`，市场根目录指向 `source.path: "./"` |
| 本地添加测试 | `HOME="$(mktemp -d)" codex plugin marketplace add <local-checkout>` 添加了市场 `ecc`，并将安装的市场根目录记录为 `<local-checkout>`，未触及真实的 Codex 配置 |
| README 对齐 | `.codex-plugin/README.md` 现在使用 `codex plugin marketplace add` 命令，而非过时的 `codex plugin install` 命令 |
| 公开目录状态 | rc.1 支持的 Codex 分发路径为仓库市场/手动安装；官方插件目录提交仍受限于 OpenAI 自助发布功能的可用性 |

## 当前发布阻塞项

- GitHub 预发布 `v2.0.0-rc.1` 在此次操作中仍未被创建。
- npm 上的 `ecc-universal@2.0.0-rc.1` 仍未被发布到 `next` 分发标签。
- Claude 插件标签和市场传播仍需要审批门控。
- Codex 插件仓库市场分发已针对 rc.1 验证通过，但官方插件目录发布仍受限于 OpenAI "即将推出"的自助发布界面。
- ECC Tools PR #73 为原生 GitHub 支付声明添加了故障关闭的 `/api/billing/readiness` `announcementGate`，ECC Tools PR #74 添加了 `npm run billing:announcement-gate` 作为操作员验证器，但实时 Marketplace 管理的测试账户回读仍需返回 `announcementGate.ready === true` 后，才能进行任何公开支付声明。
- 发布说明、X（Twitter）、LinkedIn 和长文文案在版本/包/插件 URL 存在后，仍需最终的线上 URL。

## 结论

队列、讨论、Linear 路线图和供应链证据均比 5 月 13 日的发布验证记录更新。它们提高了就绪性，但**不能替代** `publication-readiness.md` 所要求的最终干净检出发布操作。
