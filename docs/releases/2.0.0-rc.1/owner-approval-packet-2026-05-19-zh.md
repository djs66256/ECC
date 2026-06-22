# ECC v2.0.0-rc.1 所有者审批文件包

快照日期：2026-05-19。

此文件包是 rc.1 公开发布前的最终人工决策单。它本身不会发布任何内容。在从目标发布提交重新运行最终证据命令后，使用它来批准、推迟或阻止每项发布操作。

此文件包所依据的干净证据基线的源提交：
`9819626459a662773be7d0b1c18d82c1316b8c36`。

## 当前证据

| 证据项 | 当前记录状态 | 批准前需重跑 |
| --- | --- | --- |
| 平台审计 | 就绪 true，0 个开放 PR，0 个开放 issue，0 个讨论缺口，0 个脏文件 | 是 |
| 预览包冒烟测试 | 就绪 true，摘要 `531328aaaa53`，5/5 检查通过 | 是 |
| 发布批准门控 | 就绪 false，摘要 `ef8f49f727b7`，4/6 检查通过；所有者决策和实时 URL 回读待处理 | 是 |
| GitHub 预发布 | 位于 <https://github.com/affaan-m/ECC/releases/tag/v2.0.0-rc.1>；预发布 true，草稿 false，发布时间 `2026-05-25T18:29:31Z` | 是 |
| npm `next` 发布 | 位于 <https://www.npmjs.com/package/ecc-universal/v/2.0.0-rc.1>；`next` 指向 `2.0.0-rc.1`，`latest` 保持 `1.10.0` | 是 |
| 视频套件 | 就绪 true，15/15 源素材，13/13 套件产物，12/12 发布候选 | 是 |
| 发布面测试 | 在 5 月 26 日 URL/包刷新后 28/28 通过 | 是 |
| 完整本地测试套件 | 在 PR #2013 合并前 2568/2568 通过；在 PR #2011 合并前焦点 GateGuard 回归测试再次以 91/91 通过 | 是 |
| GitHub CI | PR #1998、PR #1999、PR #2000、PR #2001、PR #2002、PR #2004、PR #2008、PR #2006 合并后的 `main`、PR #2009、PR #2009 后的 `main`、PR #2011 后的 `main` 以及 PR #2013 后的 `main` 全部在必要检查通过后合并或推进 | 验证当前 head |

## 决策登记表

| 决策 | 批准 / 推迟 / 阻止 | 需要先有证据 | 备注 |
| --- | --- | --- | --- |
| GitHub 预发布 | 批准 | 实时预发布回读 | 位于 <https://github.com/affaan-m/ECC/releases/tag/v2.0.0-rc.1>。其余插件/视频/计费 URL 仍受批准门控。 |
| npm `next` 发布 | 批准 | `npm pack --dry-run`、`npm publish --tag next`、注册表 dist-tag 回读 | `ecc-universal@2.0.0-rc.1` 已发布至 `next`；在 rc.1 期间 `latest` 保持 `1.10.0`。 |
| Claude 插件标签 | 推迟 | `claude plugin validate .claude-plugin/plugin.json`、`claude plugin tag .claude-plugin --dry-run` | 仅在发布批准后创建并推送真实标签。 |
| Codex 仓库市场 | 推迟 | temp-home 市场添加冒烟测试和当前官方插件目录状态 | 仅声明仓库市场分发；在没有列表证据的情况下，不声明官方插件目录列表。 |
| ECC Tools 计费条款 | 推迟 | 目标账户的实时就绪回读以及计费/产品状态 | 在门控上线之前，不要宣布原生支付或 Marketplace 托管的 Pro。 |
| 视频上传 | 推迟 | 所有者选择主要发布剪辑加短视频片段，自评保持干净 | 仅上传批准的剪辑；保留可编辑的时间线/项目输出。 |
| X、LinkedIn、GitHub Discussion、长文 | 推迟 | 实时发布、npm、插件、视频和计费 URL 账本更新 | 个人账户帖子和对外文案需要明确批准。 |
| 赞助商、合作伙伴、咨询、会议、播客外联 | 推迟 | 最终公开 URL 加上所有者批准的对外文案 | 在所有者批准确切批次之前，不要发送草稿。 |

## 最终 URL 填写

在批准的发布操作完成后，更新以下发布面：

| 发布面 | 最终值来源 | 更新目标 |
| --- | --- | --- |
| GitHub 预发布 URL | `gh release view v2.0.0-rc.1 --repo affaan-m/ECC --json url` | 发布说明、URL 账本、社交文案 |
| npm rc 包 URL | `npm view ecc-universal@2.0.0-rc.1 name version dist.tarball dist.integrity time --json` | URL 账本、快速入门、发布说明 |
| Claude 插件标签 URL | 推送的 `ecc--v2.0.0-rc.1` 标签或市场回读 | URL 账本、插件文档、发布说明 |
| Codex 仓库市场证据 | temp-home `codex plugin marketplace add <local-checkout>` 回读 | URL 账本、发布就绪状态 |
| 主要发布视频 URL | 已上传的所有者批准的主要发布视频 | GitHub 发布、X、LinkedIn、长文 |
| 短视频片段 URL | 已上传的已批准剪辑 | X 推文串、LinkedIn、合作伙伴/赞助商/演讲包 |
| ECC Tools 计费/就绪 URL | 实时就绪回读或明确的阻止状态 | 赞助商文案、Pro 文案、发布说明 |

## 最终证据命令

在批准发布前，从确切的发布提交运行以下命令：

```bash
git status --short --branch
node scripts/platform-audit.js --json
npm run preview-pack:smoke -- --format json
npm run release:approval-gate -- --format json
npm run release:video-suite -- --format json
npm run harness:adapter -- --check
npm run harness:audit -- --format json
npm run observability:ready
npm run security:ioc-scan
npm audit --audit-level=moderate
npm audit signatures
node tests/docs/ecc2-release-surface.test.js
node tests/hooks/gateguard-fact-force.test.js
node tests/run-all.js
cd ecc2 && cargo test
```

## 批准文本

使用简短、明确的批准语句。示例：

```text
Approved for rc.1 GitHub prerelease, npm next publish, Claude plugin tag, and
release announcement after the final evidence commands pass from commit <sha>.
Video uploads approved for <primary-video> and <shorts-list>.
Outbound sponsor, partner, consulting, conference, and podcast messages remain
blocked until I approve the exact batch.
```

## 请勿批准的情况

- 最终分支存在脏文件或不再匹配目标发布提交。
- 任何必需的证据命令失败或在没有书面推迟说明的情况下被跳过。
- 发布文案在回读确认存在之前声称已上线计费、插件市场传播、npm `next` 或官方 Codex 插件目录列表。
- 公告文案包含过期 URL、私有路径或未解决的实时链接决策。
- 选定的视频剪辑存在黑帧、缺少音频、过期 URL、薄弱的产品证明或未经审阅的字幕。
- 对外发布的批次未经逐字逐句的审核确认与发送内容一致。

单独的此文件包本身不授权任何对外电子邮件、个人账户帖子、包发布、插件标签或计费公告。
