# ECC v2.0.0-rc.1 发布就绪检查 (Publication Readiness)

本清单是公开发布面的发布关卡。请勿单独将其作为依据使用。请使用所发布确切提交的最新命令输出或 URL 填写证据字段。

关于当前 rc.1 命名决策以及包/插件发布路径，请参阅
[`naming-and-publication-matrix.md`](naming-and-publication-matrix.md)。
关于 5 月 18 日发布名称、包、Claude 插件、Codex 插件及发布顺序关卡，请参阅
[`release-name-plugin-publication-checklist-2026-05-18.md`](release-name-plugin-publication-checklist-2026-05-18.md)。
关于组装后的 rc.1 预览包边界，请参阅
[`preview-pack-manifest.md`](preview-pack-manifest.md)。
关于 5 月 12 日预演证据，请参阅
[`publication-evidence-2026-05-12.md`](publication-evidence-2026-05-12.md)。
关于 5 月 13 日发布就绪证据刷新，请参阅
[`publication-evidence-2026-05-13.md`](publication-evidence-2026-05-13.md)。
关于 PR #1850 和 PR #1851 合并后 5 月 13 日加固后的证据刷新，请参阅
[`publication-evidence-2026-05-13-post-hardening.md`](publication-evidence-2026-05-13-post-hardening.md)。
关于 5 月 15 日队列、讨论、Linear 路线图、Mini Shai-Hulud/TanStack 跟进、计划性供应链监控、无生命周期 CI 安装加固、GitHub Actions 缓存清理、AgentShield 发布验证、计费关卡、AgentShield #86 证据包溯源以及 `ecc2` 当前目录守卫证据（截至 PR #1941）的刷新，请参阅
[`publication-evidence-2026-05-15.md`](publication-evidence-2026-05-15.md)。
关于 5 月 16 日队列清理、recsys skill 合并、GateGuard 问题分类、AgentShield #87 插件缓存运行时置信证据、AgentShield #88 证据包检查/回读、AgentShield #89 证据包集群路由、AgentShield #90 集群审查项、AgentShield #91 校验和备份策略导出、AgentShield #92 校验和验证策略提升、ECC-Tools #76 集群摘要消费、ECC-Tools #77 托管发现证据路径、ECC-Tools #78 harness 策略路由链接、运营者仪表板刷新，以及在当前 `main` 分支上重新运行的最终合并关卡，请参阅
[`publication-evidence-2026-05-16.md`](publication-evidence-2026-05-16.md)。
关于 5 月 17 日队列清理、日语本地化合并、Dependabot TypeScript 和 Node 类型合并、合并后 ja-JP lint 修复、Mini Shai-Hulud/TanStack 本地保护复检、legacy-tail 和 Linear 进度路由、确定性预览包冒烟关卡以及当前运营者仪表板刷新，请参阅
[`publication-evidence-2026-05-17.md`](publication-evidence-2026-05-17.md)。
关于 5 月 18 日当前头部队列、workflow-security/metrics/uncloud 合并批次、PR #1978 审查/关闭、Mini Shai-Hulud/TanStack 本地和家庭保护复检、npm 无生命周期安装/审计/签名关卡、AgentShield 项目扫描、AgentShield `840952a` 企业/IOC 证据镜像、发布 OIDC 发布范围加固、工作流规范化、后续仪表板/发布就绪刷新（截至 `67e63e63`）、工作项同步、Linear 进度评论、ITO-46 关闭、运营者仪表板刷新，以及截至 5 月 19 日身份、视频和增长包合并批次的当前头部 CI/安全扫描成功情况，请参阅
[`publication-evidence-2026-05-19.md`](publication-evidence-2026-05-19.md)。
关于同一次 5 月 16 日检查的运营者面向提示到制品就绪仪表板，请参阅
[`operator-readiness-dashboard-2026-05-15.md`](operator-readiness-dashboard-2026-05-15.md)。
关于 5 月 17 日运营者仪表板刷新，请参阅
[`operator-readiness-dashboard-2026-05-17.md`](operator-readiness-dashboard-2026-05-17.md)。
关于 5 月 18 日运营者仪表板刷新，请参阅
[`operator-readiness-dashboard-2026-05-18.md`](operator-readiness-dashboard-2026-05-18.md)。

关于 5 月 19 日超高速增长/运营者仪表板，请参阅
[`operator-readiness-dashboard-2026-05-19.md`](operator-readiness-dashboard-2026-05-19.md)。
当前的 5 月 20 日 Marketplace Pro 发布关卡运营者仪表板位于
[`operator-readiness-dashboard-2026-05-20.md`](operator-readiness-dashboard-2026-05-20.md)。
关于涵盖发布、npm、插件、视频、计费、社交和外发审批的所有者最终决策表，请参阅
[`owner-approval-packet-2026-05-19.md`](owner-approval-packet-2026-05-19.md)。
关于 GitHub 预发布和 npm `next` 回读后的 5 月 26 日在线/待定发布 URL 账本，请参阅
[`release-url-ledger-2026-05-19.md`](release-url-ledger-2026-05-19.md)。

## 发布身份矩阵 (Release Identity Matrix)

| 发布面 | 期望值 | 事实来源 | 最新检查 | 证据制品 | 负责人 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| 产品名称 | ECC | `README.md`、插件清单、发布说明 | `rg -n "^# ECC\|displayName.*ECC\|affaan-m/ECC" README.md .codex-plugin/plugin.json docs/releases/2.0.0-rc.1` | `release-name-plugin-publication-checklist-2026-05-18.md` 及 `release-url-ledger-2026-05-19.md` | 发布负责人 | 证据已记录 |
| GitHub 仓库 | `affaan-m/ECC` | Git 远程地址和发布 URL | `git remote get-url origin` | `release-url-ledger-2026-05-19.md` | 发布负责人 | 证据已记录 |
| Git 标签 | `v2.0.0-rc.1` | GitHub 发布页面 | `gh release view v2.0.0-rc.1 --repo affaan-m/ECC` | 在线预发布页面：<https://github.com/affaan-m/ECC/releases/tag/v2.0.0-rc.1>；预发布为 true，草稿为 false | 发布负责人 | 证据已记录 |
| npm 包 | `ecc-universal` | `package.json` | `node -p "require('./package.json').name"` | `publication-evidence-2026-05-12.md` | 包负责人 | 证据已记录 |
| npm 版本 | `2.0.0-rc.1` | `VERSION`、`package.json`、锁文件 | `node -p "require('./package.json').version"` | `publication-evidence-2026-05-12.md` | 包负责人 | 证据已记录 |
| npm dist-tag | rc 版本用 `next`，GA 版本仅用 `latest` | npm 注册表 | `npm view ecc-universal dist-tags --json` | 注册表包含 `latest: 1.10.0` 和 `next: 2.0.0-rc.1` | 包负责人 | 证据已记录 |
| Claude 插件标识 | `ecc` / `ecc@ecc` 安装路径 | `.claude-plugin/plugin.json`、`.claude-plugin/marketplace.json` | `node tests/hooks/hooks.test.js` | `publication-evidence-2026-05-12.md` | 插件负责人 | 证据已记录 |
| Claude 插件清单 | `2.0.0-rc.1`，无不受支持的 `agents` 或显式 `hooks` 字段 | `.claude-plugin/plugin.json`、`.claude-plugin/PLUGIN_SCHEMA_NOTES.md` | `claude plugin validate .claude-plugin/plugin.json` | `publication-evidence-2026-05-12.md` | 插件负责人 | 证据已记录 |
| Codex 插件清单 | `2.0.0-rc.1`，共享 skill 源码 | `.codex-plugin/plugin.json` | `node tests/docs/ecc2-release-surface.test.js` | `publication-evidence-2026-05-12.md` | 插件负责人 | 证据已记录 |
| Codex 仓库市场 | `ecc@2.0.0-rc.1` 通过 `.agents/plugins/marketplace.json` 暴露 | `.agents/plugins/marketplace.json`、`.codex-plugin/README.md` | `HOME="$(mktemp -d)" codex plugin marketplace add <local-checkout>` | `publication-evidence-2026-05-15.md` | 插件负责人 | 仓库市场路径已验证；在提供 OpenAI 提交证据之前，不得声称已列入官方插件目录 |
| OpenCode 包 | `ecc-universal` 插件模块 | `.opencode/package.json`、`.opencode/index.ts` | `npm run build:opencode` | `publication-evidence-2026-05-12.md` | 包负责人 | 证据已记录 |
| Agent 元数据 | `2.0.0-rc.1` | `agent.yaml`、`.agents/plugins/marketplace.json` | `node tests/scripts/catalog.test.js` | `publication-evidence-2026-05-12.md` | 发布负责人 | 证据已记录 |
| 迁移文案 | rc.1 升级路径，非 GA 声明 | `release-notes.md`、`quickstart.md`、`HERMES-SETUP.md` | `npx markdownlint-cli '**/*.md' --ignore node_modules` | `publication-evidence-2026-05-13.md` | 文档负责人 | 证据已记录 |

## 发布关卡 (Publication Gates)

| 关卡 | 必需证据 | 最新检查 | 阻塞字段 | 负责人 | 状态 |
| --- | --- | --- | --- | --- | --- |
| GitHub 发布 | 标签已存在，发布说明使用最终 URL，资产已附上（如需） | `gh release view v2.0.0-rc.1 --json tagName,url,isPrerelease` | `Ready: v2.0.0-rc.1 预发布已上线；其余插件、视频、计费和外发 URL 仍处于关卡状态` | 发布负责人 | 证据已记录 |
| npm 包 | `npm pack --dry-run` 包含预期文件，版本匹配，rc 版发布到 `next` | `npm pack --dry-run`；`npm view ecc-universal name version dist-tags --json`；`npm view ecc-universal@2.0.0-rc.1 name version dist.tarball dist.integrity time --json` | `Ready: ecc-universal@2.0.0-rc.1 已在 next 上上线；latest 仍为 1.10.0` | 包负责人 | 证据已记录 |
| Claude 插件 | 清单通过验证，市场 JSON 指向公开仓库，安装文档与标识匹配 | `claude plugin validate .claude-plugin/plugin.json`；`claude plugin tag .claude-plugin --dry-run`；隔离临时 home 安装冒烟测试 | `Blocker: 实际创建/推送标签需要审批` | 插件负责人 | 已记录干净签出预演和安装冒烟测试 |
| Codex 插件 | 清单版本与包和文档匹配，仓库市场指向插件根目录，OpenAI 当前官方插件目录状态已记录 | `node tests/docs/ecc2-release-surface.test.js`；`node tests/plugin-manifest.test.js`；`codex plugin marketplace add --help`；临时 home `codex plugin marketplace add <local-checkout>` | `Blocker: 官方插件目录列表需要 OpenAI 提交/列表证据` | 插件负责人 | 仓库市场分发已验证；官方目录待处理 |
| OpenCode 包 | 构建输出从源码重新生成，包元数据为最新 | `npm run build:opencode` | `Blocker: 本地构建无阻塞项；公共分发仍遵循 npm/plugin 发布流程` | 包负责人 | 证据已记录 |
| ECC Tools 计费参考 | 任何计费声明均链接到已验证的 Marketplace/App 状态 | `env -u GITHUB_TOKEN gh repo view ECC-Tools/ECC-Tools --json nameWithOwner,isPrivate,viewerPermission` 以及使用运营者载体路径的内部 `/api/billing/readiness?selectReadyTarget=1` 回读 | `Ready: ECC-Tools #92 main CI 和 ECC-Tools #93 main CI 已通过；在线选定目标回读返回 announcementGate.ready === true（2026-05-20）；在付款公告前需重复验证` | ECC Tools 负责人 | 计费证据已就绪；最终文案仍等待发布/插件/在线 URL 审批 |
| 公告文案 | X、LinkedIn、GitHub 发布和长文文案指向在线 URL | 占位标记扫描和 `release-url-ledger-2026-05-19.md` | `Blocker: GitHub 和 npm 链接已上线；其余插件、视频、计费和外发 URL 仍需审批/回读` | 发布负责人 | URL 账本已记录；最终 URL 待定 |
| 特权工作流加固 | 发布和维护工作流避免持久化检出令牌 | `node scripts/ci/validate-workflow-security.js` | `Blocker:` | 发布负责人 | 加固后刷新中已记录证据 |

## 必需命令证据 (Required Command Evidence)

在进行任何发布操作之前，记录确切的提交 SHA 和命令输出：

| 证据 | 命令 | 必需结果 | 记录的输出 |
| --- | --- | --- | --- |
| 干净的发布分支 | `git status --short --branch` | 处于目标发布提交上；无无关文件 | 当前 5 月 20 日基线 `c2471fe5c535310f8a8008c9ed7ea9f6757b33f2`：`## main...origin/main`；在最终发布提交前从确切提交重复验证 |
| 预览包冒烟测试 | `npm run preview-pack:smoke` | 预览包制品、Hermes 边界、最终验证命令列表和发布阻塞项均通过 | `publication-evidence-2026-05-19.md`：就绪 yes，摘要 `eebb8a66c33e`，33 个制品，5 项通过，0 项失败；在最终的严格干净签出发布流程中重复验证 |
| 发布审批关卡 | `npm run release:approval-gate -- --format json` | 仅在所有者决策行已审批、在线发布/包/插件/视频/计费 URL 已记录、启动/外发文案无占位符或私有路径时，就绪为 true | 当前 5 月 26 日状态有意阻塞，因为插件/视频/计费/外发所有者决策和 URL 回读仍处于审批关卡状态 |
| Harness 审计 | `npm run harness:audit -- --format json` | 80/80 通过 | 当前发布关卡：80/80，涵盖 8 个适用类别，0 个优先措施 |
| Adapter 记分卡 | `npm run harness:adapters -- --check` | PASS | 当前发布关卡：PASS，11 个适配器 |
| 可观测性就绪 | `npm run observability:ready` | 21/21 通过 | 当前发布关卡：21/21，就绪 true |
| 发布安全关卡 | `npm run observability:ready -- --format json` | Release Safety 类别通过，包含发布就绪、供应链、工作流安全、包面和发布面证据 | 当前发布关卡保持 Release Safety 通过率为 3/3；从确切的最终发布提交重复运行 JSON 关卡 |
| 供应链验证 | `npm audit --audit-level=moderate`；`npm audit signatures`；`yarn install --immutable --mode=skip-build`；`cd ecc2 && cargo audit -q`；Dependabot 告警；GitGuardian 安全检查 | 0 个漏洞/告警，注册表签名已验证，包管理器锁文件已接受，GitGuardian 干净 | 当前供应链分支：`npm audit` 发现 0 个漏洞；`npm audit signatures` 验证了 254 个注册表签名和 30 个证明；固定 `@types/node@25.7.0` 并将 `brace-expansion` 移至 `5.0.6`/`1.1.14` 后 Yarn 不可变安装接受了锁；PR #2008 CI `26108473648`、PR #2006 后 main CI `26109953093`、PR #2009 CI `26111313938`、PR #2009 后 main CI `26111946778` 均以 0 失败完成 |
| 根测试套件 | `node tests/run-all.js` | 0 个失败 | 当前 5 月 19 日本地套件：PR #2013 合并前 2568 通过，0 失败；PR #2009 后的针对性回归测试也已通过，涵盖工作树检测、观察子目录/全局回退、项目维护 CLI 和 hooks 套件 |
| Markdown 格式检查 | `npx markdownlint-cli '**/*.md' --ignore node_modules` | 0 个失败 | 当前发布关卡：针对性检查已通过，涵盖 `publication-readiness.md`、`publication-evidence-2026-05-19.md` 和 `docs/ECC-2.0-GA-ROADMAP.md` |
| 包面检查 | `node tests/scripts/npm-publish-surface.test.js` | 0 个失败；npm tarball 中无 Python 字节码 | 当前发布关卡：2/2 通过 |
| 发布面检查 | `node tests/docs/ecc2-release-surface.test.js` | 0 个失败 | 当前发布关卡：将讨论计数断言刷新到 PR #2005 后基线后，27/27 通过 |
| 可选 Rust 面检查 | `cd ecc2 && cargo test` | 0 个失败或明确推迟 | `publication-evidence-2026-05-16.md`：462/462 通过，仅存在原有警告 |
| 队列基线 | `node scripts/platform-audit.js --json` 覆盖 trunk、AgentShield、JARVIS、ECC Tools 和 ECC 网站 | 少于 20 个开放 PR 和少于 20 个开放问题 | 当前 PR #2020 后 5 月 20 日基线：platform audit 就绪 true，0 个开放 PR，0 个开放问题，0 个讨论缺口，0 个冲突 PR，0 个阻塞脏文件（覆盖所有追踪仓库） |
| 讨论基线 | `node scripts/platform-audit.js --json` 和 `node scripts/discussion-audit.js --json` | 无未管理的活跃讨论队列，无可回答 Q&A 缺少已接受答案 | PR #2005 后基线：platform audit 抽样了 59 个 trunk 讨论，0 个需要维护者介入，0 个可回答讨论缺少已接受答案；`docs/architecture/discussion-response-playbook.md` 记录了回复模板和安全升级规则 |
| Linear 路线图 | Linear 项目和问题回读 | 存在包含发布、安全、AgentShield、ECC Tools、遗留和可观测性通道的详细路线图 | 5 月 18 日 Linear 评论包含 ITO-57 `3fe5b2b7-c4fe-401c-a317-b40d72119cb3` 和 ITO-44 `fb4a4f33-6c2d-421a-bbdb-63cfad3e3ee4`；早期证据记录了项目和 16 个问题通道 |
| 运营者就绪仪表板 | `npm run operator:dashboard -- --json` | 当前队列状态映射到宏观目标交付物和未完成缺口 | 当前 5 月 20 日仪表板已从 PR #2020 后基线刷新；platform audit 就绪 true，0 个开放 PR，0 个开放问题，0 个讨论缺口，0 个脏文件，发布视频套件为最新，选定目标的计费/环境文件路径已镜像，发布关卡仍处于审批关卡状态 |
| 发布 URL 账本 | `docs/releases/2.0.0-rc.1/release-url-ledger-2026-05-19.md` 加上占位标记扫描 | 在线链接和需审批链接在公告文案发布前已分离 | 账本记录了公共仓库/文档/GitHub 预发布/npm/OpenAI Codex 文档 URL，并在需审批检查通过前阻塞插件/视频/计费/社交 URL |
| 发布名称和插件发布清单 | `docs/releases/2.0.0-rc.1/release-name-plugin-publication-checklist-2026-05-18.md` | 名称/包/插件值已冻结，最终发布命令已列出，Claude/Codex 发布路径引用当前官方文档 | 清单在 rc.1 阶段保持使用 `ECC`、`ecc-universal` 和插件标识 `ecc`；在最终证据就绪前不进行 npm 重命名、npm publish、插件标签、官方目录列表、计费声明或公告 |

## 请勿发布的场景 (Do Not Publish If)

- 证据记录后，`main` 分支包含未经审查的发布面变更。
- `npm view ecc-universal dist-tags --json` 与预期的 rc/GA 标签不符。
- Claude 插件验证不可用，或未记录针对目标发布提交的干净签出安装冒烟测试。
- 发布说明或公告草稿仍包含占位 URL、`TODO`、`TBD`、私有工作空间路径或个人运营者引用信息。
- 计费、市场或插件提交文案在在线 URL 实际存在之前声明已上线。
- 暂存 PR 的补救工作仍在该分支上进行中。

## 公告顺序 (Announcement Order)

1. 合并发布版本 PR。
2. 从发布提交记录必需的命令证据。
3. 验证 GitHub 预发布回读。
4. 验证 npm 仍将 rc.1 指向 `next` 而非 `latest`。
5. 提交或更新插件市场发布面。
6. 重新生成发布 URL 账本，并用最终在线 URL 更新发布说明。
7. 发布 GitHub 发布文案。
8. 仅在所有公共 URL 正常工作后，再发布 X、LinkedIn 和长文文案。
