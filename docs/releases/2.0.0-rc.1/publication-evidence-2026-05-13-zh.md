# ECC v2.0.0-rc.1 发布证据 - 2026-05-13

本文档仅为发布就绪证据。它不会创建 GitHub Release、npm 发布、插件标签、市场提交或公告文章。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游 main 分支基准 | `797f283036904128bb1b348ae62019eb9f08cf39` |
| 证据分支 | `docs/release-readiness-20260513` |
| 证据范围 | PR #1846 之后的当前 `main`，加上仅针对 zh-CN CLAUDE 文档列表标记规范化的 markdownlint 修复 |
| Git 远程仓库 | `https://github.com/affaan-m/everything-claude-code.git` |
| 本地状态说明 | 工作树存在不相关的未跟踪目录 `docs/drafts/` |

实际发布操作者应从最终发布提交处使用干净的检出重复这些检查，然后再进行发布。

## 队列与发布状态 (Queue And Release State)

| 表面 | 命令 | 结果 |
| --- | --- | --- |
| GitHub PR 与 Issue | 跨 trunk、AgentShield、JARVIS、ECC-Tools、ECC-website 执行 `gh pr list` / `gh issue list` | 受跟踪仓库中 0 个开放 PR 和 0 个开放 Issue |
| 主干讨论 | 针对 `affaan-m/everything-claude-code` 的 GraphQL 讨论扫描 | 最近 100 个讨论已关闭；未发现未关闭的讨论积压 |
| npm audit 签名门禁 | PR #1846 | 已合并为 `797f283`；运行 `npm audit` 的工作流现在需要使用 `npm audit signatures` |

## 必需命令证据 (Required Command Evidence)

| 证据 | 命令 | 结果 |
| --- | --- | --- |
| 工具链审计 (Harness audit) | `npm run harness:audit -- --format json` | `overall_score: 70`，`max_score: 70`，无待处理操作 |
| 适配器评估卡 (Adapter scorecard) | `npm run harness:adapters -- --check` | `Harness Adapter Compliance: PASS`；11 个适配器 |
| 可观测性就绪 (Observability readiness) | `npm run observability:ready -- --format json` | `overall_score: 16`，`max_score: 16`，`ready: true`，无待处理操作 |
| 根测试套件 | `node tests/run-all.js` | `2376` 通过，`0` 失败 |
| Markdown 代码检查 | `npx markdownlint-cli '**/*.md' --ignore node_modules` | 通过；将两个 zh-CN CLAUDE 文档中的星号项目符号规范化为短横线项目符号后通过 |
| 包表面 (Package surface) | `node tests/scripts/npm-publish-surface.test.js` | 通过 `2/2`；包表面仍排除 Python 字节码/缓存工件 |
| 发布表面 (Release surface) | `node tests/docs/ecc2-release-surface.test.js` | 通过 `18/18` |
| Rust 表面 (Rust surface) | `cd ecc2 && cargo test` | 通过 `462/462`；仅存在未使用函数/字段的警告 |

## 安全门禁证据 (Security Gate Evidence)

| 表面 | 命令或检查 | 结果 |
| --- | --- | --- |
| 本地 npm 签名审计 | PR #1846 之前执行 `npm audit signatures` | 241 个已验证的注册表签名和 30 个已验证的证明 |
| 本地 npm 漏洞审计 | PR #1846 之前执行 `npm audit --audit-level=high` | 0 个漏洞 |
| 工作流安全验证器 | `node scripts/ci/validate-workflow-security.js` | 已验证 7 个工作流文件 |
| 工作流验证器测试 | `node tests/ci/validate-workflow-security.test.js` | 通过 `11/11`，包括新的签名门禁用例 |
| #1846 的 GitHub CI | 当前 HEAD PR 检查 | 完整的操作系统/包管理器矩阵通过，包括 `windows-latest / Node 18.x / pnpm` |

## 仍需批准或外部行动的阻塞项 (Blockers Still Requiring Approval Or External Action)

- 创建或验证 GitHub 预发布 `v2.0.0-rc.1`。
- 使用 npm dist-tag `next` 发布 `ecc-universal@2.0.0-rc.1`。
- 仅在获得明确批准后创建并推送 Claude 插件标签。
- 确认实时的 Claude/Codex/OpenCode 市场提交流程，或记录手动提交负责人及状态。
- 在将 ECC Tools 计费/应用/市场声明用于发布文案前进行验证。
- 在发布及包/插件 URL 存在后，使用实时 URL 更新公告文案。
