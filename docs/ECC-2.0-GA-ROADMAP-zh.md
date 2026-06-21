# ECC 2.0 正式版 (GA) 路线图

本路线图是活跃 Linear 项目的持久仓库镜像：

<https://linear.app/itomarkets/project/ecc-platform-roadmap-52b328ee03e1>

Ito Markets 工作区中的 Linear 议题创建已重新可用。实际的执行状态分布在以下各处：

- Linear 项目文档、议题泳道、依赖关系和里程碑；
- 本仓库文档；
- 已合并的 PR 证据；
- `~/.cluster-swarm/handoffs/` 下的交接记录。

5月19日发布/增长执行图位于
[`docs/releases/2.0.0/ecc-2-hypergrowth-release-command-center.md`](releases/2.0.0/ecc-2-hypergrowth-release-command-center.md)。
它是最终 ECC 2.0 仓库身份、视频套件、合作伙伴/赞助商漏斗、咨询/演讲漏斗和社交媒体发布计划的操作界面。

## 2026-05-20 增量

- 截至5月20日，跨 `affaan-m/ECC`、`affaan-m/agentshield`、`affaan-m/JARVIS`、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` 的平台审计仍为绿色：0 个开放 PR、0 个开放议题、0 个讨论维护者接触缺口、0 个可回答的 Q&A 缺口、0 个冲突 PR、0 个阻塞性脏文件。
- 新的 #2015 安装位置 Q&A 已得到回复并标记为已接受。该回复保持安装指导的保守性：不要安装到 `C:\`；使用普通工作区，安装 `ecc@ecc` Claude 插件一次，使用手动规则时仅复制必要的规则文件夹，避免同时堆叠插件和完整手动安装。
- ECC-Tools PR #80-#88 落地了下一批托管平台功能：运行时回执现在需要失败原因；AgentShield 车队审批 ID 通过托管安全审查并渲染到评论/检查运行中；Linear 后续同步重用确定性外部 ID；托管的 AgentShield 修复项目同步到 Linear；托管的作业可观测性事件在排队、完成、阻塞、失败和预算阻塞状态下发出；托管作业状态评论和托管深度计划检查运行均可读取最近的可观测性/预算事件。PR #88 为操作员仪表盘和生产烟雾测试添加了经过身份验证的可观测性 API 回读。
- AgentShield PR #94 落地了下一个跨工具适配器层：Zed 和 VS Code 成为一等适配器检测对象，`.zed/settings.json` 和 `.zed/tasks.json` 是可发现的扫描输入，`.zed/setup.mjs` 现在触发与 `.vscode/setup.mjs` 相同的 AI 工具持久性 IOC 规则。
- AgentShield PR #95 通过将有漏洞的 `brace-expansion` 5.x 传递性锁文件条目更新到 `5.0.6` 清除了剩余的默认分支 Dependabot 警报；合并后的 Dependabot 开放警报 API 现在返回 `[]`，本地 `npm audit --audit-level=moderate` 返回 0 个漏洞。
- ECC PR #2019 将 Marketplace Pro 选定目标发布门控同步合并到此仓库，提交为 `30f60710d4e0424fc70d9bbdc105009db141d9d8`。合并后的主分支 CI 运行 `26135974576` 在 lint、覆盖率、安全、验证以及完整的操作系统/包管理器矩阵上均为绿色。
- ECC PR #2020 将选定目标公告门控镜像合并，提交为 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2`。合并后的主分支 CI 运行 `26136949698` 在 lint、覆盖率、安全、验证以及完整的操作系统/包管理器矩阵上均为绿色。
- ECC-Tools PR #90 为 `billing:announcement-gate -- --select-ready-target` 添加了选定目标的官方公告门控；安全的生产预检不再需要原始的 GitHub 登录，现在在执行前仅阻塞于本地/内部的 `INTERNAL_API_SECRET` 输入。
- ECC-Tools PR #91 为两个计费门控脚本添加了 `--env-file` 支持，使得被忽略的本地操作员凭据文件可以提供 `INTERNAL_API_SECRET`、Cloudflare 认证、Wrangler 认证模式或目标回退，而无需打印秘密内容。验证、安全审计和 Workers 构建在合并为 `72119a1` 前均通过，合并后的主分支 CI 运行 `26137280847` 成功完成。
- ECC-Tools PR #92 添加了非破坏性的 `INTERNAL_OPERATOR_API_SECRET` 承载令牌，可由特权内部 API 路由接受，而无需轮换现有的 `INTERNAL_API_SECRET`；验证、安全审计和 Workers 构建在合并为 `18d80197be779619283e0b37e2952bac53819a07` 前均通过，合并后的 Worker 已部署到 `api.ecc.tools`。
- 5月20日的实时原生支付门控现已通过：基于 vault 的 Wrangler 回读选择了一个准备好的 Marketplace Pro 目标，指纹为 `e953a74209fe`，两个密钥族均存在，webhook 证据已就绪，0 个 KV 阻塞项，官方的 `npm run billing:announcement-gate -- --select-ready-target` 返回 `announcementGateReady: true`，0 个必需操作，0 个阻塞项，审计摘要为 6 通过 / 1 警告 / 0 失败，通过新的操作员承载路径。
- ECC-Tools PR #93 将应用启动检查清单和分发路线图中的实时计费证据记录为 `d3d62df83fa075660fa4530c3e0edc311a4355fe`；公共原生支付文案不再被计费证据阻塞，但发布时机仍位于最终发布、插件、实时 URL 和所有者批准门控之后。
- Linear ITO-54 和 ECC 平台路线图现已包含 5月20日的 ECC-Tools 托管可观测性更新评论 `74dcc101-3be5-4173-be13-62b80d54f569` 和 `348ea8f5-2a2d-46d9-a0fe-ed99653e7fe5`，此前 PR #84/#85 的评论已记录修复同步和托管可观测性事件。PR #88 记录在 Linear 评论 `291e2a4b-06e3-4672-a057-cdb141478161` 和 `b2d35de0-ca49-44cb-982a-ddec229e7691` 中；AgentShield #94 记录在 ITO-49 评论 `faed69dd-35f5-469d-acb5-ddde6a70d6a1` 和项目评论 `70187c1e-d481-4181-b418-09bd65d54b5e` 中；AgentShield #95 记录在 ITO-49 评论 `371fc3e4-611f-4d20-a23f-67db1260b418`、ITO-57 评论 `bd06e252-15c1-4256-b667-caa3f64f5968` 和项目评论 `22c2c388-2fd1-4dea-a939-6141f40c9a21` 中。
- Linear ITO-61 和 ECC 平台路线图现已包含 5月20日的 Marketplace Pro 发布门控评论 `467d148a-712a-4777-aad9-95593e9f1739` 和 `7642ee9c-3107-400c-a229-53e2895a8914`，记录了 ECC-Tools #89、ECC #2019、合并后的绿色 CI 运行以及剩余的内部承载令牌门控。仓库镜像现在也记录了 ECC-Tools #90 和 #91，分别作为选定目标公告门控和计费门控 env-file 操作员路径的后续。

## 2026-05-19 增量

- 公共仓库身份现在为 `affaan-m/ECC`；发布、包、插件、工作流和启动文案应使用该 URL 作为当前公共链接。
- 5月19日晚间的队列清理在 ECC `main` 上添加了确定性的 `release:approval-gate`，合并了 ECC-Tools 计费公告编辑加固，并清理了 JARVIS Dependabot/部署修复的尾项。跨所有五个被追踪仓库的平台审计现在为绿色，0 个开放 PR、0 个开放议题、0 个讨论缺口，但发布/公开操作仍受所有者和实时 URL 门控。
- ECC 2.0 发布叙事应直接以产品形态为核心：工具原生操作员系统、可复用的技能/规则/钩子/MCP 约定、`ecc2/` alpha 控制平面、Hermes 作为可选操作员 shell，以及 ECC Tools Pro/赞助商/咨询作为业务面。
- 文案应避免将其呈现为仓库重命名或配置包迁移。发布验证应通过安装流程、跨工具演示、安全证据、托管产品证据和视频套件来展示系统。

## 当前证据

截至 2026-05-20：

- GitHub 队列在 `affaan-m/ECC`、`affaan-m/agentshield`、`affaan-m/JARVIS`、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` 上均为清洁状态：最新的 `platform-audit` 扫描发现 0 个开放 PR、0 个开放议题、0 个讨论维护者接触缺口、0 个缺少已接受答案的可回答 Q&A，以及 0 个阻塞性脏文件。当前的 `scripts/work-items.js list --json` 输出也报告 `totalCount: 0`，因此 SQLite 桥接中没有任何开放或阻塞的本地工作项。
- 所有者级别的队列清理也在请求的预算范围内：`docs/releases/2.0.0-rc.1/owner-queue-cleanup-2026-05-18.md` 记录了实时的 `gh search` 扫描，关闭了 24 个过期的依赖机器人 PR 和 72 个过期的遗留支付/0EM 路线图议题，然后关闭了剩余的 9 个过期、生成、冲突或测试/噪音 PR，以及 5 个剩余的遗留、外联或占位议题。更广泛的 `affaan-m` 所有者命名空间通过实时 `gh search` 现在为 0 个开放 PR 和 0 个开放议题。关闭期间触及的归档仓库已恢复为归档状态。
- 这些被追踪仓库的 GitHub 讨论是最新的：`affaan-m/ECC` 有 60 个总讨论，在 5月19日 #2003 AURA 集成提案被路由为外部适配器提案（而非核心钱包/托管耦合），以及 5月20日 #2015 安装位置 Q&A 被回答并接受后，0 个讨论缺少维护者接触；AgentShield、JARVIS、ECC Tools 和 ECC Tools 网站已禁用讨论或总讨论数为 0。`docs/architecture/discussion-response-playbook.md` 现在为未来的讨论批次提供 ITO-59 响应类别、公共模板、安全升级路径和回读规则。
- 当前的 Linear 路线图包含 16 个议题泳道（`ITO-44` 至 `ITO-59`）和五个里程碑：安全和访问基线、ECC 2.0 预览和发布、AgentShield 企业迭代、ECC Tools 下一级平台，以及遗留审计和清理。
- Linear 实时同步在 5月19日 PR #2002 合并和讨论批次后是最新的：ECC 平台项目有 PR #2002 后续同步文档 `ecc-may-19-post-pr-2002-sync-64cef8f668e0`、项目评论 `a6411e3a-8c8e-4a58-adba-687e77d4c543`，以及 ITO-44、ITO-47、ITO-48、ITO-49、ITO-51、ITO-54 和 ITO-56 的议题评论。ITO-47、ITO-48、ITO-49、ITO-51、ITO-54 和 ITO-56 已移至进行中，因为这些泳道现在有当前的实现/证据和剩余的门控/回读工作。ITO-57 仍保留 5月18日的紧急供应链刷新评论（`3fe5b2b7-c4fe-401c-a317-b40d72119cb3`）。此工作区中 Linear 项目状态更新已禁用，因此项目文档和评论是受支持的外部状态界面。
- 最新的 5月18日合并批次在 `main` 上包括 PR #1970 工作流安全验证器绕过修复、PR #1971 指标桥成本报告和警告去重修复、PR #1972 `uncloud` 技能激活结构、PR #1976 OpenAI/AstraFlow 提供者响应防护、ECC-Tools Wrangler OAuth 计费回读镜像证据、`04d4d819` 防御性拒绝 IOC 扫描器加固复检、`7911af4a` 发布 OIDC 发布范围加固、`97567a91` 发布工作流行尾标准化，以及包含刷新操作员仪表盘的发布证据。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-19.md` 记录了当前的 5月19日队列清零状态、规范 ECC 身份合并、发布视频套件门控、合作伙伴/赞助商/演讲外联包、所有者批准包（`owner-approval-packet-2026-05-19.md`）、当前预览包烟雾摘要 `eebb8a66c33e`、本地 2568 测试套件、PR #2001 合并和 GitHub Actions 运行 `26102500291` 成功、PR #2002 的所有者批准仪表盘门控刷新和 GitHub Actions 运行 `26103853507`、PR #2004 的 Linear 就绪证据同步和 GitHub Actions 运行 `26105012698`、PR #2005 的 PR #2004 后证据刷新和 GitHub Actions 运行 `26106321921`、PR #2008 的供应链证据门控修复和 GitHub Actions 运行 `26108473648`、PR #2006 后主 CI 运行 `26109953093`、PR #2009 的项目注册表卫生 GitHub Actions 运行 `26111313938`、PR #2009 后主 CI 运行 `26111946778`、PR #2011 GateGuard 后主 CI 运行 `26113695068`，以及 PR #2013 发布批准门控后主 CI 运行 `26128749863`。5月19日晚间同步目标还包括 ECC-Tools PR #79 计费公告编辑加固和 JARVIS PR #15/PR #16 队列/部署修复，JARVIS 主 CI、CodeQL 和部署在工作流修复后均为绿色。Linear 外部项目状态界面现在既有 PR #2002 后续同步文档，也有晚班文档 `ecc-may-19-late-queue-zero-and-release-gate-sync-1c26f65e6b3f`，以及项目评论 `d42bf0e2-7a8e-4934-9f3f-e281498ee805`。供应链门控现在也记录了当前 npm 审计/签名验证所需的 `@types/node@25.7.0` 锁定和 `brace-expansion` 锁刷新。
- 5月20日的 ECC-Tools 托管平台批次将证据扩展至 PR #80 到 PR #88，所有 PR 在绿色 GitHub 验证/安全审计/Workers 构建检查后均已合并。最终深度计划可观测性切片的本地验证通过了聚焦的托管深度计划路由测试、完整路由套件（89/89）、类型检查、lint、完整 ECC-Tools Vitest 套件（683/683）和 `git diff --check`。PR #88 额外在 `/api/analysis/observability` 上暴露了经过身份验证的托管可观测性回读，用于操作员仪表盘和生产烟雾测试；其本地验证通过了类型检查、lint、完整 ECC-Tools Vitest 套件（686/686）和 `git diff --check`。
- AgentShield PR #94 在本地验证（类型检查、lint、聚焦的核心扫描器/规则测试、完整 `npm test`（1822 个测试）、`npm run build` 和 `git diff --check`）后，将 Zed 和 VS Code 添加到了一等适配器注册表中。GitHub 检查在重新运行一次暂时的 GitHub 工件上传失败后，通过了 GitGuardian、扫描套件、自扫描、自扫描示例、Node 18/20/22 CI、CodeRabbit 和 Cubic。
- AgentShield PR #95 通过将有漏洞的 `brace-expansion` 5.x 传递性锁文件条目更新到 `5.0.6`，解决了 Dependabot #20 / `GHSA-jxxr-4gwj-5jf2` / `CVE-2026-45149`。本地验证通过了 `npm audit --audit-level=moderate`、类型检查、lint、完整 `npm test`（1822 个测试）、构建和空白检查；GitHub 检查通过了 Verify Node 18/20/22、自扫描、自扫描示例、Test GitHub Action、GitGuardian、CodeRabbit 和 Cubic。
- `docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-20.md` 从实时平台审计证据重新生成了 ITO-44 提示到工件的仪表盘：PR 队列、议题队列、讨论队列、本地工作树门控、仪表盘生成和供应链循环均为最新；仪表盘现在也追踪 `$1,728/mo` 到 `$10,000/mo` 的高速增长基线、发布视频套件泳道、合作伙伴/赞助商/演讲外发包和所有者批准包；发布、插件、计费、AgentShield、ECC Tools、Linear 发布门控同步以及最终的外发批准仍是下一步工作。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-17.md` 记录了 5月17日的队列清零状态、日语本地化合并、Dependabot TypeScript 和 Node 类型合并、合并后 ja-JP lint 修复、Mini Shai-Hulud/TanStack 本地保护复检、npm 审计/签名检查、当前操作员仪表盘，以及 `99dd6ac0` 的 GitHub CI 成功。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-16.md` 记录了队列、讨论、Linear 路线图、ECC Tools 访问、Mini Shai-Hulud/TanStack 完整活动后续、计划供应链监控覆盖、无生命周期 CI 安装加固、GitHub Actions 缓存清除、AgentShield #85 注册表签名验证、AgentShield #86 证据包 CI 出处、AgentShield #87 插件缓存运行时置信度分类、AgentShield #88 证据包检查/回读、AgentShield #89 证据包车队路由、AgentShield #90 车队审查项、AgentShield #91 校验和备份的策略导出、AgentShield #92 校验和验证的策略升级、ECC-Tools #75 计费门控加固、ECC-Tools #76 AgentShield 车队摘要消费、ECC-Tools #77 托管发现证据路径、ECC-Tools #78 工具策略路由链接、PR #1947 供应链保护，以及 5月16日发布证据刷新。
- `npm run harness:audit -- --format json` 在当前 `main` 上报告 80/80。
- `npm run observability:ready` 在当前 `main` 上报告 21/21 就绪，包括 GitHub/Linear/交接/路线图进度同步契约。
- GitHub CI 运行 `26017368895` 为 `04d4d81938b20ac2bac1f0025145ab77d6a59f5f` 成功完成，包括 Validate Components、Coverage、Lint、Security Scan 以及完整的 Node/包管理器矩阵。
- Supply-Chain Watch 运行 `26009825837` 为 `3b7e0ba30a027ffd3319c2f145c63076c296d80a` 成功完成，包括无生命周期安装、npm 审计/签名验证、扫描器夹具、公告源夹具、IOC/公告工件生成和工作流安全验证。
- PR #1846 合并为 `797f283036904128bb1b348ae62019eb9f08cf39`，使 npm 注册表签名验证成为持久的工作流安全门控：运行 `npm audit` 的工作流现在需要 `npm audit signatures`。
- PR #1848 合并为 `cbecf5689d8d1bd5915e7031697a1d56aac538f2`，添加了 `docs/security/supply-chain-incident-response.md`，以及一个工作流安全验证器规则，阻止 `pull_request_target` 工作流恢复或保存共享依赖缓存。
- PR #1940 合并为 `6951b8d5d29d13cac6b89b461104ad03838553de`，添加了一个计划执行的供应链监控工作流，发出持久的 IOC 报告。
- PR #1941 合并为 `f7035b5644ffc857879b71c39353b2141f17c3f0`，通过禁用包管理器生命周期脚本、移除 Actions 依赖缓存使用以及添加验证器覆盖以防止这些模式被静默重新引入，加固了 CI 依赖安装以防止生命周期钩子被攻破。
- PR #1850 合并为 `248673271455e9dc85b8add2a6ab76107b718639`，从只读分析器 agent 和 zh-CN 副本中移除了 shell 访问权限，在不更改操作员 agent 的情况下减少了该表面的 AgentShield 高级发现。
- PR #1851 合并为 `209abd403b7eaa968c6d4fa67be82e04b55706d6`，使 `persist-credentials: false` 成为具有写入权限的工作流中 `actions/checkout` 的强制要求。
- PR #1860 合并为 `c2762dd5691a33aaa7f84a0a4901a5bab7980fc8`，关闭了 #1859，添加了 Ruby/Rails 语言包表面、安装别名、选择性安装组件以及聚焦的安装清单执行器测试。
- AgentShield PR #78 合并为 `1b19a985d6ae1346244089a78806a7d5eaaf270e`，加固了发布工作流，在具有写入/ID 令牌的发布路径中使用 `persist-credentials: false` 和 `npm ci --ignore-scripts`。
- AgentShield PR #79 合并为 `86a823c5f2c35ee97e6ecf6f99e9ac301d54119a`，将基线/监控/修复指纹移动到一个共享的哈希证据指纹辅助函数。新的基线省略了原始发现证据，而旧的原始证据基线仍然可比。
- AgentShield PR #80 合并为 `8ed379d1de067b25640ac6273aa4d9f8e6735d43`，为失败的语料库门控添加了按优先级排序的语料库准确性建议，按类别、缺失规则和配置 ID 映射未命中项，使企业扫描器回归工作具有可操作的改进计划。
- AgentShield PR #81 合并为 `6583884e74ba2e896942113e1ce3146230e6fb76`，为修复计划添加了有序的修复工作流阶段，通过稳定的发现指纹路由安全自动修复、人工审查和验证，而不复制原始证据。
- AgentShield PR #82 合并为 `51336ba074ad5e9fed2c0aa3237422be22147e76`，用环境代理劫持场景扩展了内置攻击语料库，涵盖代理/运行时变异、环境令牌窃取、DNS 窃取、凭据存储访问和剪贴板访问。
- AgentShield PR #87 合并为 `26bb44650663816d07180e0d20c1895e431a326c`，为已安装的 Claude 插件缓存添加了运行时置信度。缓存的插件发现现在发出 `runtimeConfidence: plugin-cache`，非秘密评分影响保持在预期的 `0.5x`，仓库本地非 Claude 的 `plugins/cache` 路径不会被降级，缓存的钩子实现不再显示为活动顶层 `hook-code`。
- AgentShield PR #88 合并为 `65ed6e2a87545dc99d962b58413f49096a4d70ec`，为下游消费者添加了 `agentshield evidence-pack inspect`。证据包现在具有紧凑的 JSON/文本回读，用于报告分数、发现计数、运行时置信度、策略、基线、供应链、CI 上下文、修复阶段和格式错误的工件错误，无需手动打开每个包文件。
- AgentShield PR #89 合并为 `521ada9091bb6d818511ab8589ae675b920c106a`，为下游车队路由添加了 `agentshield evidence-pack fleet <dirs...> [--json]`。多个已验证的证据包现在聚合成就绪、安全阻塞、策略审查、基线回归、供应链审查和无效路由，并附有发现、策略、基线、供应链和修复总计。
- JARVIS PR #13 合并为 `127efabbfb5033ae53d7a53e1546aa3c33d6f962`，加固了 CI/部署工作流，添加了 npm 注册表签名验证、在具有写入权限的作业中禁用了持久化的检出凭据，并将 Vercel CLI 安装锁定为固定版本而非使用 `latest`。
- ECC-Tools PR #53 合并为 `99018e943d03f024de8c9d278c91f66393d4f1ee`，在 CI 中现有的生产依赖审计之前添加了 npm 注册表签名验证。
- ECC-Tools PR #54 合并为 `05df89721f49c1e19d8502c545e26f5694806998`，使 `/ecc-tools followups sync-linear` 在不使用 `open-pr-drafts` 时追踪准备就绪的 PR 草稿到 Linear/项目待办事项中，保留有用的过期 PR 清理工作而不打开额外的 PR 外壳。
- ECC-Tools PR #55 合并为 `5d8c112cce4794cfa089d5b0ea661ba87a178be1`，在 `/ecc-tools analyze` 评论中添加了分析深度就绪度，使用 CI/CD、安全、工具、参考/评估、AI 路由/成本控制和团队交接证据，将仅提交历史的仓库与有证据支持和深度就绪的仓库区分开来。
- ECC-Tools PR #56 合并为 `5b729c88641eafe80f65364bab3fc74d0270f57b`，添加了经过身份验证的 `/api/analysis/depth-plan` 契约，将分析深度就绪度映射为具体的托管作业，用于 CI 诊断、安全证据审查、工具兼容性、参考集评估、AI 路由/成本审查和团队待办事项路由。
- ECC-Tools PR #57 合并为 `4cc61112a4cc9feec7b07af09321f360e34af6a4`，添加了第一个可执行的托管分析作业：`/api/analysis/jobs/ci-diagnostics` 现在在 CI/CD 就绪度上设门控，检查工作流/测试运行器/失败证据工件，返回 CI 加固发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #58 合并为 `ce09dd8d9b46f65c6b88dc4f48cfb6b6227ae0bf`，添加了第二个可执行的托管分析作业：`/api/analysis/jobs/security-evidence-review` 现在在安全证据就绪度上设门控，检查上限的 AgentShield 证据包、策略、基线、SBOM、SARIF 和安全扫描工件，返回供应链证据发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #59 合并为 `505b372dbd8f75f996d9e2ed079effd30cec5ba5`，添加了第三个可执行的托管分析作业：`/api/analysis/jobs/harness-compatibility-audit` 现在在工具配置就绪度上设门控，检查上限的 Claude、Codex、OpenCode、MCP、插件和跨工具文档工件，排除包含本地秘密的配置路径，返回可移植性发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #60 合并为 `b75e0a49ba5672b1ec9a2a4880ddcfa2d07dc557`，添加了第四个可执行的托管分析作业：`/api/analysis/jobs/reference-set-evaluation` 现在在参考证据就绪度上设门控，评估分析器语料库、RAG/评估器、PR 清理/审查、工具、安全和 CI 故障模式证据，排除明显的含秘密夹具路径，返回参考覆盖发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #61 合并为 `7b01b67cae0b80774b311cb515b7eca0aa038c65`，添加了第五个可执行的托管分析作业：`/api/analysis/jobs/ai-routing-cost-review` 现在在 AI 路由/成本就绪度上设门控，评估模型路由、令牌预算、用量限制、速率限制、计费/权益、成本回归和成本策略证据，排除明显的含秘密路径，返回成本控制发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #62 合并为 `781d6733e56f7556edb43fb96bdfb00b1f0a3aa6`，添加了第六个可执行的托管分析作业：`/api/analysis/jobs/team-backlog-routing` 现在在团队交接/项目追踪就绪度上设门控，评估路线图、运行手册、交接、发布计划、议题模板、所有权、项目追踪器、待办事项和后续证据，排除明显的含秘密路径，返回团队路由发现和下一步行动，且仅在成功执行后计费用量。
- ECC-Tools PR #63 合并为 `fb9e4c5ceb9ccde50da74c7a69c3fa4bd321fc07`，使托管执行计划在已排队的 PR 分析中对操作员可见：队列现在在 PR head SHA 上发布一个非阻塞的 `ECC Tools / Hosted Depth Plan` 检查运行，包含就绪/阻塞的托管执行器命令和下一步行动文本，同时保持检查运行发布为尽力而为，以免阻塞包生成和分析评论。
- ECC-Tools PR #64 合并为 `72020ef94db94840812977ea7ac37e9344036668`，添加了面向 PR 的托管作业分发控制：`/ecc-tools analyze --job ...` 评论现在针对 PR head SHA 排队托管作业，通过现有的托管就绪度/证据门控执行，将工件/发现/下一步行动发布回 PR，并通过作业 ID 限定幂等性键的范围，使托管作业不会与包分析冲突。
- ECC-Tools PR #65 合并为 `bacd4adf6a3a629e8d403865456d15f127baaf4e`，添加了托管作业结果历史/检查运行摘要：已排队的托管作业现在缓存最新结果和已完成或阻塞运行的不可变运行记录，然后在 PR head SHA 上发布非阻塞的按作业检查运行，包含工件、发现、就绪阻塞项和下一步行动。
- ECC-Tools PR #66 合并为 `4e1db48252d068ea5dcf4308b0bc11b0dfe0c9ce`，添加了只读的托管状态命令：`/ecc-tools analyze --job status` 现在读取当前 PR head 的 #65 最新结果缓存，并发布紧凑的已完成/阻塞/未运行表格，附带下一个托管作业命令，不排队工作也不计费用量。
- ECC-Tools PR #67 合并为 `f20e6bec2b0bf49e4cc36e08b7285c795973b73d`，使托管深度计划检查运行具有状态感知能力：已排队的 PR 分析现在在发布 `ECC Tools / Hosted Depth Plan` 时读取 #65/#66 的最新结果缓存，在计划表格中包含最新的托管运行状态，并在重新运行前推荐下一个未运行的已就绪作业。
- ECC-Tools PR #68 合并为 `2cde524b5ef8f34ab7bb1af973248fe4be4359f8`，添加了确定性的托管升级就绪度：打开/同步的 PR 现在发布非阻塞的 `ECC Tools / Hosted Promotion Readiness` 检查运行，比较变更文件与检入的评估器/RAG 语料库，在缺少托管作业升级证据时发出警告，并可通过 `PR_HOSTED_PROMOTION_READINESS_CHECK_MODE=off` 禁用。
- ECC-Tools PR #69 合并为 `d0112dac7cef807ae27def41f057682ef0772cce`，用确定性输出评分扩展了托管升级就绪度：该检查现在读取当前 PR head 的缓存已完成托管作业结果，根据评估器/RAG 语料库期望对其工件和发现进行评分，并将匹配的托管工件视为升级证据后再报告缺口。
- ECC-Tools PR #70 合并为 `7001d805ac981fe220b4575159f469fbea9dbb76`，为托管升级添加了检索规划：该检查现在从缓存的托管工件、托管发现、期望证据路径和变更源路径中发出排名后的检索候选项，以及一个模型提示种子，告知后续的托管裁判不要仅凭变更路径就批准升级。
- ECC-Tools PR #71 合并为 `d41e59ff00fe1bd0b0c96386e56bc5269d7b9c15`，添加了第一个由模型支持的托管升级裁判契约：该检查现在发出一个提供者中立的 `hosted-promotion-judge.v1` 请求契约，并在缺少托管检索证据、权益、剩余预算和提供者配置时默认失败。它仍然不进行实时的模型调用。
- ECC-Tools PR #72 合并为 `973bc51e5436dd279ae5a890cce9811485eef0b5`，在明确的门控后执行托管升级模型裁判：`PR_HOSTED_PROMOTION_MODEL_JUDGE_MODE=execute` 现在仅在托管检索证据、权益、预算、提供者和执行器门控通过后调用配置的提供者；该检查保持非阻塞、严格仅 JSON，并在不回显原始响应的情况下拒绝无引用或非托管的模型输出。
- ECC-Tools 提交 `05d4e8296e37ba72e471beaa23ea4c81eb2aa31f` 为托管升级模型裁判添加了操作员可读的审计追踪：检查运行现在在已接受决策旁渲染确定性的请求指纹和允许引用计数，而不暴露原始提供者输出。
- ECC-Tools PR #73 合并为 `7d0538c9354e18adbfc72ef00d858949a817fa48`，在 `/api/billing/readiness` 中添加了一个默认失败的本地支付公告门控：公共支付声明现在要求 `announcementGate.ready === true` 来自 Marketplace 管理的测试账户，然后启动文案才能通过发布审查。
- ECC-Tools 提交 `91a441b92342b842832ac28b018ee46f0c4a906f` 添加了 `npm run billing:announcement-gate -- --preflight`，使操作员可以在进行特权回读调用之前验证 Marketplace 测试账户、内部 API 令牌存在性和计费就绪端点。
- ECC-Tools 提交 `eb6941290b2fa70db01a51084e9e79a160238468` 记录了第一次实时生产回读状态：Cloudflare Worker 密钥名称包含 `INTERNAL_API_SECRET`，但尚无可通过公告门控的 Marketplace 管理账户。
- ECC-Tools 提交 `95d0bec69dbcf364ed084e983a40d0a94d443d16` 通过 `npm run billing:kv-readback` 添加了可重复的聚合生产 KV 回读：最新的 API 认证运行发现 253 条 `account-billing:*` 记录和 253 条 `billing-state:*` 记录，但 0 条 Marketplace 管理的 Pro `billing-state:*` 记录，因此本地支付文案在 `--require-ready` 和官方内部公告门控通过前仍被阻塞。
- ECC-Tools 提交 `285967807ea7b5eb3146bc984fb2229db67d4290` 要求在 Pro 计费状态记录上具有 GitHub Marketplace webhook 出处，然后本地支付公告就绪度才能通过。CI 运行 `26013559229` 为推送的 head 成功完成。
- ECC-Tools 提交 `42653f9140c232961280d961ed76a6142433cfa1` 添加了 `npm run billing:kv-readback -- --wrangler`，使操作员可以通过经过身份验证的 Wrangler OAuth 会话运行聚合生产 KV 回读，而无需单独的 Cloudflare API 令牌/全局密钥。CI 运行 `26016223013` 成功，最新实时回读发现 253 条 `account-billing:*` 记录和 253 条 `billing-state:*` 记录，其中 194 条市场/免费状态、59 条 Stripe/pro 状态、0 条 Marketplace Pro 状态、0 条类似就绪的 Marketplace Pro 状态、0 个解析失败。本地支付文案仍然被阻塞，直到真正的 Marketplace 管理的 Pro webhook 创建计费状态出处，并且 `--require-ready` 加上官方内部公告门控通过。
- ECC-Tools 提交 `632e059e51b6e1297ba118807c8b5b2adbac74ce` 通过 `npm run billing:kv-readback -- --account <github-login> --require-ready` 添加了目标账户计费回读。报告对账户登录名和原始 KV 密钥进行编辑，仅发出稳定指纹加上经过清理的就绪布尔值，现在需要在目标 Marketplace Pro 测试账户通过本地支付公告回读门控之前同时存在 `account-bidding:<login>` 和 `billing-state:<login>`。CI 运行 `26018941515` 成功。2026-05-18 的实时复检将 Linear ITO-61 拆分为目标账户阻塞项。
- ECC-Tools 提交 `d5f60db` 为 `npm run billing:kv-readback` 添加了经过清理的 Marketplace 来源出处计数，包括 `marketplaceSourceRecords`、`marketplaceSourceWithWebhookEvidence`、`marketplaceSourceWithoutWebhookEvidence`、`byMarketplacePlanName` 和 `byMarketplaceEventAction`。2026-05-18 的实时 Wrangler OAuth 回读现可工作，发现 256 条账户计费记录、256 条计费状态记录、197 条 Marketplace 来源记录、59 条 Stripe 来源记录、53 条 Pro 记录、0 条 Marketplace Pro 记录、4 条 Marketplace webhook 出处记录（均为 `Open Source` 购买），以及 193 条无 webhook 出处的 Marketplace 来源记录。本地支付文案被 Linear ITO-61 阻塞，直到真正的 Marketplace 管理的 Pro webhook 创建目标账户出处，并且 `billing:kv-readback -- --wrangler --wrangler-bin ./node_modules/.bin/wrangler --account <github-login> --require-ready` 加上官方内部公告门控通过。
- ECC-Tools 提交 `13cd3fc` 规范化了计费状态键的大小写，使 Marketplace webhook 写入和公告回读在 GitHub 登录名大小写上保持一致；当前 head CI `26037611421` 通过。代码端的回读加固仍然是绿色，但它不创建实时的 Marketplace Pro 状态。
- ECC-Tools 提交 `69ca535` 展示了托管团队学习反馈控制：工具兼容性和团队待办路由现在显示保留天数、删除路由/SLA 和选择退出路由，然后再将自适应建议路由到团队拥有的队列。Linear ITO-52 已完成，CI 为 `26054455434`。
- ECC-Tools 提交 `e56fc1a` 将锁文件更新为 `brace-expansion@5.0.6`，修复了 Dependabot 警报 44 对应 CVE-2026-45149；GitHub API 在 `2026-05-18T19:10:15Z` 报告 `state: fixed`，当前 head CI `26054671308` 通过。
- ECC-Tools PR #89 合并为 `512bca6b99cdaa67058a6aa9a4e7e7f0b1d9873a`，添加了 `npm run billing:kv-readback -- --select-ready-target --require-ready`，使操作员可以证明存在就绪的 Marketplace Pro 账户而无需传递或打印登录名。2026-05-20 的生产 Wrangler OAuth 回读发现了类似就绪的 Marketplace Pro 记录，具有 webhook 出处和 0 个解析失败。所选目标报告仅打印了稳定指纹，确认了两个密钥族、`marketplace` 来源、`pro` 层级、座位就绪、webhook 证据就绪、自动超额禁用和 0 个阻塞项。旧的"无 Marketplace 管理的 Pro 目标计费状态"阻塞项已被清除。Linear 评论 `f14ed2fe-a219-470c-8119-63429e197027` 记录了经过编辑的回读计数。
- ECC-Tools PR #90 在验证、安全审计和 Workers 构建通过后合并为 `16a5bb33ee5ce7c31d2ad8d041e5afac03308f05`。它通过 `/api/billing/readiness?selectReadyTarget=1` 和 `npm run billing:announcement-gate -- --select-ready-target` 添加了选定目标官方公告门控，因此操作员不再需要为官方本地支付门控传递或打印原始的 GitHub 登录名。2026-05-20 的安全生产预检请求了一个选定的就绪目标，并将剩余阻塞项缩小为缺少本地/内部 `INTERNAL_API_SECRET` 承载令牌。本地支付文案仍被阻塞，直到该令牌路径可用且实时的 `billing:announcement-gate -- --select-ready-target` 调用通过。
- ECC-Tools PR #91 在验证、安全审计和 Workers 构建通过后合并为 `72119a1acc6f5a0cd3bb5d90afd6e87fd1fefd05`。它为公告门控和 KV 回读脚本添加了计费门控 env-file 操作员路径和 `--env-file` 支持，以及证明已加载的秘密和账户登录名不会被打印的哨兵测试。
- ECC-Tools PR #92 在验证、安全审计和 Workers 构建通过后合并为 `18d80197be779619283e0b37e2952bac53819a07`。它添加了可选的 `INTERNAL_OPERATOR_API_SECRET` 恢复承载令牌，使操作员可以在不轮换主 `INTERNAL_API_SECRET` 的情况下运行特权内部就绪门控；合并后的 Worker 在实时门控运行前已部署到 `api.ecc.tools`。
- ECC-Tools PR #93 在验证、安全审计和 Workers 构建通过后合并为 `d3d62df83fa075660fa4530c3e0edc311a4355fe`。它在应用启动检查清单和路线图中记录了实时的 2026-05-20 计费证据：选定的就绪 Marketplace Pro 目标，指纹 `e953a74209fe`，0 个 KV 阻塞项，预检就绪，`announcementGateReady: true`，0 个必需操作，0 个阻塞项，审计摘要为 6 通过 / 1 警告 / 0 失败。本地支付文案不再被计费证据阻塞，但最终公告时机仍需要发布、插件、实时 URL 和所有者批准门控通过。
- 交接文件 `ecc-supply-chain-audit-20260513-0645.md` 位于 `~/.cluster-swarm/handoffs/` 下，记录了 5月13日的供应链扫描：无活动中锁文件/清单命中 TanStack/Mini Shai-Hulud 指标；活动 npm 锁文件的 npm 审计/签名检查清洁；`ecc2` 的 `cargo audit` 清洁；主干 `pip-audit` 清洁；JARVIS 后端在支持的目标 Python 3.12 下的固定图 Python 审计清洁。
- PR #1861 验证刷新了 `node scripts/harness-audit.js --format json` 为 70/70，`npm run observability:ready` 为 21/21。
- PR #1862 在 JARVIS 后端 Python 审计针对支持的 Python 3.12 固定图重新运行后更新了本路线图。
- `docs/architecture/harness-adapter-compliance.md` 将 Claude Code、Codex、OpenCode、Cursor、Gemini、Zed 邻近工具、dmux、Orca、Superset、Ghast 和仅终端的支持映射到安装路径、验证命令和风险备注。
- `npm run harness:adapters -- --check` 验证公共适配器矩阵是否仍与 `scripts/lib/harness-adapter-compliance.js` 中的源数据匹配。
- `docs/releases/2.0.0-rc.1/publication-readiness.md` 将 GitHub 发布、npm dist-tag、Claude 插件、Codex 插件、OpenCode 包、计费和公告发布门控设置为需要最新的证据字段。
- `docs/releases/2.0.0-rc.1/naming-and-publication-matrix.md` 记录了 rc.1 的命名决策：以 Everything Claude Code (ECC) 发布，npm 保留 `ecc-universal`，Claude/Codex 插件 slug 保留 `ecc`，在发布管道得到验证之前推迟任何更广泛的仓库/包重命名。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-12.md` 记录了试运行发布证据通过：npm pack/publish 试运行、临时安装烟雾测试、Claude 插件验证/标签预检、Codex marketplace CLI 形状、OpenCode 构建以及剩余的批准门控发布阻塞项。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-13.md` 记录了发布就绪证据刷新：70/70 工具审计、适配器合规性 PASS、16/16 可观测性就绪、2376/2376 根 Node 测试、markdownlint、发布面和 npm publish 面测试，以及 462/462 `ecc2` Rust 测试。
- `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-13-post-hardening.md` 记录了 PR #1850 和 PR #1851 后加固后的发布就绪刷新：70/70 工具审计、适配器合规性 PASS、18/18 可观测性就绪、2380/2380 根 Node 测试、markdownlint、发布面和 npm publish 面测试、462/462 `ecc2` Rust 测试、npm 审计/签名检查、Rust 安全公告审计，以及 TanStack/Mini Shai-Hulud IOC 检查。
- 一个分离的清洁工作树在 `bfacf37715b39655cbc2c48f12f2a35c67cb0253` 上验证了 Claude 插件标签试运行（无 `--force`）、本地 marketplace 发现、临时 home 本地安装、已启用插件列表以及 `ecc@ecc` `2.0.0-rc.1` 的清洁卸载。
- `docs/architecture/evaluator-rag-prototype.md` 和 `examples/evaluator-rag-prototype/` 定义了第一个只读自改进工具原型：场景规格、追踪、报告、候选手册、验证器结果、已接受维护者清理、计费就绪、CI 故障诊断和工具配置质量候选项，以及 AgentShield 策略例外场景和被拒绝的不安全候选项。
- npm 包表面现在通过包 `files` 否定规则和发布面回归测试排除了 Python 字节码/缓存工件。
- `docs/legacy-artifact-inventory.md` 记录了当前检出中不存在 `_legacy-documents-*` 目录，将两个同级工作区级别的 `_legacy-documents-*` 仓库清点作为经过清理的提取来源，并将 `legacy-command-shims/` 归类为选择加入的归档/无需操作表面。
- `docs/stale-pr-salvage-ledger.md` 记录了过期 PR 清理结果、跳过的 PR、被取代的工作，以及剩余的 #1687、#1609、#1563、#1564 和 #1565 翻译器/人工审查尾项，现已附加到 Linear ITO-55。
- AgentShield PR #53 减少了两个上下文规则误报，并关闭了剩余的 AgentShield 议题。
- AgentShield PR #55 添加了 GitHub Action 组织策略执行，具有 `policy` / `fail-on-policy` 输入、`policy-status` / `policy-violations` 输出、作业摘要证据和策略违规注释。
- AgentShield PR #56 为组织策略违规添加了 SARIF/代码扫描输出，作为 `agentshield-policy/*` 结果。
- AgentShield PR #57 添加了开源、团队、企业、受监管、高风险钩子/MCP 和 CI 执行策略包预设以及 `agentshield policy init --pack`。
- AgentShield PR #58 添加了 MCP 包出处字段和报告级别的 npm 与 git、固定与未固定、已知良好和注册表支持的供应链证据计数。
- AgentShield PR #59 添加了自包含的 HTML 执行摘要，包含风险态势、关键/高优先级发现、类别暴露、README/API 文档、内置 CLI 烟雾验证和 1,704 测试覆盖。
- AgentShield PR #60 添加了类别级别的内置语料库基准输出、`readyForRegressionGate` 信号、终端 `--corpus` 类别覆盖、README/API 文档、内置 CLI 烟雾验证和 1,705 测试覆盖。
- AgentShield PR #61 通过仅锁文件的 `postcss` 8.5.6 -> 8.5.14 升级清除了剩余的 Dependabot 安全/错误修复 PR，在本地类型检查、完整测试、lint、构建以及远程自扫描/操作验证之后。
- AgentShield PR #62 添加了组织策略例外生命周期审计证据：活动、即将过期和已过期的例外计数；所有者、工单、范围、到期日和到期前天数报告；终端输出和 GitHub Action 作业摘要证据；README 文档；重建的操作包；以及 1,708 测试验证。
- AgentShield PR #63 在 GitHub Action 中暴露了基线漂移，具有 `baseline` / `save-baseline` 输入、基线漂移输出、作业摘要证据、回归注释、README/API 文档、重建的操作包，以及绿色的远程操作/自扫描/Node 验证。
- AgentShield PR #64 添加了一等公民 `agentshield baseline write` CLI 命令，具有严重性过滤、JSON 元数据输出、README/API 文档、重建的 CLI 包、本地 TDD 覆盖，以及绿色的远程操作/自扫描/Node 验证。
- AgentShield PR #65 为发布/安全 CI 加固锁定了工作流操作。
- AgentShield PR #66 禁用了发布发布作业中的缓存使用，使发布发布不依赖于可变恢复的构建状态。
- AgentShield PR #67 添加了第一个可移植的企业证据包：`agentshield scan --evidence-pack <dir>` 写入确定性的清单、README、JSON、HTML、SARIF、策略评估、基线比较和供应链工件，具有默认编辑和可选策略/基线证据的 `not-run` 标记。
- AgentShield PR #68 加固了证据包编辑，涵盖企业凭据族，包括 GitHub 细粒度 PAT、GitLab PAT、npm 令牌、Linear API 密钥、Stripe 密钥、Google API 密钥、Hugging Face 令牌、Vercel 令牌、AWS 访问密钥 ID 和 JWT 形状的凭据。
- AgentShield PR #69 添加了确定性工具适配器注册表。扫描报告现在在 JSON、markdown、终端和 HTML 输出中展示 Claude Code、OpenCode、Codex、Gemini、dmux、通用终端 agent 和项目本地模板的本地标记证据。
- AgentShield PDF 导出决策：暂缓原生 PDF 写入器。自包含的 HTML 执行报告仍然是可导出的购买者工件，需要时可通过打印为 PDF；原生 PDF 生成应等待明确的企业/合规需求或 HTML 报告中的打印保真度缺口。
- `docs/architecture/agentshield-enterprise-research-roadmap.md` 识别了下一个 AgentShield 企业信号：从扫描器/报告/策略门控转向团队控制平面，包含基线漂移、证据包、多工具适配器、语料库准确性门控、修复路由、威胁情报以及 ECC-Tools/GitHub App 集成。
- ECC PR #1778 从有用的过期 #1413 网络/家庭实验室架构师 agent 概念中恢复了相关内容。
- ECC-Tools PR #26 为缺少预算、配额、速率限制或成本验证证据的 AI 路由、Claude/模型调用、用量限制、配额和分析预算变更添加了成本/令牌风险预测性后续行动。
- ECC-Tools PR #27 为非阻塞的 `ECC Tools / PR Risk Taxonomy` 检查运行添加了安全证据、工具漂移、安装清单完整性、CI/CD 建议、成本/令牌风险和 agent 配置审查存储桶。
- ECC-Tools PR #28 为计划限制、权益、Marketplace 计划形态、订阅来源、座位和超额计费添加了计费就绪审计检查。
- ECC-Tools PR #29 为缺少评估、黄金追踪、基准或参考集证据的分析器、技能、agent、命令和工具指导变更添加了确定性参考集验证信号。
- ECC-Tools PR #30 将每次运行的后续生成上限为三个新的 GitHub 议题和一个草稿 PR，然后将剩余的确定性发现作为项目同步待办事项发出，用于 Linear/状态追踪而不会淹没追踪器。
- ECC-Tools PR #31 在分析完成评论中添加了审查后续信号，针对未解决的变更请求、未解决或过时的审查讨论，以及没有明确批准的审查活动。
- ECC-Tools PR #32 为缺少失败夹具、捕获日志、故障排除说明、试运行证据或回归覆盖的工作流和测试运行器变更添加了 CI 故障模式预测性后续行动。
- ECC-Tools PR #33 为缺少工具审计、适配器矩阵、跨工具文档或兼容性回归证据的 MCP、插件、agent、钩子、命令和工具配置变更添加了工具配置质量预测性后续行动。
- ECC-Tools PR #34 为缺少示例、验证、评估或参考证据的技能、agent、命令和规则指导变更添加了技能质量预测性后续行动和技能质量 PR 风险存储桶。
- ECC-Tools PR #35 为缺少参考集比较、黄金追踪、基准、夹具或评估运行证据的检索、嵌入、排名和评估器变更添加了 RAG/评估器预测性后续行动和 RAG/评估器证据 PR 风险存储桶。
- ECC-Tools PR #36 添加了深度分析器预测性后续行动、深度分析器证据 PR 风险存储桶，以及用于推迟后续工作的 Linear 就绪项目同步待办事项表格。
- ECC-Tools PR #37 添加了维护的分析器语料库夹具、语料库验证测试，以及用于未来预测性后续行动和 PR 风险分类检查的同位分析器参考集证据识别。
- ECC-Tools PR #38 添加了 PR 审查/过期清理预测性后续行动、PR 审查/清理证据分类存储桶，以及用于过期关闭清理、审查者讨论和重新开放流程证据的维护语料库夹具。
- ECC-Tools PR #39 为推迟的后续待办事项添加了选择加入的原生 Linear GraphQL 同步，在配置了 `LINEAR_API_KEY` 和 `LINEAR_TEAM_ID` 时创建或重用 Linear 议题，同时保留 GitHub 对象上限。
- ECC-Tools PR #40 添加了检入的评估器/RAG 语料库契约，涵盖过期 PR 清理、计费就绪、CI 故障诊断、工具配置质量、AgentShield 策略例外、技能质量证据、深度分析器证据和 RAG/评估器比较证据，每个场景都演练了缺失证据和证据支持的差异。
- ECC-Tools PR #41 加固了供应链依赖。
- ECC-Tools PR #42 添加了 AgentShield 证据包缺口预测，并将缺失的策略/基线/允许列表/抑制/供应链证据路由到 PR 风险分类、后续草稿和 Linear 就绪待办表格。
- ECC-Tools PR #43 识别了具体的 AgentShield #67 证据包工件契约，使规范的包文件能够满足分类要求，生成的后续 PR 将维护者引导至 `agentshield scan --evidence-pack <dir>`。
- ECC-Tools PR #55 添加了第一个托管/深度分析就绪信号：分析评论现在在将工作路由到 CI、AgentShield、工具、参考集、RAG/评估器、AI 路由、成本控制和 Linear/项目追踪泳道之前，将仓库分类为仅提交历史、有证据支持或深度就绪。
- ECC-Tools PR #56 将该信号转化为托管执行计划契约：`/api/analysis/depth-plan` 返回就绪/阻塞的作业和下一步行动文本，而不计费分析用量或创建包 PR。
- ECC-Tools PR #57 实现了第一个特定作业的托管执行器：`/api/analysis/jobs/ci-diagnostics` 重用深度就绪门控、内部 API 认证、安装所有权、仓库访问计费检查、上限的工作流文件读取和用量计费，以返回具体的 CI 加固发现。
- ECC-Tools PR #58 实现了第二个特定作业的托管执行器：`/api/analysis/jobs/security-evidence-review` 将相同的托管门控应用于 AgentShield 证据包、策略、基线、SBOM、SARIF 和安全扫描器工件。
- ECC-Tools PR #59 实现了第三个特定作业的托管执行器：`/api/analysis/jobs/harness-compatibility-audit` 将相同的托管门控应用于 Claude、Codex、OpenCode、MCP、插件和跨工具证据，同时避免获取本地含秘密的工具配置。
- ECC-Tools PR #60 实现了第四个特定作业的托管执行器：`/api/analysis/jobs/reference-set-evaluation` 将相同的托管门控应用于分析器语料库、RAG/评估器、PR 清理、工具、安全和 CI 故障模式参考证据，同时避免获取明显的含秘密夹具。
- ECC-Tools PR #61 实现了第五个特定作业的托管执行器：`/api/analysis/jobs/ai-routing-cost-review` 将相同的托管门控应用于模型路由、令牌预算、用量限制、速率限制、计费/权益、成本回归和成本策略证据，同时避免获取明显的含秘密路径。
- ECC-Tools PR #62 实现了第六个特定作业的托管执行器：`/api/analysis/jobs/team-backlog-routing` 将相同的托管门控应用于路线图、运行手册、交接、发布计划、议题模板、所有权、项目追踪器、待办事项和后续证据，同时避免获取明显的含秘密路径。
- ECC-Tools PR #63 在排队 PR 分析完成后发布托管深度计划检查运行，使六个托管执行器命令在 PR head SHA 上可见，而不将检查变为合并阻塞项。
- ECC-Tools PR #64 将这些命令连接到队列：维护者可以在 PR 上评论 `/ecc-tools analyze --job ci-diagnostics`、`security-evidence`、`harness-compatibility`、`reference-set-evaluation`、`ai-routing-cost` 或 `team-backlog`，并在 PR 评论中接收托管作业结果。
- ECC-Tools PR #65 将已完成和阻塞的托管作业结果持久化到分析缓存中 30 天，并发布非阻塞的 `ECC Tools / Hosted Job: ...` 检查运行，使维护者可以从 PR 检查界面扫描托管结果，而无需重新阅读旧评论。
- ECC-Tools PR #66 通过 `/ecc-tools analyze --job status` 从 PR 评论中暴露缓存结果，总结 PR head 的已完成、阻塞和尚未运行的托管作业，并推荐下一个托管作业命令。
- ECC-Tools PR #67 将这些缓存结果反馈到托管深度计划检查运行中，使排队的分析从缓存状态推荐下一个未运行的已就绪托管作业，而不是重复静态的加载顺序。
- ECC-Tools PR #68 添加了第一个评估器支持的托管升级门控：打开/同步的 PR 获得一个非阻塞的 Hosted Promotion Readiness 检查运行，该运行在变更文件匹配夹具场景但缺少其期望的证据工件时，利用评估器/RAG 语料库生成警告。
- ECC-Tools PR #69 扩展了该门控，为当前 PR head 对缓存的已完成托管作业输出进行评分，使托管工件可以在检查报告升级缺口之前满足语料库证据期望。
- ECC-Tools PR #76 在托管安全审查中消费了 AgentShield PR #89 的车队输出：`agentshield-evidence/fleet-summary.json` 现在被归类为 `evidence-pack-fleet`，无效包和安全阻塞路由成为高严重性托管发现，策略、基线和供应链路由产生所有者就绪的审查发现。
- ECC-Tools PR #77 合并为 `31fd883b3f0cee135aee4839b01d34855b7867f6`，在托管作业 PR 评论和检查运行详情中添加了 `Evidence` 列，为每个发现展示最多三个源证据路径，使 AgentShield 车队派生的发现将操作员指向确切的包工件。
- ECC-Tools PR #78 合并为 `0d4eb949aa56f56da88e6654273a22ffb95983a1`，将 AgentShield 车队路由链接到托管工具兼容性审查：车队摘要被收集为工具证据，目标路径被映射到 Claude、Codex、OpenCode、MCP、插件和跨工具所有者，路由的发现携带源证据路径供操作员审查。
- ECC-Tools PR #79 合并为 `67ee247ae1b7b50ecc1261ed5d62d65cc8390da8`，编辑了计费公告门控账户输出：计费预检和实时回读现在打印稳定的账户指纹和经过清理的就绪布尔值，而非原始账户登录名或 KV 密钥名称。
- ECC-Tools PR #80 合并为 `4efc8cc858022f84c844690f3298633b081c4398`，要求运行时回执失败原因，然后工具运行时回执才能算作托管可观测性证据。
- ECC-Tools PR #81 合并为 `1fbf635f492284f75ba7166c029c39eb8cc15794`，在托管安全审查中保留 AgentShield 车队审批 ID，使策略升级后续行动保持所有者审查身份的稳定性。
- ECC-Tools PR #82 合并为 `7a7b4d096a176ae80b3a2076c09d45601e36013a`，在托管评论和检查运行中渲染 AgentShield 车队审批 ID，为操作员提供从托管安全审查直接回到 AgentShield 策略升级审查项的桥梁。
- ECC-Tools PR #83 合并为 `b6b107f33961bef18a85fb619f3a976eb5d752dd`，使 Linear 后续同步在标题回退之前重用确定性外部 ID，防止在重复的 `/ecc-tools followups sync-linear` 运行期间产生重复的推迟待办议题。
- ECC-Tools PR #84 合并为 `73bac7058071c55cb30c6b8ac6db779b3660c02c`，在工作区令牌/团队已配置时将托管的 AgentShield 修复项同步到 Linear；托管结果评论现在包含创建/重用的 Linear 修复链接。
- ECC-Tools PR #85 合并为 `1637e0f2bfa0a889387f2c20675680ccc5528123`，为排队、完成、阻塞、失败和预算阻塞状态向 `ANALYSIS_CACHE` 发出托管作业可观测性事件，包括预算快照和结果计数。
- ECC-Tools PR #86 合并为 `5a9e94d3ff860307c3e7fd9fd065f0de2bd633dd`，在 `/ecc-tools analyze --job status` 中读取最近的可观测性事件，使状态评论在最新作业运行旁显示预算快照、阻塞结果和预算阻塞结果。
- ECC-Tools PR #87 合并为 `508fbc02b63cf1fcb5af2f3624608fa66e53b5d4`，将相同的托管可观测性回读添加到托管深度计划检查运行中，使 PR 检查表面与状态评论保持一致。
- ECC-Tools PR #88 合并为 `c836ac3fb24ed7e2ae38cd61e41c9651ac9c00f8`，在 `/api/analysis/observability` 暴露了经过身份验证的托管可观测性 API 回读，按事件类型和作业汇总最近的托管事件，同时跳过格式错误的过期 KV 记录。部署运行手册现在包括用于操作员/仪表盘回读的生产烟雾命令。
- AgentShield PR #90 合并为 `6d1c57c92000541d65a3b6bc366f0322d7d0dacc`，添加了持久的车队 `reviewItems`：`agentshield evidence-pack fleet --json` 现在返回所有者就绪的审查项，包含路由、严重性、仓库/目标上下文、源证据路径、原因和建议；文本 CLI 为操作员打印相同的路由后续列表。
- AgentShield PR #91 合并为 `73e1e3586dc4513a462e39c9799f75eea104e110`，添加了持久的策略包导出：`agentshield policy export` 写入每个选定包一个 JSON 策略，外加一个带校验和的 `manifest.json`，包含包选择、所有者、名称前缀和用于分支保护审查或下游策略升级的 JSON 输出。
- AgentShield PR #92 合并为 `e7e259dc6212b63a8e03a253ca6b8c1e3c2abff7`，为这些包添加了受保护的升级门控：`agentshield policy promote` 验证导出清单和选定策略的 SHA-256 摘要，拒绝被篡改的策略 JSON，对多包清单要求显式包选择，并在写入活动 `.agentshield/policy.json` 前支持试运行 JSON 审查。
- AgentShield PR #94 合并为 `4caee27acfadb50a4cd024e738b5c3cbd4b0bb03`，为 Zed 和 VS Code 添加了编辑器原生适配器覆盖。Zed 的 `.zed/settings.json`、`.zed/tasks.json` 和 `.zed` 钩子代码文件现在都是扫描输入，适配器报告暴露 Zed 的 MCP/工具权限/任务元数据和 VS Code 的工作区/任务/扩展元数据，`.zed/setup.mjs` 被 AI 工具持久性 IOC 规则覆盖。
- AgentShield PR #95 合并为 `25d91f0002214c408da4ceaac7def20bad40ca10`，清除了 `brace-expansion` Dependabot 警报。锁文件现在将有漏洞的传递性 5.x 副本解析到 `5.0.6`；剩余的 1.x 副本在公告范围之外。
- AgentShield 主分支提交 `87aec47fb55d04ea28d494852d4f664c268c5601` 用持久的 `reviewItems` 扩展了策略升级，用于清单摘要证据、策略所有者批准、受保护的回滚 PR 交接和运行时烟雾测试。本地验证通过了 `npm run typecheck`、`npm run lint` 和 `npm test`；GitHub Actions 运行 `25985170621` 在 Node 18、20 和 22 以及自扫描示例上成功完成，兄弟 AgentShield 自扫描/测试 GitHub Action 运行也成功完成。
- AgentShield 主分支提交 `28d08c7f9961eaa54804b26e6352d23b64ae2776` 为 `.npmrc`、`.pnpmrc`、`.yarnrc`、`.yarnrc.yml`、`pnpm-workspace.yaml` 和 `pnpm-workspace.yml` 添加了包管理器加固漂移检测，包括明文注册表凭据检测、显式生命周期脚本启用以及缺失或弱的发布时间冷却发现。本地验证通过了聚焦的规则/扫描器测试、`npm run typecheck`、`npm run lint`、`npm run build`、完整 `npm test -- --run` 和 `git diff --check`；GitHub Actions 运行 `25986170958` 成功完成，兄弟 AgentShield 自扫描和测试 GitHub Action 运行通过。
- AgentShield 主分支提交 `659f569190f85f6f0808353e096d66c0a6d7817e` 将所有工作流操作 pin 更新为当前的 SHA 锁定 `actions/checkout@v6.0.2` 和 `actions/setup-node@v6.4.0`；GitHub Actions 运行 `25986221319` 成功完成，之前 Node 20 操作运行时弃用注释已从最终 CI 监控输出中消失。
- AgentShield 主分支提交 `ee585cd` 在本地验证显示 npm `10.9.4` 拒绝 `min-release-age` 后修正了包管理器加固指导：npm 配置现在被扫描生命周期/令牌漂移和不支持的发布时间密钥，而可强制执行冷却发现保持在 pnpm 的 `minimumReleaseAge` / `minimum-release-age` 和 Yarn 的 `npmMinimalAgeGate` 上。本地验证通过了包管理器/扫描器测试、`npm run typecheck`、`npm run lint`、`npm run build` 和 `git diff --check`；GitHub Actions 运行 `25986719058`、Test GitHub Action 运行 `25986719054` 和 AgentShield 自扫描运行 `25986719066` 成功完成。
- AgentShield 主分支提交 `1124535345d7040242ecd3803f65bcd4dcaf6ec2` 通过 GitHub Action 暴露了包管理器加固，使 CI/托管消费者可以将注册表凭据、生命周期脚本和发布时间门控漂移与通用发现计数分开路由。本地验证通过了聚焦的 action 测试、`npm run typecheck`、`npm run lint`、`npm run build`、完整 `npm test` 和 `git diff --check`；GitHub Actions CI 运行 `25994354007`、Test GitHub Action 运行 `25994354011` 和 AgentShield 自扫描运行 `25994354026` 成功完成。
- ECC PR #1803 在维护者清理、与当前 `main` 对齐、完整本地验证以及保留作者删除不完整的 ja-JP 和 zh-CN Quarkus 翻译后，落地了贡献者 Quarkus 处理分支。
- ECC PR #1812 通过维护者拥有的分支（带来源信用、目录同步和完整本地/远程验证）从过期 PR #1310 中清理了有用的 Django 审查者、Django 构建解析器和 Django Celery 指导。
- ECC PR #1813 将过期 PR 清理账本扩展到 #1325、#1414、#1478、#1504 和 #1603 的来源到清理映射，确认这些有用的过期贡献已通过后续维护者 PR 被保留。
- ECC PR #1815 将有用的过期 #1304 成本追踪和 #1232 技能侦察工作清理到当前的命令/技能约定中，包含当前目录同步和完整本地/远程验证。
- ECC PR #1816 将有用的过期 #1659 前端设计指导清理到规范的 ECC 技能布局中，同时保留官方 Anthropic `frontend-design` 技能保持外部来源的护栏。
- ECC PR #1817 清理了有用的过期 #1658 代码审查者误报护栏，为 HIGH/CRITICAL 发现添加了证明门控、常见误报排除和回归测试。
- ECC PR #1818 记录了 5月12日的过期清理差距通过，分类了已存在的工作、跳过的工作和翻译器/人工审查遗留项。


## 操作规则

- 保持公共 PR 和议题低于 20 个，以零作为发布泳道的首选目标。
- 在每个 GA 就绪批次之后，维持 80/80 工具审计和 21/21 可观测性就绪。
- 在 GitHub 发布、npm/包状态、计费状态和插件提交表面以最新证据验证之前，不发布版本或社交公告。
- 不要将关闭的过期 PR 视为丢弃。将每次清理批次与一次清理通过配对：检查已关闭的差异，在维护者拥有的分支上移植有用的兼容工作，并注明来源 PR。
- 使用 Linear 项目文档/评论进行项目级别的更新，因为此工作区中的项目状态更新已禁用；当泳道需要持久的执行所有者时，创建或更新议题。

## 提示到工件执行检查清单

此表格将长的操作员提示与具体的工件关联起来。除非证据列存在且已最新验证，否则状态不会标记为完成。

| 提示要求 | 必需工件或门控 | 当前证据 | 状态 |
| --- | --- | --- | --- |
| 保持公共 PR 低于 20 个 | 仓库族 PR 复检 | 在合并 ECC PR #2013、ECC-Tools PR #79、JARVIS PR #15 和 JARVIS PR #16 后的 2026-05-19 晚平台审计中，跨 `ECC`、AgentShield、JARVIS、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` 为 0 个开放 PR | 完成 |
| 保持公共议题低于 20 个 | 仓库族议题复检 | 在 2026-05-19 实时平台审计刷新后，跨 `ECC`、AgentShield、JARVIS、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` 为 0 个开放议题 | 完成 |
| 管理仓库讨论 | 仓库族讨论复检加响应手册 | 平台审计报告 0 个讨论维护者接触缺口和 0 个缺少已接受答案的可回答 Q&A；主干在 #2003 以维护者响应被路由后有 59 个总讨论；`docs/architecture/discussion-response-playbook.md` 区分了支持、维护者协调、过期/已结案、发布、信息性和安全敏感响应路径 | 完成 |
| 管理 PR 讨论 | PR 审查/评论关闭加合并/关闭状态 | ECC #1990-#2013 通过工具审计、规范身份、发布视频套件、增长外联、证据刷新、视觉 QA、套件计数、所有者批准包、所有者批准仪表盘门控、Linear 就绪证据、供应链证据门控、按项目 Claude Code 适配器、持续学习项目注册表卫生、GateGuard 引用 git 内省和确定性发布批准门控批次合并；ECC-Tools #79 和 JARVIS #15/#16 也已合并；无开放的追踪 PR 剩余 | 完成 |
| 清理有用的过期工作 | `docs/stale-pr-salvage-ledger.md` 加 `docs/legacy-artifact-inventory.md` | 账本记录了已清理、被取代、跳过和人工审查尾项；#1815-#1818 添加了成本追踪、技能侦察、前端设计指导、代码审查者误报护栏和 5月12日差距通过；#1687、#1609、#1563、#1564 和 #1565 本地化尾项已附加到 Linear ITO-55 供语言所有者审查，无自动导入仍为发布阻塞 | 完成；发布前重复遗留扫描 |
| ECC 2.0 预览包就绪 | 发布文档、快速入门、发布就绪、发布说明 | `docs/releases/2.0.0-rc.1/` 和就绪文档在树中；5月19日/20日证据记录了队列清零状态、规范 ECC 身份、发布视频套件、增长外联包、所有者批准包、本地 2568 测试套件、PR #2001 合并和 GitHub Actions 运行 `26102500291`、PR #2002 所有者批准仪表盘门控刷新和 GitHub Actions 运行 `26103853507`、PR #2004 Linear 就绪证据同步和 GitHub Actions 运行 `26105012698`、PR #2008 供应链证据门控 CI 运行 `26108473648`、PR #2006 后主 CI 运行 `26109953093`、PR #2009 项目注册表卫生 GitHub Actions 运行 `26111313938`、PR #2009 后主 CI 运行 `26111946778`、PR #2011 GateGuard 后主 CI 运行 `26113695068`、PR #2013 发布批准后主 CI 运行 `26128749863`、PR #2019 后主 CI 运行 `26135974576`、PR #2020 后主 CI 运行 `26136949698`、ECC-Tools #91 主 CI 运行 `26137280847`、5月20日操作员仪表盘、`owner-approval-packet-2026-05-19.md`、`release-approval-gate.js` 和预览包烟雾摘要 `eebb8a66c33e` | 需要最终发布批准 |
| Hermes 专业技能安全包含 | Hermes 设置/导入文档和经过清理的技能表面 | Hermes 设置和导入手册是公开的；秘密保持本地 | 需要最终发布审查 |
| 命名和重命名就绪 | 跨包/插件/文档/社交媒体表面的命名矩阵 | `docs/releases/2.0.0-rc.1/naming-and-publication-matrix.md` 记录了当前包、仓库、Claude 插件、Codex 插件、OpenCode 和 npm 可用性证据 | rc.1 完成；发布后重命名保持为未来工作 |
| Claude 和 Codex 插件发布 | 包含必需工件和状态的联系/提交路径 | 发布就绪、命名矩阵和 5月12日试运行证据记录了插件验证、清洁检出 Claude 标签/安装烟雾和 Codex marketplace CLI 形状 | 需要明确批准才能进行真实标签/推送和 marketplace 提交 |
| 文章、推文和公告 | X 线程、LinkedIn 文案、GitHub 发布文案、推送检查清单、合作伙伴/赞助商/演讲包 | 草稿发布配套材料和批准门控外联文案存在于 rc.1 发布文档下 | 需要 URL 支持的刷新和人工批准后才能发布或发送 |
| AgentShield 企业迭代 | 策略门控、SARIF、包、出处、语料库、HTML 报告、例外生命周期审计、基线漂移 Action/CLI 表面、证据包编辑、工具适配器注册表、编辑器原生 Zed/VS Code 适配器覆盖、Dependabot 警报关闭、企业研究路线图、供应链加固发布路径、CI 安全基线指纹、语料库准确性建议、修复工作流阶段、环境代理劫持语料库覆盖、Mini Shai-Hulud 完整活动包 IOC、CI 出处证据包、插件缓存运行时置信度分类、证据包消费者回读、车队级证据包路由、车队审查项、车队审查工单负载、校验和备份的策略导出、校验和验证的策略升级、策略升级审查项、包管理器加固漂移检测、npm 发布时间门控指导修正、工作流操作运行时 pin 刷新、包管理器加固 Action 输出、策略升级 Action 输出、ECC-Tools 托管消费升级 Action 输出、ECC-Tools 操作员可见升级输出值、ECC-Tools 托管升级裁判审计追踪 | PR #53、#55-#64、#67-#69、#78-#92、#94 和 #95 落地了测试证据，ECC-Tools #76 在托管安全审查中消费车队摘要输出，#77 在托管发现输出中展示源证据路径，#78 将车队路由链接到工具所有者审查；AgentShield #91 添加了用于分支保护审查和下游升级的 `agentshield policy export` 包；AgentShield #92 添加了 `agentshield policy promote`，包含摘要验证、篡改拒绝、显式包选择、试运行审查和在写入活动策略前输出 JSON；AgentShield #94 添加了 Zed/VS Code 适配器检测、`.zed/settings.json` 和 `.zed/tasks.json` 扫描发现以及 `.zed/setup.mjs` AI 工具持久性 IOC 覆盖；AgentShield #95 用打了补丁的锁文件和合并后 0 个开放 Dependabot 警报清除了 `brace-expansion` Dependabot 警报；AgentShield 提交 `87aec47` 为摘要证据、所有者审查、受保护回滚 PR 交接和运行时烟雾测试添加了 `reviewItems`，具有绿色本地和远程 CI；AgentShield 提交 `28d08c7` 为明文注册表凭据、生命周期脚本启用和弱的 pnpm/Yarn 发布时间冷却添加了包管理器加固漂移检测，具有绿色本地和远程 CI；AgentShield 提交 `659f569` 将所有工作流操作运行时 pin 刷新为 SHA 锁定的 checkout v6.0.2 和 setup-node v6.4.0，具有绿色远程 CI 和无剩余操作运行时弃用注释；AgentShield 提交 `ee585cd` 通过标记不支持的 npm 发布时间密钥并将可强制执行冷却发现保持在 pnpm/Yarn 上修正了 npm 发布时间指导，具有绿色本地和远程 CI；AgentShield 提交 `1124535` 暴露了包管理器加固状态/计数输出和编辑后的作业摘要部分，用于注册表凭据、生命周期脚本和发布时间门控，具有绿色本地和远程 CI；AgentShield 提交 `1593925` 暴露了策略升级状态/计数/摘要输出和作业摘要审查项，用于所有者批准、受保护回滚和运行时烟雾，并在同一 Action 作业用升级策略扫描时将运行时烟雾标记为已验证；AgentShield 提交 `840952a` 添加了 Linear/操作员就绪车队审查工单负载，并用绿色本地和远程 CI 扩展了当前 Mini Shai-Hulud IOC 面包屑；ECC-Tools 提交 `8658951` 将这些策略升级 Action 输出路由到托管安全审查发现和 Hosted Promotion Readiness 评分中；ECC-Tools 提交 `16c537f` 在托管安全作业评论/检查运行中渲染策略升级状态、包、审查项计数、需要行动计数和摘要；ECC-Tools 提交 `05d4e82` 渲染托管升级裁判请求指纹和允许引用计数，不含原始提供者输出；原生 PDF 导出被推迟，以自包含 HTML 加打印到 PDF 取代，直到出现明确的企业需求；`docs/architecture/agentshield-enterprise-research-roadmap.md` 现在包含已落地的基线漂移、证据包、编辑、适配器注册表、供应链加固、哈希基线指纹、语料库准确性建议、修复工作流、环境代理劫持语料库、Mini Shai-Hulud 完整活动包表、`ci-context.json` 出处、`plugin-cache` 置信度、`evidence-pack inspect` 回读、`evidence-pack fleet` 路由、车队 `reviewItems`、车队审查工单负载、策略导出、策略升级、策略升级 `reviewItems`、包管理器加固 Action 输出、策略升级 Action 输出、托管消费升级 Action 输出、操作员可见升级输出值、托管升级裁判审计追踪、编辑器原生适配器覆盖和 Dependabot 关闭 | 下一步工作流自动化应在 Marketplace/支付门控后深化实时操作员批准/回读 |
| ECC Tools 下一级应用 | 计费审计、PR 检查、深度分析器、同步待办事项、评估器/RAG 语料库、托管升级裁判审计追踪、本地支付回读、就绪 Marketplace Pro 目标选择、选定目标公告门控、计费门控 env-file 操作员路径、托管可观测性、AgentShield 车队摘要托管路由、托管发现证据路径、工具路由策略链接、策略升级 Action 输出托管遥测和操作员可见升级输出值 | PR #26-#43 加 #53-#93 落地了测试证据，涵盖托管分析、托管升级就绪、模型裁判执行、本地支付公告门控、AgentShield 证据消费、托管修复/Linear 同步、托管可观测性回读、就绪 Marketplace Pro 目标选择、选定目标官方公告门控和 env-file 操作员加载；ECC-Tools #89 在验证、安全审计和 Workers 构建通过后合并为 `512bca6`，2026-05-20 生产 Wrangler OAuth 回读发现了类似就绪的 Marketplace Pro 记录且具有 webhook 出处，选择了具有两个密钥族的目标，报告了 0 个阻塞项而不打印登录名；ECC-Tools #90 在验证、安全审计和 Workers 构建通过后合并为 `16a5bb3`，生产预检现在请求 `/api/billing/readiness?selectReadyTarget=1` 而不使用原始登录名；ECC-Tools #91 以 `--env-file` 支持被忽略的本地计费凭据和哨兵无秘密/无登录输出测试合并为 `72119a1`；ECC-Tools #92 合并为 `18d8019`，将非破坏性的 `INTERNAL_OPERATOR_API_SECRET` 路径部署到 `api.ecc.tools`，2026-05-20 实时选定目标门控返回 `announcementGateReady: true`，0 个需要行动和 0 个阻塞项；ECC-Tools #93 合并为 `d3d62df`，在应用启动检查清单和路线图中记录实时计费证据 | 在启动前立即复检 KV 回读和选定目标公告门控；将本地支付文案保持在最终发布、插件、实时 URL 和所有者批准门控之后 |
| GitGuardian/Dependabot/CodeRabbit 风格检查 | 非阻塞分类、确定性后续检查和本地供应链门控 | ECC-Tools 风险分类检查加后续信号已落地，包括技能质量、深度分析器证据、分析器语料库证据、RAG/评估器证据、PR 审查/清理证据和 AgentShield 证据包证据；#1846 添加了 npm 注册表签名门控；#1848 添加了供应链事件响应手册和 `pull_request_target` 缓存中毒验证器护栏；#1851 添加了特权检出凭据持久性护栏；AgentShield #78、JARVIS #13 和 ECC-Tools #53 在主干外应用了相同的加固 | 当前供应链门控完成；更深层次的托管审查功能保持为未来工作 |
| 工具无关的学习系统 | 审计、适配器矩阵、可观测性、追踪、升级循环 | 审计/适配器/可观测性门控加 `docs/architecture/evaluator-rag-prototype.md`、`examples/evaluator-rag-prototype/` 和 ECC-Tools PR #40 定义了只读的过期清理、计费就绪、CI 故障诊断、工具配置质量、AgentShield 策略例外、技能质量证据、深度分析器证据和 RAG/评估器比较场景，包含追踪、报告、手册、验证器和预测性检查工件；ECC-Tools PR #68-#72 现在将该语料库转化为确定性的 PR 检查运行门控，具有缓存托管输出评分、排名检索候选项、模型提示种子、默认失败的托管模型裁判请求契约，以及严格托管证据门控后的选择加入实时模型执行 | 确定性托管 PR 检查、缓存输出评分、检索规划、裁判契约和门控模型执行已集成 |
| Linear 路线图详细 | Linear 项目文档/评论加仓库镜像 | 仓库镜像存在，议题创建重新可用；5月19日同步添加了 PR #2002 后文档 `ecc-may-19-post-pr-2002-sync-64cef8f668e0`、项目评论 `a6411e3a-8c8e-4a58-adba-687e77d4c543`、ITO-44/47/48/49/51/54/56 议题评论，以及 ITO-47、ITO-48、ITO-49、ITO-51、ITO-54 和 ITO-56 的进行中状态；晚班批次添加了文档 `ecc-may-19-late-queue-zero-and-release-gate-sync-1c26f65e6b3f`、项目评论 `d42bf0e2-7a8e-4934-9f3f-e281498ee805`，以及 PR #2013、ECC-Tools #79 和 JARVIS #15/#16 的 ITO-44/50/54/56/61 评论，因为项目状态更新在工作区中已禁用 | 在每次重要合并批次后需要定期文档/评论更新 |
| 流程分离和进度追踪 | 具有所有者工件和更新节奏的流程泳道 | 本路线图在下方定义了泳道，`docs/architecture/progress-sync-contract.md` 使 GitHub/Linear/交接/路线图同步成为就绪门控的一部分 | 活跃 |
| 实时 Linear 同步 | 项目文档/评论加用于泳道更新的议题评论 | ECC-Tools #39 为推迟的后续待办事项实现了选择加入 Linear API 同步，ECC-Tools #54 在未打开草稿 PR 外壳时将该待办事项中的已就绪 PR 草稿添加进去；`docs/architecture/progress-sync-contract.md` 定义了本地文件支持的实时边界；5月18日和5月19日的实时连接器评论在项目状态更新返回禁用后发布到了 ECC 平台项目和泳道议题 | 需要工作区配置/产品回滚来实现托管议题同步 |
| 自用可观测性 | 本地就绪门控、追踪、状态快照、HUD/状态契约、风险账本、进度同步契约 | `npm run observability:ready` 报告 21/21 | 本地门控完成 |
| 正确的发布和通知 | 发布标签、npm 发布状态、插件状态、社交媒体帖子 | 发布就绪门控存在，附带 5月12日试运行和 5月13日就绪证据 | 未完成；需要批准/实时 URL |

## 执行泳道和追踪契约

在 Linear 议题容量可用之前，本文档是持久的执行账本，Linear 仅接收项目状态更新。同步契约位于 `docs/architecture/progress-sync-contract.md`。当容量可用时，以下每个泳道应成为一组链接回仓库证据和合并提交的 Linear 议题。

| 泳道 | 真相来源 | 下一个追踪工件 | 更新节奏 |
| --- | --- | --- | --- |
| 队列卫生和清理 | GitHub PR/议题状态、清理账本 | 为任何未来的过期关闭附加账本条目 | 每次清理批次 |
| 发布和发布 | rc.1 发布文档、发布就绪文档 | 命名矩阵和插件提交/联系检查清单 | 任何标签前 |
| 工具操作系统核心 | 审计、适配器矩阵、可观测性文档、`ecc2/` | HUD/会话控制验收规范 | 每周直到 GA |
| 评估和 RAG | 参考集验证、工具审计、追踪、ECC-Tools 语料库 | 只读评估器/RAG 原型加过期清理、计费就绪、CI 故障诊断、工具配置质量、AgentShield 策略例外、技能质量证据、深度分析器证据和 RAG/评估器比较夹具；ECC-Tools #68 将语料库发布为托管升级就绪检查运行，#69 针对同一语料库对缓存的托管作业输出进行评分，#70 发出排名检索候选项加模型提示种子，#71 添加默认失败的托管模型裁判请求契约，#72 仅在明确启用并由托管检索引用支持时执行该裁判；ECC-Tools `16c537f` 在托管安全评论/检查中展示策略升级 Action 输出值；ECC-Tools `05d4e82` 添加了带有请求指纹和允许引用计数的托管模型裁判审计追踪 | 具有 webhook 出处的 Marketplace Pro 计费状态验证 |
| AgentShield 企业 | AgentShield PR 证据和路线图备注 | 车队路由在 #89 中落地，继 #88 中证据包检查/回读发货后；#90 发出车队 `reviewItems`；#91 导出基于校验和的策略包；#92 将这些包中基于校验和验证的策略升级为活动策略文件；#94 添加了 Zed 和 VS Code 适配器检测、Zed 项目扫描发现和 `.zed/setup.mjs` 持久性 IOC 覆盖；#95 关闭了 `brace-expansion` Dependabot 警报，合并后 0 个开放警报；AgentShield `87aec47` 添加了策略升级 `reviewItems`；`28d08c7` 添加了包管理器加固漂移检测；`659f569` 刷新了工作流操作运行时 pin；`ee585cd` 修正了不支持的 npm 发布时间指导，并将可强制执行冷却发现保持在 pnpm/Yarn 上；`1124535` 暴露了用于 CI/托管路由的包管理器加固 Action 输出；`1593925` 暴露了策略升级 Action 输出和运行时烟雾作业摘要证据；`840952a` 添加了车队审查工单负载和当前 Mini Shai-Hulud IOC 面包屑；ECC-Tools #76 消费车队摘要，#77 在托管发现中展示源证据路径，#78 将车队路由链接到工具所有者，ECC-Tools `8658951` 消费策略升级 Action 输出，ECC-Tools `16c537f` 渲染操作员可见的输出值 | 在 Marketplace/支付门控后深化实时操作员批准/回读 |
| ECC Tools 应用 | ECC-Tools PR 证据、计费审计、风险分类、评估器/RAG 语料库 | ECC-Tools #53 发布了供应链工作流加固分支，#54 追踪 Linear/项目待办事项中的已就绪 PR 草稿，#55 分类分析深度就绪度，#56 暴露托管执行计划，#57 执行第一个托管 CI 诊断作业，#58 执行托管安全证据审查作业，#59 执行托管工具兼容性审计，#60 执行托管参考集评估，#61 执行托管 AI 路由/成本审查，#62 执行托管团队待办路由，#63 发布托管深度计划检查运行，#64 从 PR 评论分发托管作业，#65 持久化托管结果历史/检查运行，#66 从 PR 评论暴露托管作业状态，#67 使深度计划建议感知缓存，#68 从评估器/RAG 语料库发布托管升级就绪度，#69 针对该语料库对缓存的托管作业输出进行评分，#70 发出排名检索候选项加模型提示种子，#71 发出门控的 `hosted-promotion-judge.v1` 契约而不进行实时模型调用，#72 在托管证据和严格 JSON/引用门控后添加选择加入实时模型裁判执行，#73 在计费就绪中添加了默认失败的本地支付 `announcementGate`，#74 为操作员验证添加了 `npm run billing:announcement-gate`，#75 为实时 Marketplace 回读加固了计费公告门控，#76 将 AgentShield 车队摘要证据路由到托管安全发现中，#77 向托管发现输出添加源证据路径，#78 将 AgentShield 车队目标路径链接到托管工具所有者发现，`8658951` 将 AgentShield 策略升级 Action 输出路由到托管安全审查和升级就绪度中，`16c537f` 在托管安全评论/检查中渲染策略升级状态/包/计数/摘要值，`05d4e82` 渲染托管升级裁判请求指纹加允许引用审计追踪，`91a441b` 为必需的读取输入添加计费公告预检输出，`eb69412` 记录初始生产回读状态，`95d0bec` 添加聚合 `billing:kv-readback` 证据，`2859678` 在计费就绪中要求 Marketplace webhook 出处，`42653f9` 添加带有实时聚合生产计数的 Wrangler OAuth 回读，`632e059` 添加经过清理的目标账户计费回读，用于精确的 Marketplace 测试账户，ECC-Tools #89 添加选定就绪目标 KV 回读，ECC-Tools #90 添加无需原始登录输入的选定目标官方公告门控，ECC-Tools #91 为被忽略的本地计费凭据添加 `--env-file` 支持而不打印秘密或登录名 | 获取或轮换本地/内部 `INTERNAL_API_SECRET` 承载令牌路径，通过导出 env 或被忽略的 `--env-file`，然后运行实时选定目标计费公告门控 |
| Linear 进度 | Linear 项目状态更新、`docs/architecture/progress-sync-contract.md`、生成的 `operator:dashboard` 输出和此镜像 | 具有队列/证据/缺失门控的状态更新 | 每次重要合并批次 |

项目状态更新应始终包含：

1. 当前公共 PR 和议题计数。
2. 自上次更新以来已合并的证据。
3. 被推迟或阻塞的项及其原因。
4. 下一两个实现切片。
5. 任何仍未得到证据支持的发布或发布门控。
