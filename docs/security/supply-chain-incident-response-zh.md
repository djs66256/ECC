# 供应链事件响应 (Supply-Chain Incident Response)

本手册是 ECC 操作员针对 npm、GitHub Actions 以及跨生态包注册表 (package registry) 事件的运行手册。其有意保持保守态度：注册表签名 (registry signatures)、来源证明 (provenance) 和可信发布 (trusted publishing) 是有用的信号，但它们并不能证明工作流执行了预期的代码路径。

## 当前外部触发 (Current External Trigger)

截至 2026-05-15，活跃的事件类别是 2026 年 5 月的 TanStack npm 供应链入侵和更广泛的 Mini Shai-Hulud 活动。ECC 对相关的 npm/PyPI 攻击波保持相同的入侵指标 (Indicator of Compromise, IOC) 扫描，因为这些事件针对包安装/发布路径、AI 开发者工具配置以及开发者凭证：

- TanStack 报告了 42 个 `@tanstack/*` 包中的 84 个恶意版本，于 2026-05-11 UTC 时间 19:20 至 19:26 发布。
- GitHub 安全公告 `GHSA-g7cv-rxg3-hmpx` / `CVE-2026-45321` 描述了安装时恶意软件，它会窃取云凭证、GitHub 令牌、npm 凭证、Vault 令牌、Kubernetes 令牌和 SSH 私钥。
- 来自 StepSecurity、Socket、Aikido 和 Wiz 的后续报告描述了同一攻击活动已扩展到与 Mistral AI、UiPath、OpenSearch、Guardrails AI、Squawk 以及其他 npm/PyPI 包相关的软件包。
- Socket 于 2026-05-14 发布的 `node-ipc` 报告描述了另一起活跃的 npm 入侵事件，影响 `node-ipc` 版本 `9.1.6`、`9.2.3` 和 `12.0.1`，ECC 也屏蔽了历史上恶意的 `node-ipc` 版本，因为它们存在破坏性行为或未经授权的文件写入行为。
- 当前的 IOC 集合包括通过 Claude Code 的 `.claude/settings.json`、VS Code 的 `.vscode/tasks.json`、Zed 的 `.zed/tasks.json` 以及操作系统级别的 `gh-token-monitor` LaunchAgent/systemd 服务进行持久化。部分变种还会添加 `~/.config/gh-token-monitor/token` 以及一个死寂开关 (dead-man-switch) 令牌描述 `IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner`、恶意工作流文件例如 `.github/workflows/codeql_analysis.yml`，以及 Python 运行时载荷如 `transformers.pyz` / `pgmonitor.py`。在轮换被盗的 GitHub 令牌之前，请先移除这些持久化钩子。
- 扫描器还会监视延迟报告的标记：`router_init.js` SHA-256 前缀/后缀 `ab4fcada...8601266c`、`tanstack_runner.js` SHA-256 前缀/后缀 `2ec78d55...6be27fc96`、`opensearch_init.js`、`vite_setup.mjs`、攻击盐值 (campaign salt) `svksjrhjkcejg`、Session 协议字符串、`claude@users.noreply.github.com` 秘密投递提交 (dead-drop commits)、`dependabout/` 分支名称以及 `OhNoWhatsGoingOnWithGitHub`。
- `node-ipc` 扫描监视 `node-ipc.cjs` 载荷哈希 `96097e06...d9034144`、恶意 `9.1.6`、`9.2.3` 和 `12.0.1` 工件的 tarball 哈希、`sh.azurestaticprovider.net`、`bt.node.js`、`37.16.75.69`、工件中存在的 DNS 外泄标签 `xh` / `xd` / `xf`、`__ntw`、`__ntRun`、`/nt-` 临时归档，以及诸如 `uname.txt`、`envs.txt` 和 `fixtures/_paths.txt` 等归档条目。
- 该攻击链结合了 `pull_request_target`、跨 fork/base 信任边界的 GitHub Actions 缓存投毒，以及从 GitHub Actions 运行器提取 OIDC 令牌。
- npm 可信发布/来源证明可以确认一个包来自绑定的 CI 身份，但其本身无法证明 CI 缓存、生命周期脚本或发布路径是安全的。

主要参考资料：

- <https://tanstack.com/blog/npm-supply-chain-compromise-postmortem>
- <https://github.com/advisories/GHSA-g7cv-rxg3-hmpx>
- <https://tanstack.com/blog/incident-followup>
- <https://www.wiz.io/blog/mini-shai-hulud-strikes-again-tanstack-more-npm-packages-compromised>
- <https://socket.dev/blog/node-ipc-package-compromised>
- <https://docs.npmjs.com/trusted-publishers/>
- <https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem>

## ECC 暴露检查 (ECC Exposure Check)

在发布候选版本之前、广泛的依赖升级之后，以及任何包注册表事件之后运行。

```bash
npm run security:ioc-scan
node scripts/ci/scan-supply-chain-iocs.js --home
npm ci --ignore-scripts
npm audit signatures
npm audit --audit-level=high
node scripts/ci/supply-chain-advisory-sources.js --json
node scripts/ci/validate-workflow-security.js
node tests/scripts/npm-publish-surface.test.js
node tests/run-all.js
```

如果搜索结果仅出现在文档示例中，在发布证据中注明，但不要为仅限文档的引用轮换凭证。

## 持久监控工作流 (Durable Watch Workflow)

ECC 还每六小时运行一次 `.github/workflows/supply-chain-watch.yml`，并支持手动触发。该工作流为只读，禁用检出凭证持久化，使用 `npm ci --ignore-scripts` 安装，验证 npm 注册表签名，运行 IOC 扫描器测试夹具 (fixtures)，执行 `scripts/ci/supply-chain-advisory-sources.js --refresh --json`，生成 `supply-chain-ioc-report.json` 和 `supply-chain-advisory-sources.json`，并重新验证 GitHub Actions 加固规则。

将失败的定时监控视为发布阻塞，直至操作员确认失败原因是新报告的安全公告、过时的扫描器夹具、注册表签名问题还是工作流加固回退。如果扫描器需要新的指标，请更新 `scripts/ci/scan-supply-chain-iocs.js`，在 `tests/ci/scan-supply-chain-iocs.test.js` 中添加测试夹具覆盖范围，刷新本运行手册，并将最新的 JSON 工件附加到发布证据中。

安全公告来源工件是 ITO-57 状态负载。它记录了可信来源注册表、实时 URL 刷新警告以及一个 Linear 就绪摘要。在更改 IOC 覆盖范围之前，通过 `npm run security:advisory-sources -- --json` 刷新来源覆盖范围，并在每次重要合并批次后将工件附加到下一个 Linear 项目状态更新中。

## 即时响应 (Immediate Response)

如果 ECC 或维护者的机器安装了已知不良的包版本：

1. 阻止该主机发布或部署。
2. 在清理前保留证据：
   - 包管理器命令历史；
   - `package-lock.json`、`pnpm-lock.yaml` 或 `yarn.lock`；
   - CI 运行 URL 和运行器日志；
   - npm 包版本和 tarball 完整性哈希；
   - 可用的出站网络日志。
3. 如果生命周期脚本可能已执行，则将安装主机视为已入侵。
4. 在令牌撤销前移除持久化钩子：
   - `~/.claude/settings.json` 中的 `SessionStart` 钩子及相邻的 `router_runtime.js` / `setup.mjs` 载荷文件；
   - `.vscode/tasks.json` 中的文件夹打开任务及相邻的载荷文件；
   - `~/Library/LaunchAgents/com.user.gh-token-monitor.plist`；
   - `~/.config/systemd/user/gh-token-monitor.service`；
   - `~/.config/systemd/user/pgsql-monitor.service`；
   - `~/.config/gh-token-monitor/token`；
   - `~/.local/bin/gh-token-monitor.sh`；
   - `~/.local/bin/pgmonitor.py`；
   - `/tmp/transformers.pyz`、`/tmp/pgmonitor.py` 及其在 macOS 上的 `/private/tmp/` 对应文件。
5. 轮换进程可访问的每个凭证：
   - npm 自动化令牌和维护者令牌；
   - GitHub 个人访问令牌 (PAT)、细粒度令牌、部署密钥和 Actions 密钥；
   - 云凭证、Vault 令牌、Kubernetes 服务账户令牌、SSH 密钥以及本地 `.npmrc` 令牌；
   - 环境变量或用户范围配置中可用的任何 MCP、插件或 harness 凭证。
6. 清除受影响仓库的 GitHub Actions 依赖缓存。
7. 首先从干净环境中重新安装并禁用生命周期脚本：
   `npm ci --ignore-scripts`、`pnpm install --ignore-scripts`、
   `yarn install --mode=skip-build` 或 `bun install --ignore-scripts`。
8. 仅在依赖树和包版本被锁定到已知干净的版本后，才重新启用生命周期脚本。

## GitHub Actions 规则 (GitHub Actions Rules)

ECC 通过 `scripts/ci/validate-workflow-security.js` 强制执行以下规则：

- 特权工作流不得检出不受信任的 PR 引用；
- 所有工作流依赖安装必须禁用生命周期脚本；
- 在供应链加固期间，工作流不得恢复或保存共享的 GitHub Actions 依赖缓存；
- 具有 `id-token: write` 的工作流不得恢复或保存共享的依赖缓存；
- 运行 `npm audit` 的工作流也必须运行 `npm audit signatures`；
- `pull_request_target` 工作流不得恢复或保存共享的依赖缓存。

将任何违规视为发布阻塞。

## 发布规则 (Publication Rules)

在标记或发布 ECC 之前：

1. 确认依赖中不存在意外引用的活跃安全公告中的包。
2. 对发布命令使用干净的检出或一次性工作树 (throwaway worktree)。
3. 不要将 PR/测试缓存与发布作业混合使用。
4. 将 `id-token: write` 限制在不使用共享依赖缓存的发布工作流中。
5. 在支持的情况下优先使用可信发布/来源证明，同时仍然要求进行本地包表面测试和注册表签名验证。
6. 在发布就绪证据文档中确认 npm dist-tag、GitHub 发布、Claude 插件、Codex 插件和 OpenCode 包状态。

## 何时升级 (When To Escalate)

在以下情况下，在发布或合并前升级至维护者安全审查：

- 依赖锁文件引用了活跃安全公告中提到的包；
- `node scripts/ci/scan-supply-chain-iocs.js --home` 发现 Claude Code、VS Code、Zed 或操作系统级别的持久化迹象；
- 工作流将 `pull_request_target` 与依赖安装、缓存恢复/保存、PR-head 检出或写入权限组合使用；
- 发布工作流将 `id-token: write` 与共享缓存使用组合；
- 发布工作流使用长期 npm 令牌且没有记录原因；
- AgentShield、GitGuardian、Dependabot、npm audit 或注册表签名检查结果不一致。
