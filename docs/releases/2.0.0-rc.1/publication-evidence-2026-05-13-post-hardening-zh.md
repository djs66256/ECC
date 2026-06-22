# ECC v2.0.0-rc.1 发布证据 —— 2026-05-13 加固后 (Post-Hardening)

本文档仅为发布就绪性证据。它不会创建 GitHub Release、npm 发布、插件标签、市场提交或公告帖子。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游 main 基准 (Upstream main base) | `209abd403b7eaa968c6d4fa67be82e04b55706d6` |
| 证据分支 (Evidence branch) | `docs/post-hardening-release-evidence-20260513` |
| 证据范围 (Evidence scope) | PR #1850 和 PR #1851 之后的当前 `main` 分支 |
| Git 远程仓库 (Git remote) | `https://github.com/affaan-m/everything-claude-code.git` |
| 本地状态说明 (Local status caveat) | 工作树包含不相关的未跟踪目录 `docs/drafts/` |

实际的发布操作者应在最终发布提交上以干净的工作区重复这些检查，然后再进行发布。

## 队列与发布状态 (Queue And Release State)

| 维度 | 命令 | 结果 |
| --- | --- | --- |
| GitHub PR 与 Issue | `gh pr list` / `gh issue list` 覆盖 trunk、AgentShield 和 JARVIS | 可访问的 `affaan-m` 仓库上有 0 个开放的 PR 和 0 个开放的 Issue |
| Trunk 讨论 | `affaan-m/everything-claude-code` 的 GraphQL 讨论计数 | 0 个开放的讨论 |
| Dependabot 告警 | trunk、AgentShield 和 JARVIS 的 Dependabot 告警 API | 0 个开放的告警 |
| 发布状态 | `gh release view v2.0.0-rc.1` | 尚未创建；发布仍须审批 |

ECC-Tools 组织仓库的计数在本轮检查中未通过当前 GraphQL Token 重新验证，因为该 Token 无法解析这些组织仓库。前一轮 #42 后的本地 checkout 交接记录显示两个 ECC-Tools 仓库均为 0 个开放 PR 和 0 个开放 Issue。

## 自上一份证据以来已落地的加固措施 (Hardening Landed Since Previous Evidence)

| PR | 合并提交 (Merge commit) | 证据 |
| --- | --- | --- |
| #1850 | `248673271455e9dc85b8add2a6ab76107b718639` | 从只读分析器 Agent 及其中文副本中移除了 `Bash` 工具权限；AgentShield 在该维度上的高危发现从 21 降至 18，且无新增高危发现 |
| #1851 | `209abd403b7eaa968c6d4fa67be82e04b55706d6` | 在具有写入权限的工作流中禁用了 `actions/checkout` 的凭据持久化，并添加了一条工作流安全验证规则以保持该防护措施 |

## 必需的命令证据 (Required Command Evidence)

| 证据 | 命令 | 结果 |
| --- | --- | --- |
| 框架审计 (Harness audit) | `npm run harness:audit -- --format json` | `overall_score: 70`, `max_score: 70`，无待处理操作 |
| 适配器评分卡 (Adapter scorecard) | `npm run harness:adapters -- --check` | `Harness Adapter Compliance: PASS`；共 11 个适配器 |
| 可观测性就绪 (Observability readiness) | `npm run observability:ready -- --format json` | `overall_score: 21`, `max_score: 21`, `ready: true`，无待处理操作；包含发布安全 3/3 |
| 工作流安全验证器 (Workflow security validator) | `node scripts/ci/validate-workflow-security.js` | 验证了 7 个工作流文件 |
| 工作流验证器测试 | `node tests/ci/validate-workflow-security.test.js` | 通过 14/14 |
| 发布面 (Release surface) | `node tests/docs/ecc2-release-surface.test.js` | 通过 18/18 |
| 包面 (Package surface) | `node tests/scripts/npm-publish-surface.test.js` | 通过 2/2 |
| 根测试套件 (Root suite) | `node tests/run-all.js` | 通过 2381/2381，0 失败 |
| Markdown 检查 | `npx markdownlint-cli '**/*.md' --ignore node_modules --ignore docs/drafts` | 通过 |
| Rust 面 (Rust surface) | `cd ecc2 && cargo test` | 通过 462/462；仅有未使用函数/字段的警告 |
| GitGuardian 安全检查 | 加固后安全 PR 的 GitHub 检查 | 合并前已通过 |

## 供应链证据 (Supply-Chain Evidence)

| 维度 | 命令或检查 | 结果 |
| --- | --- | --- |
| 本地 npm 漏洞审计 (Local npm vulnerability audit) | `npm audit --json` | 0 个漏洞 |
| 本地 npm 签名审计 (Local npm signature audit) | `npm audit signatures` | 241 个已验证的注册表签名和 30 个已验证的证明 (attestations) |
| Rust 安全建议审计 (Rust advisory audit) | `cd ecc2 && cargo audit -q` | 静默通过 |
| TanStack / Mini Shai-Hulud IOC 检查 | 搜索受影响包命名空间、负载文件名及已知提交标记 | 无运行时或锁文件依赖受影响包；无蠕虫 IOC 匹配 |
| GitGuardian 安全检查 | 加固后安全 PR 的 GitHub 检查 | 合并前已通过 |

## 外部安全建议映射 (External Advisory Mapping)

2026 年 5 月的 TanStack 事件通过三类工作流映射到 ECC 的发布风险：

- `pull_request_target` 工作流执行或 checkout 不受信任的 PR 代码；
- 共享依赖缓存跨越 fork、base 和发布工作流的信任边界；
- 具有可写 Token 或 OIDC Token 的发布任务暴露给后续进程执行。

ECC 当前的防护措施通过这些方式覆盖了上述类别：

- 在 `workflow_run` 和 `pull_request_target` 工作流中拒绝不受信任的 checkout 引用；
- 在 `pull_request_target` 和 `id-token: write` 工作流中拒绝共享缓存；
- 在工作流运行 `npm audit` 时强制要求 `npm audit signatures`；
- 在具有写入权限的工作流中强制要求 `npm ci --ignore-scripts`；
- 在具有写入权限的工作流的 `actions/checkout` 中强制设置 `persist-credentials: false`。

## 仍需审批或外部操作的阻塞项 (Blockers Still Requiring Approval Or External Action)

- 创建或验证 GitHub 预发布 (prerelease) `v2.0.0-rc.1`。
- 使用 npm 分发标签 (dist-tag) `next` 发布 `ecc-universal@2.0.0-rc.1`。
- 仅在获得明确批准后创建并推送 Claude 插件标签。
- 确认实时 Claude/Codex/OpenCode 市场提交通道，或记录手动提交负责人及状态。
- 在发布文案中使用 ECC Tools 计费/应用/市场声明前，先进行验证。
- 在发布、包和插件 URL 就绪后，使用实时链接更新公告文案。
