# ECC v2.0.0-rc.1 版本命名与插件发布清单 (Release Name And Plugin Publication Checklist)

快照日期：2026-05-18。规范仓库决定于 2026-05-19 在公开仓库更名为 `affaan-m/ECC` 后刷新；发布/包状态于 2026-05-26 在 GitHub 预发布和 npm `next` 回读成功后刷新。

本清单是版本命名、包发布以及 Claude/Codex 插件分发的操作关口。它本身不是发布操作。请在创建标签、发布 npm、提交市场表单或发布公告之前，从确切的发布提交运行此清单。

## 已确定的 rc.1 决策 (Fixed rc.1 Decision)

以 **ECC** 名称发布 `v2.0.0-rc.1`。

- 保持 GitHub 仓库为 `affaan-m/ECC`。
- 保持 npm 包名为 `ecc-universal`。
- 保持 Claude 和 Codex 插件标识 (slug) 为 `ecc`。
- 在 `next` 分发标签 (dist-tag) 上发布 npm 预发布版本，而非 `latest`。
- 在 rc.1 之前不要将 npm 包重命名为 `ecc` 或 `@affaan-m/ecc`。
- 将 `affaan-m/ECC` 作为 rc.1 和 GA 正式版发布的规范公开仓库。

原因：

- `ecc-universal` 是当前有效的安装和包表面。
- `ecc` 在 npm 上已被一个不相关的椭圆曲线包占用。
- `@affaan-m/ecc` 在 npm 上未被认领，但需要制定迁移计划。
- `affaan-m/ECC` 现在是实时的公开 GitHub 仓库。
- Claude 和 Codex 已经将所需的简短命名空间暴露为 `ecc`。

## 当前表面证据 (Current Surface Evidence)

| 表面 (Surface) | 当前值 (Current value) | 证据命令 (Evidence command) | 当前结果 (Current result) | 发布动作 (Release action) |
| --- | --- | --- | --- | --- |
| Git 提交 (Git commit) | `67e63e63f9bfd074bd6a21bf6bac71f3dfefa58b` | `git rev-parse HEAD` | 在此 ITO-46 证据刷新前从干净的 `main` 分支记录 | 从最终发布提交重新运行 |
| GitHub 仓库 | `affaan-m/ECC` | `git remote get-url origin` | `https://github.com/affaan-m/ECC.git` | 为 rc.1 和 GA 保留 |
| npm 包 | 本地 `ecc-universal@2.0.0-rc.1` 和注册表 `next`，注册表 `latest` 为 `1.10.0` | `node -p "require('./package.json').name + '@' + require('./package.json').version"` 和 `npm view ecc-universal name version dist-tags --json` | 本地 rc.1 已就绪；注册表 `next` 指向 `2.0.0-rc.1`；`latest` 仍为 `1.10.0` | 将 rc.1 保留在 `next` 上；在 GA 批准前不要移到 `latest` |
| 精确 npm 短名称 | `ecc` | `npm view ecc name version description repository.url --json` | 已被不相关的 `ecc@0.0.2` 占用 | 不要使用 |
| 作用域 npm 短名称 (Scoped npm short name) | `@affaan-m/ecc` | `npm view @affaan-m/ecc name version --json` | 404 | 仅在制定迁移计划后作为候选 |
| Claude 插件 | `ecc@2.0.0-rc.1` | `claude plugin validate .claude-plugin/plugin.json`；`claude plugin validate .`；`claude plugin tag .claude-plugin --dry-run` | 在 Claude Code `2.1.143` 上验证通过；完整插件验证有一个预期的根 `CLAUDE.md` 上下文警告；试运行 (dry run) 将创建 `ecc--v2.0.0-rc.1` | 从最终提交再次运行试运行标签，然后仅在批准后打标签/推送 |
| Claude 市场 (Claude marketplace) | `.claude-plugin/marketplace.json` | `claude plugin marketplace add --help`；Anthropic 插件市场文档 | 支持 GitHub 仓库、git URL、远程市场 JSON 和本地路径市场来源 | 在最终证据后验证标签后的市场安装/更新路径 |
| Codex 插件 | `ecc@2.0.0-rc.1` | `node tests/plugin-manifest.test.js`；`codex plugin marketplace add --help`；OpenAI Codex 插件文档 | 插件清单 54/54 全部通过；在 Codex CLI `0.131.0` 上本地和 GitHub 引用仓库市场冒烟测试通过 | 为 rc.1 使用仓库市场；在 OpenAI 发布路径可用前不要认领官方目录列表 |
| OpenCode 包 | `ecc-universal@2.0.0-rc.1` | `node -p "require('./.opencode/package.json').name + '@' + require('./.opencode/package.json').version"` | 与 rc.1 包标识一致 | 跟随 npm 包发布 |
| 计费声明 (Billing claim) | ECC Tools 选定目标计费证据已就绪 | ECC Tools 计费关口和市场账户回读 | 5月20日选定目标回读和实时选定目标公告关口已通过，`announcementGateReady: true`；在公告前立即重复执行 | 在最终版本/插件/实时 URL 批准全部绿灯前不要宣布原生支付 |

## 必需关口 (Required Gate)

从最终发布提交运行这些检查，并将精确输出粘贴到一个新的 `publication-evidence-YYYY-MM-DD.md` 文件中，然后再执行发布操作：

```bash
git status --short --branch
git rev-parse HEAD
git remote get-url origin
npm view ecc name version description repository.url --json
npm view @affaan-m/ecc name version --json
npm view ecc-universal name version dist-tags --json
node tests/plugin-manifest.test.js
node tests/docs/ecc2-release-surface.test.js
claude plugin validate .claude-plugin/plugin.json
claude plugin tag .claude-plugin --dry-run
codex plugin marketplace add --help
HOME="$(mktemp -d)" codex plugin marketplace add ./
HOME="$(mktemp -d)" codex plugin marketplace add affaan-m/ECC --ref "$(git rev-parse HEAD)"
npm pack --dry-run --json
npm publish --tag next --dry-run
npm run build:opencode
npm run preview-pack:smoke
npm run release:approval-gate -- --format json
```

如果发布机器上某个命令不可用，请记录确切的错误，并保持相关发布操作处于阻塞状态。

## 发布顺序 (Publication Order)

| 步骤 | 操作 (Action) | 必需证据 (Required evidence) | 停止条件 (Stop condition) |
| --- | --- | --- | --- |
| 1 | 冻结名称和版本 | Package、Claude 插件、Codex 插件、OpenCode 包、`VERSION` 和发布文档全部显示 `2.0.0-rc.1` | 任何 `preview`/`rc.1` 不一致 |
| 2 | 验证干净的发布分支 | `git status --short --branch` 仅显示预期的发布提交，无无关漂移 | 任何未解释的脏文件 |
| 3 | 验证包和插件清单 | `node tests/plugin-manifest.test.js` 和 `node tests/docs/ecc2-release-surface.test.js` 通过 | 清单或发布表面测试失败 |
| 4 | 试运行包表面 | `npm pack --dry-run --json`；`npm publish --tag next --dry-run` | 缺少文件、错误的分发标签或发布试运行失败 |
| 5 | 试运行 Claude 分发 | `claude plugin validate`；`claude plugin tag .claude-plugin --dry-run`；市场来源/帮助证据 | 验证、标签或安装冒烟测试失败 |
| 6 | 验证 Codex 仓库市场 | `codex plugin marketplace add --help`；临时主目录本地和 GitHub 引用仓库市场添加冒烟测试；OpenAI 官方目录状态已记录 | 缺少仓库市场或未验证的官方目录状态 |
| 7 | 验证 OpenCode 包 | `npm run build:opencode` | 构建失败 |
| 8 | 重新生成发布 URL 账本 | 实时和批准关口 URL 在 `release-url-ledger-YYYY-MM-DD.md` 中分离 | 占位符、私有 URL 或公告 URL 漂移 |
| 9 | 验证 GitHub 预发布 | `gh release view v2.0.0-rc.1 --json tagName,url,isPrerelease` | 缺少 URL 或错误的预发布标志 |
| 10 | 验证 npm rc | `npm view ecc-universal version dist-tags --json` 显示 rc.1 在 `next` 上，latest 仍在 GA/稳定版 | rc.1 落入 `latest` 或注册表输出不清晰 |
| 11 | 发布/插件提交 | Claude 官方提交和 Codex 仓库市场证据已记录 | 表单未提交、列表不可见或文档状态已变更 |
| 12 | 公告 | X、LinkedIn、GitHub 发布和长文稿使用最终的实时 URL | 任何最终 URL 仍在待定状态 |

## 禁止继续 (Do Not Proceed)

- 在从最终发布提交捕获 `npm pack --dry-run --json` 之前，不要发布额外的 npm 构建。
- 在从最终发布提交通过 `claude plugin tag .claude-plugin --dry-run` 之前，不要创建或推送 Claude 插件标签。
- 除非 OpenAI 记录了公开提交路径或确认插件已列入目录，否则不要认领官方的 Codex 插件目录列表 (Codex Plugin Directory) 列表。
- 在 ECC Tools 实时市场账户回读返回就绪状态之前，不要宣布计费、市场或原生支付功能。
- 在 rc.1 发布并制定迁移指南将旧安装名称映射到新名称之前，不要重命名 npm 包。
- 在任何必需的插件、视频、计费或出站 URL 仍处于批准关口状态时，不要发布社交媒体文案。

## 外部分发来源 (External Distribution Sources)

- Anthropic Claude Code 插件文档：`https://code.claude.com/docs/en/plugins`
- Anthropic Claude Code 市场文档：`https://code.claude.com/docs/en/plugin-marketplaces`
- OpenAI Codex 插件文档：`https://developers.openai.com/codex/plugins/build#add-a-marketplace-from-the-cli`

截至此快照，Anthropic 记录了通过 GitHub、git URL、远程市场 JSON 和本地路径来源的自托管市场分发方式。OpenAI 记录了 Codex 的仓库/个人市场分发方式，并描述了一个官方插件目录 (Plugin Directory)，但 ECC 在此轮中尚未提交或获得官方目录列表。
