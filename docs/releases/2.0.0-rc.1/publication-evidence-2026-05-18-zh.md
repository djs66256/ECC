# ECC v2.0.0-rc.1 发布证据 - 2026-05-18

本文档仅作为发布就绪性证据。它不创建 GitHub 发布、npm 发布、插件标签、市场提交或公告帖子。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游主分支 (Upstream main) | `4470e2e6702f17099d6feb137ba03ff00582c202` |
| Git 远程仓库 (Git remote) | `https://github.com/affaan-m/everything-claude-code.git` |
| 证据范围 (Evidence scope) | 当前 `main` 分支，包含 PR #1970 工作流安全验证器绕过修复、PR #1971 指标桥接成本报告修复、PR #1972 `uncloud` skill 合并、PR #1973 过期脚本清理、issue #1974 成本报告验证/关闭、PR #1976 OpenAI/AstraFlow 供应商响应防护、PR #1978 审查/关闭、目录/运营者仪表板刷新、ECC-Tools Wrangler OAuth 计费回读镜像、AgentShield `840952a` fleet-ticket 和 Mini Shai-Hulud IOC 证据镜像、Mini Shai-Hulud/TanStack 保护复检、defensive-deny IOC 扫描器加固、发布名称/插件发布清单、该清单的就绪/冒烟门控执行、发布 OIDC 发布范围加固、工作流行尾规范化、当前头部 CI/安全扫描、工作项同步、Linear 进度同步、ITO-46 发布路径 dry-run 刷新、ITO-46 Linear 关闭以及关闭后的运营者仪表板刷新 |
| 本地状态说明 (Local status caveat) | 仪表板生成时 `git status --short --branch` 是干净的；生成的证据文件在其所描述的源快照之后提交 |

实际发布操作者应从最终发布提交出发，在严格干净的检出状态下重复所有面向发布的检查，然后再进行发布。

## 队列与讨论状态

| 表面 | 命令 | 结果 |
| --- | --- | --- |
| Trunk PRs | `gh pr list --limit 100 --json number,title,state,author,updatedAt,url` | 0 个开放 PR |
| Trunk issues | `gh issue list --limit 100 --json number,title,state,updatedAt,url,labels` | 0 个开放 issue |
| 讨论审核 (Discussion audit) | `npm run discussion:audit -- --json` | 就绪；在 `affaan-m/everything-claude-code` 中采样了 58 个讨论，0 个需要维护者介入，0 个可回答讨论缺少已接受答案，0 个抓取错误 |
| 平台审核 (Platform audit) | `node scripts/platform-audit.js --json --allow-untracked docs/drafts/` | 就绪；跟踪仓库报告 0 个开放 PR、0 个开放 issue、0 个讨论维护者介入缺口、0 个可回答 Q&A 缺少已接受答案、0 个阻塞性脏文件 |
| 工作项同步 (Work-items sync) | `node scripts/work-items.js sync-github --repo <tracked-repo>` （针对五个跟踪仓库）；`node scripts/status.js --json`；`node scripts/work-items.js list --json` | 所有五个跟踪仓库已同步，0 个开放 PR/issue，无变更的工作项；本地状态报告 0 个开放、0 个阻塞、0 个关闭的工作项 |
| 运营者仪表板 (Operator dashboard) | `npm run operator:dashboard -- --markdown --write docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-18.md` | 在 `4470e2e6702f17099d6feb137ba03ff00582c202` 重新生成；仪表板就绪状态为 true，发布就绪状态为 false，因为发布、npm、插件、计费和公告门控需批准；跨跟踪仓库 0 个 PR、0 个 issue、0 个讨论缺口；AgentShield 企业证据包含 `840952a`；ECC Tools 原生支付门控现在指出了缩窄后的 ITO-61 阻塞项：创建或验证由 Marketplace 管理的 Pro 目标计费状态（带 webhook 来源），配置目标账户和 `INTERNAL_API_SECRET`，然后重新运行目标回读和实时公告门控 |

平台审核和工作项同步中的跟踪仓库包括：

- `affaan-m/everything-claude-code`
- `affaan-m/agentshield`
- `affaan-m/JARVIS`
- `ECC-Tools/ECC-Tools`
- `ECC-Tools/ECC-website`

## 合并与分类批次

| 项目 | 结果 |
| --- | --- |
| PR #1970 | 合并了工作流安全验证器修复，针对引用的 `write-all` 和 `refs/pull/*` 检出绕过；主分支包含该切片的 `e06d0382` 和 `7bb31720` |
| PR #1971 | 合并了指标桥接成本报告修复、完整成本文件扫描行为，以及跨钩子子进程的持久警告去重；主分支包含截至 `9b1d8918` 的提交 |
| PR #1972 | 合并了 `skills/uncloud/SKILL.md`，包含激活结构和 uncloud 命令引用；主分支包含 `8b6aed0`、`2e5f30f` 和 `caee7cf` |
| PR #1973 | 合并了过期 `skills/strategic-compact/suggest-compact.sh` 的移除，确认活跃钩子为 `scripts/hooks/suggest-compact.js`；远程主分支包含 `812d4d06` |
| Issue #1974 | 已验证当前 `origin/main` 已读取最新的累计指标桥接成本行，且聚焦成本/指标的测试通过后关闭 |
| 目录/运营者刷新 | 推送 `81fca2ce` 以在 #1973/#1974 之后刷新生成的目录计数、URL 账本和运营者仪表板状态 |
| PR #1976 | 合并了对 OpenAI 兼容和 AstraFlow 供应商的供应商响应加固；主分支包含 `eb0d8939` 后续防护，针对空/过滤的供应商选择、缺失的 OpenAI `response.usage`、共享的过滤响应错误文本以及无凭证的供应商构造验证 |
| 供应商防护验证 | 在合并 #1976 后续至主分支之前，`uv run --extra dev pytest -q tests/test_provider_tools.py tests/test_astraflow_provider.py`、`uv run --extra dev pytest -q`、`node tests/run-all.js` 和 `git diff --check` 均通过：11 个聚焦供应商的 Python 测试、76 个完整 Python 测试、2509 个 Node 测试以及空白符检查均正常 |
| Defensive-deny IOC 扫描器加固 | 推送 `04d4d819`，使得显式的 Claude `permissions.deny` IOC 条目被视为防御性控制，而相同的 IOC 在钩子、任务、脚本、锁和载荷文件中仍然失败；本地 `npm test` 通过 2511/2511，当前头部 CI `26017368895` 通过 37/37 |
| 发布名称/插件发布清单 | 推送 `6c0fbfb6` 添加 `docs/releases/2.0.0-rc.1/release-name-plugin-publication-checklist-2026-05-18.md`；该产物将 rc.1 冻结为 Everything Claude Code / ECC，保留 npm `ecc-universal`，保留 Claude/Codex 插件 slug `ecc`，引用当前 Anthropic/OpenAI 插件发布路径，并在最终发布证据存在之前阻止重命名/npm 发布/插件标签/提交/计费/社交操作；GitHub Actions CI `26034898420` 通过 |
| 仪表板和预览包清单执行 | 添加 `680aeff0` 使得 `scripts/operator-readiness-dashboard.js` 和 `scripts/preview-pack-smoke.js` 要求存在发布名称/插件发布清单；本地仪表板和冒烟测试通过，预览包冒烟现在要求 26 个必需产物 |
| AgentShield 企业证据镜像 | 添加 `2ba0c62d` 并刷新了仪表板生成器/GA 路线图/AgentShield 企业路线图，使 ECC 发布证据引用 AgentShield `840952a` fleet 审查工单载荷和当前的 Mini Shai-Hulud IOC 面包屑覆盖范围 |
| PR #1978 | 审查后关闭了宽泛/失败的 Excel harness 外部 PR；记录了针对未来更小的 Excel harness PR、安装目标/工具 PR、插件运行时 PR 和翻译自动化 PR 的修正拆分路径 |
| 公告草稿跟踪 | 添加 `docs/drafts/release-1.10.1-announcement.md` 以跟踪稳定版公告草稿，而非将其作为阻塞发布且未跟踪的本地状态 |
| 干净工作树预览包冒烟 | 分离工作树位于 `680aeff0fb9a8598858e3105ba4742973ef386ab`；`node scripts/preview-pack-smoke.js --root <worktree> --format json` 通过 5/5，摘要 `0ed831dbd0cf`；26 个必需产物、最终验证命令、Hermes 公共清理边界和需批准的发布阻塞项均被保留 |
| 公共队列 | 在合并和 issue 关闭批次后重新检查；跨跟踪仓库 0 个 PR、0 个 issue、0 个讨论缺口 |
| 发布 OIDC 发布范围 | 推送 `7911af4a` 以保持发布工作流的可信发布路径范围限定于发布本身，而非跨无关作业扩大 OIDC 权限；本地工作流安全验证通过 |
| 发布工作流规范化 | 推送 `97567a91` 以在 OIDC 加固切片后规范化发布工作流行尾；当前头部 CI `26050727969` 为 `97567a91e79e1ee4c291eb78f5f9c30c2046ac94` 通过 |
| 运营者就绪证据刷新 | 推送 `0f1775e3`、`fe7b4f2b` 和 `67e63e63` 以刷新阻塞项证据，重新生成运营者仪表板，并使发布就绪状态与最新 CI/安全证据对齐；推送 `4470e2e6` 以关闭 ITO-46 发布路径证据，然后在 `4470e2e6702f17099d6feb137ba03ff00582c202` 重新生成仪表板；当前头部 CI `26057806361` 为 `4470e2e6702f17099d6feb137ba03ff00582c202` 通过 |

## 供应链与安全证据

| 门控 (Gate) | 命令 | 结果 |
| --- | --- | --- |
| 仓库 IOC 扫描 | `npm run security:ioc-scan` | 通过；检查了 198 个文件 |
| 本地持久化 IOC 扫描 | `node scripts/ci/scan-supply-chain-iocs.js --home --json` | 通过；检查了 200 个文件；`findings: []` |
| ECC 工作区 IOC 复检 | `node scripts/ci/scan-supply-chain-iocs.js --root <local ECC root> --home --json` | 通过；检查了 1212 个文件；`findings: []`；精确本地路径不包含在公开发布证据中 |
| 窄范围活跃持久化扫描 | 针对用户级 Claude、VS Code、LaunchAgent/systemd、local-bin、`/tmp` 和 `/private/tmp` 活动路径的目标搜索 | 现有活跃目标：2 个；未发现活动标记命中 |
| 扫描器夹具测试 | `node tests/ci/scan-supply-chain-iocs.test.js` | 20 通过，0 失败，包括防御性 Claude deny-wall 通过和含相同 IOC 的钩子失败封闭覆盖 |
| 建议源刷新 (Advisory source refresh) | `node scripts/ci/supply-chain-advisory-sources.js --refresh --json` | 就绪，共 9 个源；实时刷新产生了 1 个来自 Node fetch 的 OpenAI URL 警告，而主要 TanStack、GitHub advisory、StepSecurity、Wiz、Socket、npm 和 CISA 源均返回正常 |
| 无生命周期安装 (No-lifecycle install) | `npm ci --ignore-scripts` | 干净完成；安装了 213 个包，0 个漏洞 |
| npm 审计 (npm audit) | `npm audit --audit-level=high` | 0 个漏洞 |
| npm 签名 (npm signatures) | `npm audit signatures` | 213 个已验证的注册表签名；17 个已验证的证明 |
| 工作流安全 (Workflow security) | `node scripts/ci/validate-workflow-security.js` | 在发布 OIDC 发布范围加固后验证了 8 个工作流文件 |
| AgentShield 项目扫描 | `npx --no-install ecc-agentshield scan --format json` | 等级 A / 99；0 个严重、0 个高、0 个中；6 个低的 docs-example skill 遥测/治理发现项 |
| 当前头部 CI 安全扫描 | `gh run view 26057806361 --repo affaan-m/everything-claude-code --json status,conclusion,headSha,jobs,url` | 为 `4470e2e6702f17099d6feb137ba03ff00582c202` 成功完成；37/37 CI 任务通过，包括 lint、工作流/组件验证、覆盖率、跨平台包管理器测试、npm 审计和供应链 IOC 扫描 |
| 最新供应链监控 (Latest Supply-Chain Watch) | `gh run view 26010432490 --repo affaan-m/everything-claude-code --json status,conclusion,headSha,url` | 为 `25ac57ac40e9fc5a0606e76e6339e72c79748c99` 成功完成；在发布前从最终发布提交重新运行 |

## ITO-46 发布路径刷新

| 门控 (Gate) | 命令 | 结果 |
| --- | --- | --- |
| 干净发布路径基线 | `git status --short --branch`；`git rev-parse HEAD`；`git remote get-url origin` | 在 `67e63e63f9bfd074bd6a21bf6bac71f3dfefa58b` 的干净 `main` 分支；远程 `https://github.com/affaan-m/everything-claude-code.git` |
| 包/插件身份回读 | `node -p "JSON.stringify({pkg, claude, codex, opencode}, null, 2)"` | `ecc-universal@2.0.0-rc.1`；Claude 插件 `ecc@2.0.0-rc.1`；Codex 插件 `ecc@2.0.0-rc.1`；OpenCode 包 `ecc-universal@2.0.0-rc.1` |
| 名称可用性 | `npm view ecc name version description repository.url --json`；`npm view @affaan-m/ecc name version --json`；`npm view ecc-universal name version dist-tags --json` | `ecc` 已被无关的 `ecc@0.0.2` 占用；`@affaan-m/ecc` 返回 404；`ecc-universal` 注册表最新版本仍为 `1.10.0`，无 `next` dist-tag |
| 插件清单测试 | `node tests/plugin-manifest.test.js` | 54 通过，0 失败 |
| 发布面测试 | `node tests/docs/ecc2-release-surface.test.js` | 21 通过，0 失败 |
| Claude 插件验证 | `claude plugin validate .claude-plugin/plugin.json`；`claude plugin validate .`；`claude plugin tag .claude-plugin --dry-run` | Claude Code `2.1.143`；清单验证通过；完整插件验证通过，含一个预期的根 `CLAUDE.md` 上下文警告；标签 dry-run 将创建 `ecc--v2.0.0-rc.1` |
| Claude 市场来源帮助 | `claude plugin marketplace add --help`；`claude plugin marketplace update --help` | Marketplace add 支持 URL、本地路径、GitHub 仓库、`--scope` 和 `--sparse`；update 支持定向或全市场刷新 |
| Codex 市场帮助 | `codex plugin marketplace add --help` | Codex CLI `0.131.0`；marketplace add 支持本地路径、`owner/repo[@ref]`、HTTPS Git URL、SSH Git URL、`--ref` 和 `--sparse` |
| Codex 本地市场冒烟测试 | `HOME="$(mktemp -d)" codex plugin marketplace add ./` | 从本地检出添加了市场 `ecc`，未触及真实的 Codex 配置 |
| Codex GitHub-ref 市场冒烟测试 | `HOME="$(mktemp -d)" codex plugin marketplace add affaan-m/everything-claude-code --ref "$(git rev-parse HEAD)"` | 从公共 GitHub 仓库添加了市场 `ecc`，固定于 `67e63e63f9bfd074bd6a21bf6bac71f3dfefa58b`，未触及真实的 Codex 配置 |
| npm 包 dry-run | `NPM_CONFIG_USERCONFIG=/dev/null npm pack --dry-run --json`；`NPM_CONFIG_USERCONFIG=/dev/null npm publish --tag next --dry-run` | Pack 生成 `ecc-universal-2.0.0-rc.1.tgz`，2228 个文件，打包 4,348,504 字节，解压 13,024,929 字节，shasum `29d6a17029d80f5cb1df068880ba86c55a5d60f1`；发布 dry-run 将以标签 `next` 发布 `ecc-universal@2.0.0-rc.1` |
| OpenCode 包构建 | `npm run build:opencode` | 通过 |
| 预览包冒烟 | `npm run preview-pack:smoke` | 就绪是；摘要 `0ed831dbd0cf`；5 通过，0 失败 |
| 官方文档检查 | Anthropic `https://code.claude.com/docs/en/plugins` 和 `https://code.claude.com/docs/en/plugin-marketplaces`；OpenAI `https://developers.openai.com/codex/plugins/build` | Anthropic 记录自托管市场来源；OpenAI 记录仓库/个人市场和官方插件目录。ECC 在此轮中未创建真实的发布标签、官方列表或 npm 发布 |
| ITO-46 关闭 | Linear ITO-46 评论 `9ef92056-ab23-4eed-bfdb-932dddc2b056`；Linear issue 状态 `Done`；GitHub Actions `26057806361` | 发布路径文档现在记录了每个渠道、名称冲突、包/插件 dry-run 命令和阻塞项注册表；Codex 仓库市场分发已验证，但在 OpenAI 提交/列表证据之前不声称官方插件目录列表 |

## Linear 进度同步

| 表面 | 证据 |
| --- | --- |
| ITO-57 issue 评论 | `0b9931b9-1556-4ebc-a70c-f3635557625d` 记录了 5 月 18 日的队列计数、#1970/#1971/#1972/#1976 合并证据、供应链验证、当前头部 CI URL、延迟的门控和后续切片；回复 `6fa15367-d994-4e53-ade3-9462477e1100` 记录了扩展的 TanStack/Mini Shai-Hulud 复检、defensive-deny 扫描器修复、当前头部 CI `26017368895` 和推送后的平台审核；评论 `3fe5b2b7-c4fe-401c-a317-b40d72119cb3` 记录了针对 `97567a91` 的最终紧急刷新、AgentShield `4e36aab`、干净的 ECC/Ito/Documents 工作区 IOC 扫描、无 dead-man/持久化产物以及包管理器/Claude deny-wall 状态；评论 `43837404-c01c-4aaa-b5e2-1e784c136d69` 记录了 ECC-Tools `brace-expansion` 告警 44 在 `e56fc1a` 中修复，CI `26054671308`，Dependabot API `state: fixed` |
| ITO-52 issue 状态 | `f2e5a208-de91-4a3a-960b-5362d12aa5a4` 记录了 ECC-Tools `69ca535` 团队学习反馈控制、本地验证和 CI `26054455434`；Linear ITO-52 状态为 Done |
| ITO-61 issue 状态 | `6904e4fb-bec7-4787-90e2-759f077a628c` 记录了缩窄后的原生支付回读阻塞项：Wrangler OAuth 现在正常工作，聚合回读干净，但仍不存在由 Marketplace 管理的 Pro 目标计费状态（带 webhook 来源），且本地公告预检缺少目标账户和 `INTERNAL_API_SECRET` |
| ECC 平台项目评论 | `e32e5b7a-287b-4bf4-9ed7-314389a157e1` 记录了项目级别的之前的当前公共队列、安全、#1976 和剩余门控状态；后续 ITO-44 评论 `a01eeef3-c69b-48c0-8804-a4682acfc1ef` 和 `6b0885cc-c4e9-40db-899b-f7b88b4aa046` 记录了 ITO-52 完成和修复的 ECC-Tools Dependabot 告警 |
| 项目状态更新说明 | Linear 返回"此工作区未启用项目状态更新"；项目评论被用作受支持的状态表面 |

## 当前发布阻塞项

- GitHub 预发布 `v2.0.0-rc.1` 在此轮中仍未创建。
- npm `ecc-universal@2.0.0-rc.1` 仍未发布到 `next` dist-tag。
- Claude 插件标签和市场传播仍需批准。
- Codex 仓库市场分发已验证可用于 rc.1，但官方插件目录发布仍因 OpenAI 的自助发布界面而受阻。
- ECC Tools 计费/原生支付副本仍处于阻塞状态，直到 Marketplace Pro 购买/webhook 路径为目标 Marketplace 测试账户写入就绪的生产 `billing-state:*` 来源，然后使用可用的 Cloudflare API 认证或修复后的 Wrangler OAuth 执行 `npm run billing:kv-readback -- --account <github-login> --require-ready`，随后执行 `npm run billing:announcement-gate -- --account <github-login>`，返回公告就绪门控结果。最新的 Wrangler OAuth 聚合回读发现 256 条 `account-billing:*` 记录、256 条 `billing-state:*` 记录、197 条 Marketplace 来源记录、59 条 Stripe 来源记录、53 条 Pro 记录、4 条 Marketplace webhook 来源记录，全部为 `Open Source`，0 个 Marketplace Pro 状态、0 个类似就绪的 Marketplace Pro 状态、0 个解析失败。ECC-Tools 提交 `632e059` 添加了后续的目标账户回读模式，遮盖了账户登录名和原始 KV 键名，并要求 `--require-ready` 通过前必须存在两个目标键族。ECC-Tools 提交 `13cd3fc` 规范化了 billing-state 键的大小写。最新的 ITO-61 重试失败，因为不存在由 Marketplace 管理的 Pro 状态，且公告预检缺少目标账户和 `INTERNAL_API_SECRET`；Linear ITO-61 跟踪了精确的目标账户验收标准。
- 发布说明、X、LinkedIn、GitHub 发布和长文稿件在发布/包/插件 URL 存在之前仍需最终的真实 URL。
- 仪表板/证据刷新后本地检出是干净的，但在真正发布前仍需要严格的干净检出发布流程。

## 结果

截至 2026 年 5 月 18 日，针对当前 `main` 分支（截至 `97567a91`）的跟踪公共 PR 队列、issue 队列、讨论队列、本地工作项桥接、发布名称/插件发布门控以及 Mini Shai-Hulud/TanStack 防护循环均为最新状态，附带 ECC Tools 计费门控加固（`632e059`）和 AgentShield 企业/安全加固（截至 `4e36aab`）。这提升了发布就绪性，但不能替代 `publication-readiness.md` 中需要批准的发布、包、插件、计费和公告步骤。
