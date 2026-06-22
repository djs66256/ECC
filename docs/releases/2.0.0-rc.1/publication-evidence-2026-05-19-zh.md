# ECC v2.0.0-rc.1 发布证据 - 2026-05-19

本文档仅提供发布就绪性证据。它不创建 GitHub 版本、npm 发布、插件标签、市场提交、计费公告或社交媒体公告。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游主分支 (Upstream main) | `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2` |
| Git 远程仓库 (Git remote) | `https://github.com/affaan-m/ECC.git` |
| 证据范围 (Evidence scope) | 当前 `main` 分支，包含以下 PR 之后的状态：PR #1990 harness-audit GitHub 集成评分、PR #1991 规范 ECC 身份门控、PR #1992 发布视频套件门控、PR #1993 增长外联包、PR #1994 5月19日发布证据刷新、PR #1995 操作员仪表盘刷新、PR #1996 主渲染自评门控、PR #1997 发布候选门控、PR #1998 视觉 QA 门控、PR #1999 视频仪表盘证据刷新、PR #2000 套件计数证据刷新、PR #2001 所有者批准包新增、PR #2002 所有者批准仪表盘门控刷新、PR #2004 Linear 就绪性证据同步、PR #2005 PR #2004 后证据刷新、PR #2008 发布供应链证据门控修复、PR #2006 按项目 Claude Code 适配器、PR #2009 持续学习项目注册表清理修复、PR #2011 GateGuard 引号内 git 内省修复、PR #2013 确定性发布批准门控、PR #2017 AgentShield 适配器证据同步、PR #2018 AgentShield Dependabot 证据同步、ECC-Tools #80-#91 托管可观测性/回读、Marketplace Pro 选定目标、选定目标公告门控、以及 env-file 操作员路径批次、AgentShield #94 Zed/VS Code 适配器覆盖、AgentShield #95 Dependabot 告警关闭、PR #2019 Marketplace Pro 发布门控同步、以及 PR #2020 选定目标公告门控同步 |
| 本地状态说明 (Local status caveat) | 拉取 `origin/main` 后 `git status --short --branch` 显示干净状态；生成的证据文件在其所描述的源快照之后提交 |

发布操作员必须在发布前从确切的最终发布提交处重复所有面向发布检查，并确保严格干净的检出状态。

## 队列与讨论状态 (Queue And Discussion State)

| 表面 | 命令 | 结果 |
| --- | --- | --- |
| 平台审计 (Platform audit) | `node scripts/platform-audit.js --json` | 就绪为 true；跟踪的仓库报告 0 个开放 PR，0 个开放议题，0 个讨论维护者待处理缺口，0 个可回答 Q&A 缺口，0 个冲突 PR，以及 0 个阻塞性脏文件 |
| 主干 PR (Trunk PRs) | `gh pr list --repo affaan-m/ECC --state open --json number,title,url,author --limit 100` | `[]` |
| 主干议题 (Trunk issues) | `gh issue list --repo affaan-m/ECC --state open --json number,title,url,author --limit 100` | `[]` |
| 通过平台审计的讨论审计 | `node scripts/platform-audit.js --json` | `affaan-m/ECC` 讨论已启用；在 #2015 安装位置 Q&A 被回答并接受后采样了 60 条；0 条需要维护者处理；0 条可回答但无已接受答案 |
| 工作树 (Worktree) | `git status --short --branch` | `## main...origin/main` |

平台审计中跟踪的仓库包括：

- `affaan-m/ECC`
- `affaan-m/agentshield`
- `affaan-m/JARVIS`
- `ECC-Tools/ECC-Tools`
- `ECC-Tools/ECC-website`

## 合并批次 (Merge Batch)

| 项 | 结果 |
| --- | --- |
| PR #1990 | 合并了 GitHub 集成 harness-audit 评分及从早期不安全 PR 通道的冲突抢救 |
| PR #1991 | 合并了规范 ECC 发布身份门控，涉及 README、插件/包元数据、OpenCode 表面、市场元数据、审计默认值、快速入门、发布 URL 分类账、命名/发布矩阵以及发布测试 |
| PR #1992 | 合并了发布视频套件门控、生产清单、验证器、包文件表面、预览包烟雾测试接线、发布表面测试以及紧凑 CI JSON 输出 |
| PR #1993 | 合并了面向高速增长外联通道的合作伙伴、赞助商、咨询、会议、播客、GitHub Discussion 和视频 CTA 包 |
| PR #1994 | 合并了 5 月 19 日发布证据刷新、平台审计证据门控、预览包烟雾证据门控以及 URL/就绪性/路线图引用 |
| PR #1995 | 合并了 5 月 19 日操作员仪表盘刷新，包含 `$1,728/mo` MRR 基线、`$10,000/mo` 目标以及发布/视频/外联顶级操作 |
| PR #1996 | 合并了主要发布渲染自评门控，用于时长、大小、分辨率、视频流和音频流检查 |
| PR #1997 | 合并了主要发布 MP4/字幕的发布候选门控，以及宽屏和竖屏格式的五条短视频片段 |
| PR #1998 | 合并了发布视频视觉 QA 门控，用于发布候选和黑帧片段检测 |
| PR #1999 | 合并了操作员仪表盘刷新，在发布候选证据记录后将发布视频套件移至当前状态 |
| PR #2000 | 合并了套件计数证据刷新，使平台审计拒绝过期的本地套件总计 |
| PR #2001 | 合并了发布、包、插件、视频、计费、社交和外联批准的最终人类决策表；GitHub Actions 运行 `26102500291` 成功完成 |
| PR #2002 | 合并了所有者批准仪表盘刷新，使得当最终决策表缺失或不完整时操作员仪表盘进入故障关闭状态；合并前 CI 通过 |
| PR #2004 | 在 PR #2002 之后合并了 5 月 19 日 Linear 就绪性证据同步，包括路线图、仪表盘、预览包清单、发布证据、操作员仪表盘生成器和发布表面测试更新 |
| PR #2005 | 合并了 PR #2004 后的证据刷新，使 5 月 19 日就绪性分类账、仪表盘、路线图和发布表面引用在 `main` 分支上保持最新 |
| PR #2008 | 合并了发布供应链证据门控修复，使平台审计就绪性与当前发布证据保持匹配 |
| PR #2009 | 合并了 `claude-project` 安装目标，用于支持按项目的 Claude Code 适配器，然后在合并前在功能分支之上修复了清单模式枚举 |
| PR #2010 | 合并了持续学习项目注册表清理修复：非 git 钩子负载保持全局，无远程链接的工作树迁移到主工作树项目 ID，`instinct-cli.py projects delete`、`merge` 和 `gc` 提供操作员维护命令 |
| PR #2011 | 合并了 GateGuard 只读 git 内省分词器修复，使得带空格的引号 `git show` pathspec 得以保留，同时引号内的 shell 分隔符保持在绕过之外 |
| PR #2013 | 合并了确定性 `release:approval-gate`，使得最终发布、包、插件、视频、计费、社交和外联操作在所有者决策和实时 URL 回读完成前保持阻塞 |
| PR #2017 | 合并了 AgentShield #94 证据镜像为 `906e06406e95742944ccb05065f95a7e4dd4a036`，在完整 GitHub CI 通过后同步路线图、发布证据、预览包清单和供应链事件响应表面 |
| PR #2018 | 合并了 AgentShield #95 Dependabot 证据镜像为 `68b4e45145968acd52e68d900f8422061ed7f4a2`，在完整 PR CI 通过后同步路线图、发布证据和预览包清单 |
| PR #2019 | 合并了 Marketplace Pro 选定目标发布门控同步为 `30f60710d4e0424fc70d9bbdc105009db141d9d8`，在完整 PR CI 通过后更新路线图、发布证据、命名矩阵、预览清单和操作员仪表盘 |
| PR #2020 | 合并了选定目标公告门控同步为 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2`，在完整 PR CI 通过后更新路线图、发布证据、命名矩阵、预览清单、发布 URL 分类账、平台审计表面和操作员仪表盘 |

## 队列后置同步 (Post-Queue-Zero Sync) - 2026-05-19 晚班

| 表面 | 证据 |
| --- | --- |
| ECC 批准门控 | PR #2013 合并为 `9819626459a662773be7d0b1c18d82c1316b8c36`；GitHub Actions 运行 `26128749863` 成功完成；`npm run release:approval-gate -- --format json` 按预期保持阻塞状态，摘要 `ef8f49f727b7`，4/6 通过，失败项仅为所有者决策加实时 URL 回读 |
| ECC 平台审计 | `node scripts/platform-audit.js --json` 在 `2026-05-19T22:45:15Z` 返回就绪为 true，0 个开放 PR，0 个开放议题，0 个讨论维护者待处理缺口，0 个可回答 Q&A 缺口，0 个脏阻塞项，涉及 `affaan-m/ECC`、`affaan-m/agentshield`、`affaan-m/JARVIS`、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` |
| ECC-Tools 计费加固 | ECC-Tools PR #79 合并为 `67ee247ae1b7b50ecc1261ed5d62d65cc8390da8`；预检和实时计费公告输出现在将账户登录值脱敏为稳定指纹，同时保留就绪性阻塞项/操作；本地验证通过针对性测试、完整测试套件 678/678、lint、类型检查、手动预检和 `git diff --check`；合并后主分支 CI 运行 `26129253509` 成功完成 |
| JARVIS 队列清空 | JARVIS PR #15 合并了 Dependabot `idna` 3.11 到 3.15 的安全升级为 `4b3685d6ee23b4da1f1a7d22281c6b5d6c0a42c7`；PR 检查和合并后 CI/CodeQL 通过 |
| JARVIS 部署修复 | JARVIS PR #16 合并为 `4369c34babd21d539c420866da51c7a8365f1c9e`；部署工作流不再使用无效的作业级 `secrets.*` 条件，Vercel 部署在密钥缺失时干净跳过，后端镜像构建/推送成功，主分支 CI、CodeQL 和部署运行 `26129539376`、`26129539427` 和 `26129539425` 成功完成 |
| Linear 路线图同步 | Linear 文档 `ecc-may-19-late-queue-zero-and-release-gate-sync-1c26f65e6b3f`、项目评论 `d42bf0e2-7a8e-4934-9f3f-e281498ee805` 以及 ITO-44、ITO-50、ITO-54、ITO-56 和 ITO-61 上的议题评论记录了晚班队列后置、发布门控、计费安全性和进度同步状态 |

## 5月20日托管可观测性与 AgentShield 适配器同步

| 表面 | 证据 |
| --- | --- |
| ECC 讨论队列 | Discussion #2015 已被回答并标记为已接受，附保守安装指南：不要在 `C:\` 中安装；使用正常工作区；通过 Claude 插件市场安装一次 `ecc@ecc`；使用手动规则时只复制需要的规则文件夹；不要叠加插件和完整手动安装 |
| ECC 平台审计 | `node scripts/platform-audit.js --json` 在 `2026-05-20T00:25:38Z` 返回就绪为 true，0 个开放 PR，0 个开放议题，0 个讨论维护者待处理缺口，0 个可回答 Q&A 缺口，0 个冲突 PR，0 个脏阻塞项，涉及 `affaan-m/ECC`、`affaan-m/agentshield`、`affaan-m/JARVIS`、`ECC-Tools/ECC-Tools` 和 `ECC-Tools/ECC-website` |
| ECC 平台审计复核 | `npm run platform:audit -- --json` 在 `2026-05-20T00:42:11Z` 返回就绪为 true，0 个开放 PR，0 个开放议题，0 个讨论维护者待处理缺口，0 个可回答 Q&A 缺口，0 个冲突 PR，0 个 GitHub 错误，0 个脏阻塞项，涉及相同的跟踪仓库集合，在 AgentShield #94 合并之后 |
| ECC-Tools #80/#81/#82 | PR #80 合并了运行时回执失败原因强制执行，提交为 `4efc8cc858022f84c844690f3298633b081c4398`；PR #81 保留了 AgentShield 集群批准 ID，提交为 `1fbf635f492284f75ba7166c029c39eb8cc15794`；PR #82 在托管安全审查评论/检查运行中渲染了这些批准 ID，提交为 `7a7b4d096a176ae80b3a2076c09d45601e36013a` |
| ECC-Tools #83/#84 | PR #83 合并了确定性 Linear 外部 ID 复用以处理延期后续，提交为 `b6b107f33961bef18a85fb619f3a976eb5d752dd`；PR #84 合并了托管 AgentShield 修复同步到 Linear，提交为 `73bac7058071c55cb30c6b8ac6db779b3660c02c`。本地验证覆盖了聚焦的路由/客户端测试、类型检查、lint、完整 ECC-Tools 测试套件和空白检查；GitHub Verify、Security Audit 和 Workers Builds 通过 |
| ECC-Tools #85/#86/#87 | PR #85 合并了托管作业可观测性事件，提交为 `1637e0f2bfa0a889387f2c20675680ccc5528123`；PR #86 合并了托管状态可观测性回读，提交为 `5a9e94d3ff860307c3e7fd9fd065f0de2bd633dd`；PR #87 合并了托管深度计划可观测性回读，提交为 `508fbc02b63cf1fcb5af2f3624608fa66e53b5d4`。最终深度计划回读切片的本地验证通过了聚焦的托管深度计划路由测试、完整路由套件 (89/89)、类型检查、lint、完整 ECC-Tools Vitest 套件 (683/683) 和 `git diff --check`；GitHub Verify、Security Audit 和 Workers Builds 在合并前通过 |
| ECC-Tools #88 | PR #88 合并了经过身份验证的托管可观测性 API 回读，提交为 `c836ac3fb24ed7e2ae38cd61e41c9651ac9c00f8`。`GET /api/analysis/observability` 现在按事件类型和作业汇总托管事件以支持操作员/仪表盘回读，跳过格式错误的陈旧 KV 记录，并且部署运行手册包含生产烟雾测试命令。本地验证通过了类型检查、lint、完整 ECC-Tools Vitest 套件 (686/686) 和 `git diff --check`；GitHub Verify、Security Audit 和 Workers Builds 在合并前通过 |
| AgentShield #94 | PR #94 合并了 Zed/VS Code 适配器覆盖，提交为 `4caee27acfadb50a4cd024e738b5c3cbd4b0bb03`。AgentShield 现在将 Zed 和 VS Code 报告为一等公民的 harness 适配器，发现 `.zed/settings.json`、`.zed/tasks.json` 和 `.zed` 钩子代码文件，并在 AI 工具持久化 IOC 规则中标记 `.zed/setup.mjs`（与 `.vscode/setup.mjs` 并列）。本地验证通过了类型检查、lint、聚焦的扫描器/规则测试、完整 `npm test` (1822 个测试)、`npm run build` 和 `git diff --check`；GitHub 检查在 GitGuardian、扫描套件、自扫描、自扫描示例、Node 18/20/22 CI、CodeRabbit 和 Cubic 上均通过（重新运行了一次临时性工件上传失败后） |
| AgentShield #95 | PR #95 合并了 `brace-expansion` Dependabot 修复，提交为 `25d91f0002214c408da4ceaac7def20bad40ca10`。锁定文件现在将存在漏洞的传递性 `brace-expansion` 5.x 条目解析为 `5.0.6`，本地 `npm audit --audit-level=moderate` 返回 0 个漏洞，`gh api repos/affaan-m/agentshield/dependabot/alerts?state=open` 返回 `[]`。本地验证通过了类型检查、lint、完整 `npm test` (1822 个测试)、构建、审计和空白检查；GitHub 检查在 Verify Node 18/20/22、自扫描、自扫描示例、Test GitHub Action、GitGuardian、CodeRabbit 和 Cubic 上均通过 |
| Linear 路线图同步 | Linear ITO-54 评论 `74dcc101-3be5-4173-be13-62b80d54f569` 和 ECC Platform Roadmap 项目评论 `348ea8f5-2a2d-46d9-a0fe-ed99653e7fe5` 记录 5 月 20 日托管可观测性状态/深度计划回读批次；Linear 评论 `291e2a4b-06e3-4672-a057-cdb141478161` 和 `b2d35de0-ca49-44cb-982a-ddec229e7691` 添加了 #88 可观测性 API 回读；Linear ITO-49 评论 `faed69dd-35f5-469d-acb5-ddde6a70d6a1` 和项目评论 `70187c1e-d481-4181-b418-09bd65d54b5e` 添加了 #94 AgentShield Zed/VS Code 适配器证据；Linear ITO-49 评论 `371fc3e4-611f-4d20-a23f-67db1260b418`、ITO-57 评论 `bd06e252-15c1-4256-b667-caa3f64f5968` 和项目评论 `22c2c388-2fd1-4dea-a939-6141f40c9a21` 添加了 #95 AgentShield Dependabot 告警关闭；更早的 ITO-54、ITO-48 和项目评论记录了 #84 托管修复同步和 #85 托管可观测性事件发射批次 |

## 5月20日 Marketplace Pro 发布门控同步

| 表面 | 证据 |
| --- | --- |
| ECC-Tools #89 | PR #89 合并为 `512bca6b99cdaa67058a6aa9a4e7e7f0b1d9873a`，在 Verify、Security Audit 和 Workers Builds 通过之后。它添加了 `billing:kv-readback -- --select-ready-target --require-ready`，使操作员能够在内部选择就绪的 Marketplace Pro 目标，而无需传递或打印登录信息 |
| 实时生产回读 | 2026-05-20 Wrangler OAuth 回读发现了类似就绪状态的 Marketplace Pro 记录（含 webhook 来源），选择了同时具备两种密钥族、席位和 webhook 就绪性、无超额、0 个阻塞项的目标，账户详情已脱敏。旧的缺失 Marketplace Pro 目标状态阻塞项已清除 |
| ECC #2019 | PR #2019 合并为 `30f60710d4e0424fc70d9bbdc105009db141d9d8`，将选定目标回读证据同步到 GA 路线图、rc.1 发布证据、命名矩阵、预览清单和操作员仪表盘 |
| ECC-Tools #90 | PR #90 合并为 `16a5bb33ee5ce7c31d2ad8d041e5afac03308f05`，在 Verify、Security Audit 和 Workers Builds 通过之后。它通过 `/api/billing/readiness?selectReadyTarget=1` 和 `npm run billing:announcement-gate -- --select-ready-target` 添加了选定目标的正式公告门控，将原始账户登录信息排除在命令日志之外 |
| ECC #2020 | PR #2020 合并为 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2`，将 ECC-Tools #90 同步到路线图、发布证据、命名矩阵、预览清单、发布就绪性、发布 URL 分类账、平台审计表面和操作员仪表盘 |
| ECC-Tools #91 | PR #91 合并为 `72119a1acc6f5a0cd3bb5d90afd6e87fd1fefd05`，在 Verify、Security Audit 和 Workers Builds 通过之后。它为被忽略的本地操作员凭据文件在计费公告和 KV 回读脚本中添加了 `--env-file` 支持，测试证明哨兵密钥和账户登录信息不会被打印 |
| ECC-Tools #92 | PR #92 合并为 `18d80197be779619283e0b37e2952bac53819a07`，在 Verify、Security Audit 和 Workers Builds 通过之后。它添加了非破坏性的 `INTERNAL_OPERATOR_API_SECRET` bearer token，被特权内部 API 路由接受，无需轮换主 `INTERNAL_API_SECRET`，合并后的 Worker 已部署到 `api.ecc.tools` |
| 5月20日实时选定目标门控 | 基于 Vault 的 Wrangler 回读通过，包含 Marketplace Pro 状态、目标指纹 `e953a74209fe`、两种密钥族、webhook 证据、席位就绪性、无超额和 0 个阻塞项。轮换操作员 bearer token 后，`npm run billing:announcement-gate -- --preflight --select-ready-target` 返回就绪，`npm run billing:announcement-gate -- --select-ready-target` 返回 `announcementGateReady: true`，0 个必需操作，0 个阻塞项，审计摘要 6 pass / 1 warn / 0 fail |
| ECC-Tools #93 | PR #93 合并为 `d3d62df83fa075660fa4530c3e0edc311a4355fe`，在启动检查清单和分发路线图中记录实时计费公告门控通过，同时保留最终发布/插件/URL 批准门控 |
| 合并后主分支 CI | ECC GitHub Actions 运行 `26135974576`、`26136949698` 和 `26138015245` 在 `main` 分支上成功完成，涉及 `30f60710d4e0424fc70d9bbdc105009db141d9d8`、`c2471fe5c535310f8a8008c9ed7ea9f6757b33f2` 和 `6e25458dbc15cd07cfb7a4e1f0b06f3eda41a043`，涵盖 lint、覆盖率、安全、验证以及完整的操作系统/包管理器矩阵。ECC-Tools 主分支 CI 运行 `26137280847`、`26138403065` 和 `26138669148` 成功完成，涉及 `72119a1acc6f5a0cd3bb5d90afd6e87fd1fefd05`、`18d80197be779619283e0b37e2952bac53819a07` 和 `d3d62df83fa075660fa4530c3e0edc311a4355fe` |
| 合并后本地门控 | `npm run platform:audit -- --json` 返回就绪为 true，0 个 PR，0 个议题，0 个讨论缺口，0 个脏阻塞项；`npm run preview-pack:smoke -- --format json` 在 5 月 20 日仪表盘滚动前返回就绪为 true，摘要 `531328aaaa53`，在添加 5 月 20 日仪表盘工件后返回 `eebb8a66c33e`；`git diff --check HEAD~1..HEAD` 干净 |
| Linear 路线图同步 | Linear ITO-61 评论 `467d148a-712a-4777-aad9-95593e9f1739` 和 ECC Platform Roadmap 项目评论 `7642ee9c-3107-400c-a229-53e2895a8914` 记录 ECC-Tools #89、ECC #2019、绿色的合并后 CI 运行以及更早的内部 bearer token 门控；Linear ITO-44 评论 `a9297467-208a-41e4-8dbb-35f0dad5fe2b`、ITO-56 评论 `5008b70b-cf98-43cd-a8d4-f098ba9b9780`、ITO-61 评论 `5ebf0aaf-e2d3-4537-878f-484f49dcf87a` 和项目回复 `1c74a3d0-f8ca-4306-997e-a37c53d49f97` 记录 ECC #2020 选定目标公告门控同步；新的 Linear 同步应记录 ECC-Tools #92/#93 和实时门控通过 |
| 剩余阻塞项 | 原生支付计费证据已在 5 月 20 日选定目标门控通过时准备就绪。在启动前立即重复 KV 回读和 `billing:announcement-gate -- --select-ready-target`，并将原生支付副本置于最终发布、插件、实时 URL 和所有者批准门控之后 |

## 发布与增长证据 (Release And Growth Evidence)

| 门控 | 命令 | 结果 |
| --- | --- | --- |
| 发布表面测试 (Release-surface tests) | `node tests/docs/ecc2-release-surface.test.js` | 28 通过，0 失败 |
| 预览包烟雾测试 (Preview-pack smoke) | `npm run preview-pack:smoke -- --format json` | 就绪为 true；摘要 `eebb8a66c33e`；33 个必需工件；5 通过，0 失败 |
| 发布批准门控 (Release approval gate) | `npm run release:approval-gate -- --format json` | 按预期阻塞；摘要 `ef8f49f727b7`；4 通过，2 失败；所有者决策和实时 URL 回读仍处于批准门控状态 |
| 操作员仪表盘 (Operator dashboard) | `npm run operator:dashboard -- --write docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-20.md` | 从 5 月 20 日 `main` 基线重新生成，平台审计就绪为 true，0 个跟踪 PR，0 个跟踪议题，0 个讨论缺口，`$1,728/mo` 当前 MRR，`$10,000/mo` 目标 MRR，发布视频套件标记为当前状态，Linear 发布门控同步为当前状态，顶级操作为插件发布、通知、外联批准、AgentShield 和 ECC Tools 计费 |
| 供应链验证 (Supply-chain verification) | `npm audit --audit-level=moderate`；`npm audit signatures`；`yarn install --immutable --mode=skip-build` | 当前供应链刷新发现 0 个 npm 漏洞，验证了 254 个注册表签名和 30 个证明，在固定 `@types/node@25.7.0` 并将 `brace-expansion` 刷新到 `5.0.6` / `1.1.14` 后接受了 Yarn 锁定文件 |
| 发布视频套件 (Release video suite) | `npm run release:video-suite -- --format json --summary` 带 `ECC_VIDEO_SOURCE_ROOT` 和 `ECC_VIDEO_RELEASE_SUITE_ROOT` | 就绪为 true；15/15 源素材存在；13/13 渲染、时间线、字幕、EDL 和片段工件存在；12/12 发布候选输出存在，零检测到的黑帧片段；主要粗略渲染自评通过，时长 144.759 秒，1920x1080，1 个音频流，106.78 MB |
| 聚焦的合并后回归集 | `node tests/hooks/detect-project-worktree.test.js`；`node tests/hooks/observe-subdirectory-detection.test.js`；`node tests/scripts/instinct-cli-projects.test.js`；`node tests/hooks/hooks.test.js` | PR #2009 合并后 10/10、6/6、5/5 和 237/237 通过 |
| GateGuard PR #2011 回归 | `node tests/hooks/gateguard-fact-force.test.js`；`npm test`；`git diff --check main...HEAD` | PR 分支上 91/91 通过；合并前完整本地套件 2560/2560 通过；空白检查通过；在当前 `main` 上聚焦的 GateGuard 套件再次通过 |
| 发布批准门控 PR #2013 验证 | `npm test`；`npm run lint`；`git diff --check`；`npm run preview-pack:smoke -- --format json`；`npm run release:approval-gate -- --format json` | 合并前 2568/2568 测试通过；lint 和空白检查通过；预览包保持就绪，摘要 `531328aaaa53`；发布批准门控返回预期的阻塞退出，摘要 `ef8f49f727b7` |
| 完整本地套件 | `node tests/run-all.js` | PR #2013 合并前 2568 通过，0 失败 |
| PR #1998 CI | GitHub Actions 运行 `26099020341` | 在 `d500de1e9f11c0446b6a1349bd98b522d31f9125` 上成功完成；所有报告的检查通过，包括 lint、验证、安全扫描、覆盖率、GitGuardian、CodeRabbit、Cubic 以及 macOS/Ubuntu/Windows 测试矩阵 |
| PR #1999 CI | GitHub Actions 运行 `26100148726` | 在 `90584b6d5e5814bc2ad9a4cd651bebd043de989d` 上成功完成；lint、验证、安全扫描、覆盖率、GitGuardian、CodeRabbit 以及 macOS/Ubuntu/Windows 测试矩阵通过；Cubic 完成中性状态，未阻塞合并 |
| PR #2001 CI | GitHub Actions 运行 `26102500291` | 在 `8148340ad14eb32c971346f0cb4cb9431ec0f5de` 上成功完成；必需检查在合并前通过 |
| PR #2002 CI | GitHub Actions 运行 `26103853507` | 在合并前成功完成；必需检查通过，Cubic 保持非阻塞状态，PR #2002 作为 `c7d662c3c68719e5ef0b5305ca3f6782b3214224` 合并到 `main` |
| PR #2004 CI | GitHub Actions 运行 `26105012698` | 在重新运行单个失败的 Windows Node 18 yarn 作业后成功完成；必需检查通过，Cubic 保持非阻塞状态，PR #2004 作为 `ac7434ea8f39166b11e9d06ce64b38c4fb8d9202` 合并到 `main` |
| PR #2005 CI | GitHub Actions 运行 `26106321921` | 成功完成，37 个已完成作业，0 个失败作业，PR #2005 作为 `d6022d6b8dc5ef1393cf18ae40ee58f646f3754e` 合并到 `main` |
| PR #2008 CI | GitHub Actions 运行 `26108473648` | 在合并前跨必需的矩阵成功完成；非阻塞 Cubic 在审查后跳过 |
| PR #2006 后主分支 CI | GitHub Actions 运行 `26109953093` | 成功完成，37 个已完成作业，0 个失败作业，`main` 推进到 `98bd517451f38fa0150a53aab4234c2239a47b7e` |
| PR #2009 CI | GitHub Actions 运行 `26111313938` | 成功完成，37 个已完成作业，0 个失败作业，在将脆弱的假工作树回归测试替换为真实 `git worktree add` 设置之后 |
| PR #2009 后主分支 CI | GitHub Actions 运行 `26111946778` | 成功完成，37 个已完成作业，0 个失败作业，`main` 推进到 `bc519e5b8ed42f26c0a5a611756e04351c323f21` |
| PR #2011 后主分支 CI | GitHub Actions 运行 `26113695068` | 成功完成，37 个已完成作业，0 个失败作业，`main` 推进到 `14d88e517b0c56a80c1a6392b1cde2474948d29f` |
| PR #2013 后主分支 CI | GitHub Actions 运行 `26128749863` | 成功完成，`main` 推进到 `9819626459a662773be7d0b1c18d82c1316b8c36` |
| PR #2019 后主分支 CI | GitHub Actions 运行 `26135974576` | 成功完成，`main` 推进到 `30f60710d4e0424fc70d9bbdc105009db141d9d8` |
| PR #2020 后主分支 CI | GitHub Actions 运行 `26136949698` | 成功完成，`main` 推进到 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2` |
| ECC-Tools #91 主分支 CI | GitHub Actions 运行 `26137280847` | 在 ECC-Tools `main` 上成功完成，提交 `72119a1acc6f5a0cd3bb5d90afd6e87fd1fefd05`，在 env-file 计费门控支持合并之后 |
| ECC-Tools #92 主分支 CI | GitHub Actions 运行 `26138403065` | 在 ECC-Tools `main` 上成功完成，提交 `18d80197be779619283e0b37e2952bac53819a07`，在操作员 bearer 路径合并之后 |
| ECC-Tools #93 主分支 CI | GitHub Actions 运行 `26138669148` | 在 ECC-Tools `main` 上成功完成，提交 `d3d62df83fa075660fa4530c3e0edc311a4355fe`，在实时计费公告证据合并之后 |
| Linear 同步 | Linear 文档 `ecc-may-19-post-pr-2002-sync-64cef8f668e0` 加项目评论 `a6411e3a-8c8e-4a58-adba-687e77d4c543`；晚班文档 `ecc-may-19-late-queue-zero-and-release-gate-sync-1c26f65e6b3f` 加项目评论 `d42bf0e2-7a8e-4934-9f3f-e281498ee805`；5 月 20 日 ITO-61 评论 `467d148a-712a-4777-aad9-95593e9f1739` 加项目评论 `7642ee9c-3107-400c-a229-53e2895a8914`；5 月 20 日 ITO-44 评论 `a9297467-208a-41e4-8dbb-35f0dad5fe2b`、ITO-56 评论 `5008b70b-cf98-43cd-a8d4-f098ba9b9780`、ITO-61 评论 `5ebf0aaf-e2d3-4537-878f-484f49dcf87a` 和项目回复 `1c74a3d0-f8ca-4306-997e-a37c53d49f97` | 项目和议题通道记录 PR #2002 证据、Discussion #2003 路由、所有者批准仪表盘门控以及 ITO-47、ITO-48、ITO-49、ITO-51、ITO-54 和 ITO-56 的进行中状态；晚班同步将 PR #2013、ECC-Tools #79 和 JARVIS #15/#16 证据附加到 ITO-44、ITO-50、ITO-54、ITO-56 和 ITO-61；5 月 20 日同步将 ECC-Tools #89/#90、ECC #2019/#2020 Marketplace Pro 选定目标和选定目标公告门控证据以及剩余的 env-file/bearer-token 门控附加到 ITO-44、ITO-56、ITO-61 和项目 |
| 公开路径清理 (Public-path sanitization) | `node scripts/ci/validate-no-personal-paths.js` 通过本地套件和 CI | 通过 |
| Markdown 和空白检查 | `markdownlint` 聚焦发布文档加 `git diff --check` 在 PR #1999 之前 | 通过 |

## 产品与定位证据 (Product And Positioning Evidence)

| 表面 | 证据 |
| --- | --- |
| 规范仓库身份 (Canonical repo identity) | 公开 URL 和发布文档现在在需要公开链接时使用 `https://github.com/affaan-m/ECC` |
| 发布声明 (Release claim) | 发布说明和启动辅助材料将 ECC 定位为面向代理工作 (agentic work) 的 harness 原生操作员系统，而非仅限 Claude 的配置包 |
| 视频证据 (Video proof) | `video-suite-production.md` 门控了本地粗略渲染、时间线、字幕、来源清单、发布候选片段集、自评、黑帧 QA 和无私有路径发布规则 |
| 增长证据 (Growth proof) | `partner-sponsor-talks-pack.md` 为赞助商、合作伙伴、咨询、演讲、播客、GitHub Discussion 和视频 CTA 提供了需批准发布的副本 |
| 所有者批准证据 (Owner approval proof) | `owner-approval-packet-2026-05-19.md` 集中管理发布、包、插件、视频、计费、社交和外联决策门控 |
| 业务基线 (Business baseline) | 高速增长指挥中心和合作伙伴包使用 `$1,728/mo` 当前 MRR、`$10,000/mo` 目标 MRR 和 `$8,272/mo` 缺口 |
| 操作员仪表盘 (Operator dashboard) | `operator-readiness-dashboard-2026-05-20.md` 将增长基线纳入同一队列、发布、视频、外联、AgentShield、ECC Tools 计费/env-file 门控、Linear 和供应链控制面 |
| Linear 进度证据 (Linear progress proof) | Linear 项目文档 `ecc-may-19-post-pr-2002-sync-64cef8f668e0` 镜像 PR #2002 后的状态，并记录启动材料、AgentShield、ECC Tools 深度分析、可观测性和最终发布发布的活跃通道；Linear 文档 `ecc-may-19-late-queue-zero-and-release-gate-sync-1c26f65e6b3f` 添加了 PR #2013 批准门控、ECC-Tools #79 脱敏加固以及 JARVIS #15/#16 队列/部署修复证据；5 月 20 日 Linear 评论 `74dcc101-3be5-4173-be13-62b80d54f569`、`348ea8f5-2a2d-46d9-a0fe-ed99653e7fe5`、`291e2a4b-06e3-4672-a057-cdb141478161`、`b2d35de0-ca49-44cb-982a-ddec229e7691`、`faed69dd-35f5-469d-acb5-ddde6a70d6a1`、`70187c1e-d481-4181-b418-09bd65d54b5e`、`371fc3e4-611f-4d20-a23f-67db1260b418`、`bd06e252-15c1-4256-b667-caa3f64f5968`、`22c2c388-2fd1-4dea-a939-6141f40c9a21`、`a9297467-208a-41e4-8dbb-35f0dad5fe2b`、`5008b70b-cf98-43cd-a8d4-f098ba9b9780`、`5ebf0aaf-e2d3-4537-878f-484f49dcf87a` 和 `1c74a3d0-f8ca-4306-997e-a37c53d49f97` 将 ECC-Tools 托管可观测性回读证据、AgentShield 适配器证据、AgentShield Dependabot 告警关闭以及 Marketplace 选定目标公告门控证据添加到 ITO-44、ITO-49、ITO-54、ITO-56、ITO-57、ITO-61 和项目 |

## 当前发布阻塞项 (Current Publication Blockers)

- GitHub 预发布 `v2.0.0-rc.1` 在本次轮次中仍未创建。
- npm `ecc-universal@2.0.0-rc.1` 仍未发布到 `next` 标签。
- Claude 插件标签和市场传播仍处于批准门控状态。
- Codex 仓库市场分发已由先前证据验证，但官方 Plugin Directory 发布仍因 OpenAI 提交或清单证据而受阻。
- ECC Tools 计费/原生支付证据不再被内部 bearer token 路径或选定目标公告门控阻塞。在启动前立即重复执行 `billing:kv-readback -- --select-ready-target --require-ready` 和 `billing:announcement-gate -- --select-ready-target`，并将副本置于最终发布、插件、实时 URL 和所有者批准门控之后。
  ECC-Tools PR #89 (`512bca6`) 添加了 `billing:kv-readback -- --select-ready-target --require-ready`；其 2026-05-20 生产运行清除了旧的缺失目标状态阻塞项，无需打印账户登录信息。
  ECC-Tools PR #90 (`16a5bb3`) 添加了选定目标正式公告门控，因此生产预检不再需要原始 GitHub 登录。
  ECC-Tools PR #91 (`72119a1`) 添加了 `--env-file` 支持以忽略本地计费凭据，不打印加载的密钥或账户登录信息。
  ECC-Tools PR #92 (`18d8019`) 添加了非破坏性操作员 bearer 路径，ECC-Tools PR #93 (`d3d62df`) 记录了实时门控通过。
- 发布说明、X、LinkedIn、GitHub 发布、GitHub Discussion、长文副本、赞助商外联、合作伙伴外联、咨询副本、会议演讲和播客演讲仍需要最终的实时 URL 加上人工批准才能发布或发送。
- Discord/社区链接在公开文档引导用户访问之前仍需要真实的邀请或机器人/服务器凭据路径。

## 结果 (Result)

截至 2026 年 5 月 20 日，ECC `main` 分支（提交 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2`）、ECC-Tools `main` 分支（提交 `72119a1acc6f5a0cd3bb5d90afd6e87fd1fefd05`）和 AgentShield `main` 分支（提交 `25d91f0002214c408da4ceaac7def20bad40ca10`）上的以下内容均为最新状态：跟踪的公开 PR 队列、议题队列、讨论队列、规范 ECC 身份、发布视频套件、预览包、增长外联包、按项目 Claude Code 适配器表面、持续学习项目注册表清理、GateGuard 引号内 git 内省修复、确定性发布批准门控、ECC-Tools 计费公告脱敏加固、选定目标计费回读、选定目标公告门控、计费门控 env-file 操作员路径、ECC-Tools 托管可观测性回读、AgentShield Zed/VS Code 适配器覆盖、AgentShield Dependabot 告警关闭以及 JARVIS 安全/部署队列修复。剩余的视频工作为所有者批准、上传和公开 URL 附加，而非渲染或 QA 生产。

这提高了发布就绪性，但并不能替代 `publication-readiness.md` 中所述的需要批准门控的发布、包、插件、计费、Discord 和公告步骤。
