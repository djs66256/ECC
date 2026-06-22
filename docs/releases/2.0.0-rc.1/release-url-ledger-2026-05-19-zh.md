# ECC v2.0.0-rc.1 Release URL Ledger（发布 URL 登记簿）

此登记簿将已公开的链接与仅在剩余的审批门控（approval-gated）插件（plugin）、视频（video）、计费（billing）和公告（announcement）步骤完成后才生效的链接区分开来。在发布任何公开公告之前，请从最终发布提交重新生成此登记簿。

于 2026-05-26 在 GitHub prerelease（预发布）和 npm 的 `next` 包回读成功后刷新。剩余的插件、视频、计费和对外发布渠道必须在发布前从确切的发布提交进行检查。

## 现已生效 (Live Now)

| 渠道 | URL | 验证方式 |
| --- | --- | --- |
| 仓库 | <https://github.com/affaan-m/ECC> | `git remote get-url origin` 返回 `https://github.com/affaan-m/ECC.git` |
| GitHub prerelease URL（预发布地址） | <https://github.com/affaan-m/ECC/releases/tag/v2.0.0-rc.1> | `gh release view v2.0.0-rc.1 --repo affaan-m/ECC --json tagName,url,isPrerelease,isDraft,publishedAt` 返回 prerelease 为 `true`，draft 为 `false`，publishedAt 为 `2026-05-25T18:29:31Z` |
| Release pack（发布包）文件夹 | <https://github.com/affaan-m/ECC/tree/main/docs/releases/2.0.0-rc.1> | 树内发布包 |
| Release notes（发布说明）草稿 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/release-notes.md> | 树内发布副本 |
| Hermes 设置指南 | <https://github.com/affaan-m/ECC/blob/main/docs/HERMES-SETUP.md> | 树内经过清理的 Hermes 指南 |
| 5 月 19 日证据快照 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/publication-evidence-2026-05-19.md> | 当前最强的身份验证、视频、增长和 CI 就绪度证据 |
| 5 月 18 日证据快照 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/publication-evidence-2026-05-18.md> | 之前的供应链和发布路径就绪度证据 |
| 5 月 18 日运维仪表板 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-18.md> | 之前的 prompt-to-artifact（从提示到产物）仪表板 |
| 5 月 19 日运维仪表板 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-19.md> | 之前的 prompt-to-artifact 仪表板，包含超增长（hypergrowth）、视频和对外（outbound）通道 |
| 5 月 20 日运维仪表板 | <https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-20.md> | 当前的 prompt-to-artifact 仪表板，包含 Marketplace Pro 发布门控同步 |
| npm 包页面 | <https://www.npmjs.com/package/ecc-universal> | `npm view ecc-universal name version dist-tags versions --json` 返回 `latest: 1.10.0`，`next: 2.0.0-rc.1`，且 `versions` 中包含 `2.0.0-rc.1` |
| npm rc 包地址 | <https://www.npmjs.com/package/ecc-universal/v/2.0.0-rc.1> | `npm view ecc-universal@2.0.0-rc.1 name version dist.tarball dist.integrity time --json` 返回版本 `2.0.0-rc.1`，tarball `https://registry.npmjs.org/ecc-universal/-/ecc-universal-2.0.0-rc.1.tgz`，发布时间 `2026-05-26T00:36:22.940Z` |
| Codex  marketplace（市场）CLI 文档 | <https://developers.openai.com/codex/cli/reference#codex-plugin-marketplace> | 官方文档列出 `codex plugin marketplace add` 支持 GitHub 简写、Git URL、SSH URL 和本地 marketplace 根目录 |
| Codex 官方 Plugin Directory（插件目录）状态 | <https://developers.openai.com/codex/plugins/build#publish-official-public-plugins> | 官方文档称公共 Plugin Directory 发布和自助管理即将推出 |

## 审批门控 URL (Approval-Gated URLs)

| 渠道 | 预期 URL 或命令 | 使用前门控 |
| --- | --- | --- |
| Claude 插件标签 | `claude plugin tag .claude-plugin --dry-run`，批准后执行正式标签 | 干净的发布提交及插件标签/推送审批 |
| Codex 仓库 marketplace 安装 | `codex plugin marketplace add affaan-m/ECC --ref v2.0.0-rc.1` | GitHub 标签必须存在；官方 Plugin Directory 提交流程保持独立 |
| ECC Tools 原生支付公告 | ECC Tools Marketplace/App URL 加上选定目标的计费就绪度回读（通过 operator bearer 路径） | 2026-05-20 时，Marketplace 管理的选定目标返回 `announcementGate.ready === true`；在发布前立即重复检查 |
| 公开公告 | X、LinkedIn、GitHub release 以及长文 URL | 剩余的插件、视频和计费 URL 必须可解析或明确标记为受阻；确切的对外文案仍需负责人批准 |

## 发布前检查 (Pre-Post Check)

在发布前立即运行以下命令：

```bash
git status --short --branch
gh release view v2.0.0-rc.1 --repo affaan-m/ECC --json tagName,url,isPrerelease
npm view ecc-universal name version dist-tags --json
npm view ecc-universal@2.0.0-rc.1 name version dist.tarball dist.integrity time --json
codex plugin marketplace add --help
rg -n "TODO|TBD|PLACEHOLDER" docs/releases/2.0.0-rc.1
npm run preview-pack:smoke
npm run release:approval-gate -- --format json
```

在剩余审批门控 URL 从干净的发布提交解析成功之前，不得声称插件传播、官方 Codex Plugin Directory 收录、视频上传、ECC Tools 计费/原生支付或最终对外发布就绪。
