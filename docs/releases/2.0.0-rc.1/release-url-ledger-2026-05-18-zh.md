# ECC v2.0.0-rc.1 发布 URL 台账 (Release URL Ledger)

本台账将已公开的链接与需经审批门控的发布、打包、插件及公告步骤完成后方可生效的链接加以区分。在发布任何公开公告之前，请基于最终的发布提交重新生成此台账。

捕获自源快照 (source snapshot)
`81fca2cea6f1399c52c8faa70f9a17e42f0bd447`，日期为 2026-05-18。本台账文件可在其所描述的凭证快照之后，通过后续仅文档刷新的方式提交。

## 现已生效 (Live Now)

| 表面 (Surface) | URL | 验证方式 (Verification) |
| --- | --- | --- |
| 仓库 (Repository) | <https://github.com/affaan-m/everything-claude-code> | `git remote get-url origin` |
| 证据源提交 (Evidence source commit) | <https://github.com/affaan-m/everything-claude-code/commit/81fca2cea6f1399c52c8faa70f9a17e42f0bd447> | `git rev-parse HEAD` 于证据捕获时 |
| 发布包文件夹 (Release pack folder) | <https://github.com/affaan-m/everything-claude-code/tree/main/docs/releases/2.0.0-rc.1> | 发布包证据捕获自 `81fca2ce` |
| 发布说明草案 (Release notes draft) | <https://github.com/affaan-m/everything-claude-code/blob/main/docs/releases/2.0.0-rc.1/release-notes.md> | 仓库内发布副本 |
| Hermes 设置指南 (Hermes setup guide) | <https://github.com/affaan-m/everything-claude-code/blob/main/docs/HERMES-SETUP.md> | 仓库内已脱敏的 Hermes 指南 |
| 5 月 18 日凭证快照 (May 18 evidence snapshot) | <https://github.com/affaan-m/everything-claude-code/blob/main/docs/releases/2.0.0-rc.1/publication-evidence-2026-05-18.md> | 当前最充分的就绪证据 |
| 5 月 18 日操作员仪表板 (May 18 operator dashboard) | <https://github.com/affaan-m/everything-claude-code/blob/main/docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-18.md> | 从提示到产物的仪表板 |
| 推送分支 CI (Pushed-head CI) | <https://github.com/affaan-m/everything-claude-code/actions/runs/26011460500> | CI 对 `81fca2ce` 通过了 37/37 个作业，包括供应链 IOC 扫描作业 |
| 最新供应链监控 (Latest Supply-Chain Watch) | <https://github.com/affaan-m/everything-claude-code/actions/runs/26010432490> | 供应链监控对 `25ac57ac` 通过；在发布前请从最终发布提交重新运行 |
| npm 包页面 (npm package page) | <https://www.npmjs.com/package/ecc-universal> | `npm view ecc-universal name version dist-tags --json` 返回 `latest: 1.10.0`；rc.1 尚未发布 |
| Codex 市场 CLI 文档 (Codex marketplace CLI docs) | <https://developers.openai.com/codex/cli/reference#codex-plugin-marketplace> | 官方文档列出 `codex plugin marketplace add` 支持 GitHub 简写、Git URL、SSH URL 和本地市场根目录 |
| Codex 官方插件目录状态 (Codex official Plugin Directory status) | <https://developers.openai.com/codex/plugins/build#publish-official-public-plugins> | 官方文档说明公共插件目录发布和自助管理功能即将推出 |

## 审批门控 URL (Approval-Gated URLs)

| 表面 (Surface) | 预期 URL 或命令 | 使用前门控 (Gate before use) |
| --- | --- | --- |
| GitHub 预发布 (GitHub prerelease) | <https://github.com/affaan-m/everything-claude-code/releases/tag/v2.0.0-rc.1> | `gh release view v2.0.0-rc.1 --repo affaan-m/everything-claude-code --json tagName,url,isPrerelease` 必须返回该预发布 |
| npm rc 包 (npm rc package) | <https://www.npmjs.com/package/ecc-universal/v/2.0.0-rc.1> | `npm publish --tag next` 审批以及发布后 `npm view ecc-universal dist-tags --json` 验证 |
| Claude 插件标签 (Claude plugin tag) | `claude plugin tag .claude-plugin --dry-run`，审批后执行正式标签 | 干净的发布提交及插件标签/推送审批 |
| Codex 仓库市场安装 (Codex repo marketplace install) | `codex plugin marketplace add affaan-m/everything-claude-code --ref v2.0.0-rc.1` | GitHub 标签必须存在；官方插件目录提交保持独立 |
| ECC Tools 原生支付公告 (ECC Tools native-payments announcement) | ECC Tools 市场/应用 URL 及计费就绪回读 | 市场管理的测试账户必须返回 `announcementGate.ready === true` |
| 公开公告 (Public announcements) | X、LinkedIn、GitHub 发布及长文 URL | GitHub 发布、npm、插件和计费 URL 必须首先可解析 |

## 发布前检查 (Pre-Post Check)

在发布之前立即运行以下命令：

```bash
git status --short --branch
gh release view v2.0.0-rc.1 --repo affaan-m/everything-claude-code --json tagName,url,isPrerelease
npm view ecc-universal name version dist-tags --json
codex plugin marketplace add --help
rg -n "TODO|TBD|PLACEHOLDER" docs/releases/2.0.0-rc.1
npm run preview-pack:smoke
```

在以上审批门控 URL 能够从一个干净的发布提交解析之前，请勿发布社交媒体或通知文案。
