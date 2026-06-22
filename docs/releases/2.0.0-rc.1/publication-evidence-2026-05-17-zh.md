# ECC v2.0.0-rc.1 发布证据 - 2026-05-17

本文档仅为发布就绪性证据。它不创建 GitHub 发布版本、npm 发布、插件标签、市场提交或公告帖。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游主分支 (Upstream main) | `e6c16b40b80b3b323586c9e8341faa87c01a728c` |
| Git 远程仓库 (Git remote) | `https://github.com/affaan-m/everything-claude-code.git` |
| 证据范围 (Evidence scope) | 当前 `main` 分支，涵盖：日语和泰语本地化合并批次、合并后 ja-JP Markdown 锚点修复、Zed 安装目标支持、Mini Shai-Hulud/TanStack 保护重新检查、`gh-token-monitor` 令牌存储 IOC 覆盖率、AgentShield 策略提升 Action 输出镜像、ECC-Tools 托管提升评审者审计追踪镜像、ECC-Tools 计费公告预检镜像、ECC-Tools 生产环境市场回读状态镜像、遗留面板路由、Linear 进度就绪性以及确定性预览包冒烟门控 |
| 本地状态说明 (Local status caveat) | `git status --short --branch` 显示 `## main...origin/main` 外加无关的未跟踪 `docs/drafts/`；生成的证据文件在它们所描述的源快照之后提交 |

实际的发布操作者应在发布前，使用严格的干净检出从最终发布提交中重复所有面向发布的检查。

## 队列与讨论状态 (Queue And Discussion State)

| 表面 | 命令 | 结果 |
| --- | --- | --- |
| 主干 PR (Trunk PRs) | `gh pr list --state open --limit 50 --json number,title` | 0 个开放 PR |
| 主干问题 (Trunk issues) | `gh issue list --state open --limit 50 --json number,title` | 0 个开放 issue |
| 平台审计 (Platform audit) | `node scripts/platform-audit.js --json --allow-untracked docs/drafts/` | 就绪；被跟踪的仓库报告 0 个开放 PR，0 个开放 issue，0 个讨论维护者介入缺口，0 个可回答 Q&A 缺少已采纳答案，以及 0 个阻塞性脏文件 |
| 操作者仪表盘 (Operator dashboard) | `npm run operator:dashboard -- --markdown --allow-untracked docs/drafts/ --write docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-17.md` | 为 `e6c16b40b80b3b323586c9e8341faa87c01a728c` 生成了当前仪表盘；仪表盘就绪为 true，发布就绪为 false，因为发布、npm、插件、计费和公告门控均需审批 |

平台审计中被跟踪的仓库包括：

- `affaan-m/everything-claude-code`
- `affaan-m/agentshield`
- `affaan-m/JARVIS`
- `ECC-Tools/ECC-Tools`
- `ECC-Tools/ECC-website`

## 合并与分类批次 (Merge And Triage Batch)

| 项目 | 结果 |
| --- | --- |
| Issue #1957 | 在确认 README 和 hooks 文档已记载受支持的手动 hook 安装后，附维护者指导已关闭 |
| Issue #1958 | 在供应链 IOC 扫描和保护通过后，于较早的队列批次中已关闭 |
| PR #1962 | 未合并而是关闭，因为 ESLint 10 要求比当前 Node 18 支持合约更新的 Node 引擎范围 |
| PR #1961 | 以 `344a9bdf9c45c7589dedd3c66a8a2ebf2cbf2e5b` 合并 TypeScript 6.0.3；维护者补丁向 `.opencode/tsconfig.json` 添加了 Node 类型；完整 GitHub Actions 矩阵通过 |
| PR #1963 | 以 `b66ae3fbe070ef1fd2b610b4011f1345b4d75875` 合并 `@types/node` 25.8.0；维护者补丁同步了 npm lockfile；完整 GitHub Actions 矩阵通过 |
| PR #1953 | 以 `9495b109e2c5fc5b1044ddfa1e2179f9d4aa86be` 合并日语本地化；维护者补丁修复了本地化的安全/赞助链接、翻译了 cubic 报告的旧前置元数据项、确认 `docs/zh-CN` 到 `docs/ja-JP` 的对应关系有 0 个缺失文件，并在 CodeRabbit、GitGuardian 和 cubic 通过后批准 |
| 合并后主干修复 | 推送 `afe0ae8d725f7773147dc4aa7943a45846853a0d` 以移除 `docs/ja-JP/skills/autonomous-loops/SKILL.md` 中损坏的文件内锚点；这恢复了 PR #1953 合并后 `main` 分支上的根 lint |
| Issue #1951 | 在 PR #1953 合并时自动关闭为已完成 |
| Zed 适配器提交 | 推送 `2371a3cf0543365c1c18e84eba786b1abcb28941` 以通过选择性安装目标、README Zed 指南和 `.zed/settings.json` 规划覆盖率添加项目级 Zed 支持 |
| Zed Windows CI 修复 | 推送 `744f4169972fd81618c3114ea1ca5ffb85ef4c82` 以在 Windows 路径分隔符下规范化 Zed 安装计划的源路径断言 |
| Discussion #1896 | 添加了维护者更新，确认 `main` 上的 Zed 支持、记录 dry-run 命令，并说明 BYOK/OpenRouter 密钥保留在 Zed/本地用户设置中，而非 ECC 管理的项目文件中 |
| PR #1967 | 以 `6b282aaa4389e9411e86bfe09d8f4de8018dcf8e` 合并泰语本地化，应用了两条维护者清理评论、验证了 markdownlint 和语言切换器覆盖率，并在 CodeRabbit、GitGuardian、Greptile 和 cubic 在当前头部通过后批准 |
| 供应链令牌存储扫描器切片 | 推送 `36d390aa7d733d458963a203b91998d3aec477b2` 以检测 Mini Shai-Hulud `~/.config/gh-token-monitor/token` 死机开关令牌存储、更新事件响应手册并添加固件覆盖率；本地扫描保持干净，GitHub Actions `26003629550` 通过 |
| 遗留面板切片 | 推送 `f397216aee5a0ca7d168726d3cc41eb47f728b37` 及仪表盘重新生成提交，以保持本地化面板证据附加到 ITO-55，并防止遗留旧工作被视为发布当前内容 |
| Linear 进度就绪性切片 | 推送 `355c4f128183aa7f7ce9da9485af07d257d67f69` 及仪表盘重新生成提交 `1a384dc5dbd24a3be725e1b26c169bddb6c850b6`，要求在重要合并批次后刷新 Linear 进度证据 |
| 预览包冒烟切片 | 推送 `3215e655eff70b9fea5382ce5996666a1f48d1af` 以添加 `npm run preview-pack:smoke`，涵盖预览包产物、Hermes 导入边界、验证命令和需审批的发布阻塞项；lint 和仪表盘后续提交通过 `27dc2918a24a50b8dd5e23dba2aa6a05bd17c0d7` 落地 |
| AgentShield 加固输出切片 | 推送 AgentShield `1124535345d7040242ecd3803f65bcd4dcaf6ec2` 以暴露包管理器加固状态/计数输出及编辑过的 GitHub Action 任务摘要证据，涵盖注册表凭据、生命周期脚本漂移和发布时间门控漂移 |
| AgentShield 策略提升 Action 切片 | 推送 AgentShield `1593925dca025632dd8a6454509fce3fe7517cdf` 以暴露策略提升状态/计数/摘要输出及 GitHub Action 任务摘要审查项目，包括所有者批准、受保护推出和运行时冒烟；同一 Action 任务在使用提升策略扫描时将运行时冒烟标记为已验证 |
| ECC-Tools 策略提升遥测切片 | 推送 ECC-Tools `86589517b11b95f1b0216ae7737563fb67ee1604` 以将 AgentShield 策略提升 Action 输出路由到托管安全审查发现和托管提升就绪性评分中 |
| ECC-Tools 策略提升操作者 UX 切片 | 推送 ECC-Tools `16c537fd385458c438ff32fb4211079b2f8ea1c4` 以在托管安全任务评论和检查运行中渲染策略提升 Action 输出状态、包、审查项目数、剩余操作数量和摘要 |
| ECC-Tools 托管提升评审者审计追踪切片 | 推送 ECC-Tools `05d4e8296e37ba72e471beaa23ea4c81eb2aa31f` 以渲染托管提升评审者请求指纹和允许引用审计追踪，而不暴露原始提供者输出 |
| ECC-Tools 计费公告预检切片 | 推送 ECC-Tools `91a441b92342b842832ac28b018ee46f0c4a906f` 以添加 `npm run billing:announcement-gate -- --preflight`，用于在特权 API 调用前进行安全的市场回读输入和端点验证 |
| ECC-Tools 生产环境市场回读状态切片 | 推送 ECC-Tools `eb6941290b2fa70db01a51084e9e79a160238468` 以记录生产环境 Cloudflare 密钥名称包含 `INTERNAL_API_SECRET`，但生产 KV 目前没有 `account-billing:*` 或 `billing-state:*` 记录 |

## 发布门控命令 (Release Gate Commands)

| 门控 | 命令 | 结果 |
| --- | --- | --- |
| 根 lint | `npm run lint` | 在 ja-JP 自治循环锚点修复后通过 |
| 根套件 | `npm test` | 2487 通过，0 失败 |
| GitHub Actions CI | `gh run view 25989533576 --json status,conclusion,jobs` | 成功完成，37/37 个任务绿色，包括安全扫描和所有 Windows 测试任务 |
| 工具链审计 (Harness audit) | `node scripts/harness-audit.js --format json` | 70/70，无顶级操作 |
| 可观测性就绪性 (Observability readiness) | `npm run observability:ready -- --format json` | 21/21，就绪为 yes |
| 工作流安全 (Workflow security) | `node scripts/ci/validate-workflow-security.js` | 已验证 8 个工作流文件 |
| 供应链 IOC 扫描 (Supply-chain IOC scan) | `node scripts/ci/scan-supply-chain-iocs.js --root ~/GitHub --home --json`; `node scripts/ci/scan-supply-chain-iocs.js --root ~/Documents/GitHub --home --json` | 通过；每次工作区扫描检查了 1,879 个文件，0 个发现，包括用户级持久化目标 |
| npm audit | `npm audit --audit-level=high` | 0 个漏洞 |
| npm 签名 (npm signatures) | `npm audit signatures` 覆盖 `agentshield`、`everything-claude-code`、`ECC-Tools`、`ECC-website` 和 `JARVIS/frontend` | 在主要 ECC Node 包根目录中通过 |
| 预览包冒烟 (Preview-pack smoke) | `npm run preview-pack:smoke` | 通过；就绪为 yes；摘要 `dfb1ed014607`；5 项检查通过，0 项失败 |
| AgentShield 企业 CI 输出切片 | AgentShield 本地 `npm run build`、聚焦 action 测试、`npm run typecheck`、`npm run lint`、完整 `npm test`和 `git diff --check`；GitHub Actions `25994354007`、`25994354011`、`25994354026` | 本地门控通过；远程 CI、测试 GitHub Action 和自扫描为 `1124535` 成功完成 |
| AgentShield 策略提升 Action 输出切片 | AgentShield 本地 `npm run build`、`npx vitest run tests/action-promotion.test.ts tests/action.test.ts`、`npm run typecheck`、`npm run lint`、完整 `npm test` 和 `git diff --check`；GitHub Actions `25995929182`、`25995929190`、`25995929161` | 本地门控通过；远程 CI、测试 GitHub Action 和自扫描为 `1593925` 成功完成 |
| ECC-Tools 策略提升托管遥测切片 | ECC-Tools 本地聚焦 vitest 检查策略提升 Action 输出路由和托管提升就绪性、`npm run typecheck`、`npm run lint`、完整 `npm test` 和 `git diff --check`；GitHub Actions `25996758218` | 本地门控通过；远程 CI 为 `8658951` 成功完成 |
| ECC-Tools 策略提升操作者 UX 切片 | ECC-Tools 本地聚焦 vitest 检查策略提升 Action 输出值在托管发现/评论/检查中的表现、`npm run typecheck`、`npm run lint`、完整 `npm test` 和 `git diff --check`；GitHub Actions `25997300046` | 本地门控通过；远程 CI 为 `16c537f` 成功完成 |
| ECC-Tools 托管提升评审者审计追踪切片 | ECC-Tools 本地聚焦 vitest 检查托管模型评审者审计追踪、`npm run typecheck`、`npm run lint`、完整 `npm test` 和 `git diff --check`；GitHub Actions `25997840703` | 本地门控通过；远程 CI 为 `05d4e82` 成功完成 |
| ECC-Tools 计费公告预检切片 | ECC-Tools 本地聚焦 vitest 预检测试、`npm run typecheck`、`npm run lint`、完整 `npm test` 和 `git diff --check`；GitHub Actions `25998238507` | 本地门控通过；远程 CI 为 `91a441b` 成功完成 |
| ECC-Tools 生产环境市场回读状态切片 | ECC-Tools 本地 `npm test` 和 `git diff --check`；Cloudflare `wrangler secret list` 确认 `INTERNAL_API_SECRET` 按名称存在；`wrangler kv key list` 对 `account-billing:` 和 `billing-state:` 均返回空列表；GitHub Actions `25998610438` | 本地门控通过；远程 CI 为 `eb69412` 成功完成；实时公告仍受阻，直到市场购买/webhook 记录填充 KV |
| GitHub 队列 | `gh pr list`；`gh issue list`；`node scripts/platform-audit.js --json --allow-untracked docs/drafts/` | 0 个开放 PR，0 个开放 issue，0 个讨论维护者介入缺口，0 个可回答 Q&A 缺少已采纳答案，0 个 GitHub 获取错误，以及在生成的证据提交后，跨被跟踪仓库集的平台审计就绪 |
| 操作者仪表盘 (Operator dashboard) | `npm run operator:dashboard -- --markdown --allow-untracked docs/drafts/ --write docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-17.md` | 为 `e6c16b40b80b3b323586c9e8341faa87c01a728c` 生成仪表盘，平台就绪为 true，仪表盘就绪为 true，宏观发布门控仍不完整 |
| GitHub Actions CI | `gh run watch 26003629550 --repo affaan-m/everything-claude-code --exit-status` | 为 `36d390aa7d733d458963a203b91998d3aec477b2` 成功完成，包括验证组件、Lint、安全扫描、覆盖率以及完整的操作系统/Node/包管理器矩阵 |

## 当前发布阻塞项 (Current Publication Blockers)

- GitHub 预发布 `v2.0.0-rc.1` 在此轮仍未创建。
- npm `ecc-universal@2.0.0-rc.1` 仍未发布到 `next` 分发标签。
- Claude 插件标签和市场传播仍需要审批门控。
- Codex 仓库市场分发已验证可用于 rc.1，但官方插件目录发布仍因 OpenAI 的自助发布界面而受阻。
- ECC Tools 计费/原生支付副本仍受阻，直到市场购买/webhook 路径写入生产环境 `account-billing:*` 和 `billing-state:*` 记录，然后 `npm run billing:announcement-gate -- --account <github-login>` 返回公告就绪门控。
- 发布说明、X、LinkedIn、GitHub 发布和长文副本仍需要在发布/包/插件 URL 存在后获取最终实时 URL。
- 本地检出仍有无关的未跟踪 `docs/drafts/`，因此在真正发布前仍需要进行一次严格的干净检出发布验证。

## 结论 (Result)

截至 2026 年 5 月 17 日，被跟踪的公共 PR 队列、issue 队列和讨论队列均保持干净，当前 `main` 分支通过了上述列出的 Node、工具链、可观测性、工作流安全、npm audit/signature 和供应链 IOC 门控。这提高了发布就绪性，但不能替代 `publication-readiness.md` 中需要审批门控的发布、包、插件、计费和公告步骤。
