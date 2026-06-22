# ECC v2.0.0-rc.1 发布证据 — 2026-05-12

**此为仅限空运行 (dry-run) 的发布证据。** 它不会创建 GitHub 正式版 (release)、npm 发布、插件标签、市场提交或公告帖子。

## 源提交

| 字段 | 证据 |
| --- | --- |
| 上游主分支基线 (Upstream main base) | `0598af70a51346bae34d987b9bed143386055967` |
| 证据分支 (Evidence branch) | `codex/release-publication-evidence` |
| 证据范围 (Evidence scope) | 包含此分支包健康检查和发布文档更新的工作树 |
| Git 远程 (Git remote) | `https://github.com/affaan-m/everything-claude-code.git` |
| 本地状态说明 (Local status caveat) | 工作树包含不相关的未跟踪 `docs/drafts/` 目录 |

实际的发布操作者应在发布前，从最终发布提交处使用干净签出 (clean checkout) 重复这些检查。

## 注册表及发布状态

| 发布面 | 命令 | 结果 |
| --- | --- | --- |
| GitHub 预发布版 (GitHub prerelease) | `gh release view v2.0.0-rc.1 --repo affaan-m/everything-claude-code --json tagName,url,isPrerelease` | `release not found` |
| npm 分发包标签 (npm dist-tags) | `npm view ecc-universal dist-tags --json` | `{ "latest": "1.10.0" }` |
| npm 包元数据 (npm package metadata) | `node -p "require('./package.json').name + '@' + require('./package.json').version"` | `ecc-universal@2.0.0-rc.1` |
| 产品标识 (Product identity) | `rg -n "Everything Claude Code" README.md CHANGELOG.md docs/releases/2.0.0-rc.1` | 在 README 和 rc.1 发布文档中均有呈现 |

## npm 空运行 (npm Dry Run)

首次打包 (pack) 过程发现 tarball 中包含了本地 Python 字节码缓存文件，原因是宽松的包 `files` 条目包括了未跟踪的本地 `__pycache__` 路径。本分支增加了显式的包文件排除规则及回归测试，确保如果包面 (package surface) 中出现 Python 字节码时 `npm pack` 会失败。

| 命令 | 结果 |
| --- | --- |
| `node tests/scripts/npm-publish-surface.test.js` | 通过 `2/2`；包含 Python 字节码排除断言 |
| `npm pack --dry-run --json` | `ecc-universal-2.0.0-rc.1.tgz`；`entryCount: 965`；`size: 1565968`；`unpackedSize: 4934637`；`hasBytecode: false` |
| `npm publish --tag next --dry-run --json` | 空运行目标为 npm 注册表，使用 `tag next`；`entryCount: 965`；`hasBytecode: false` |

临时安装冒烟测试 (temporary install smoke)：

| 命令 | 结果 |
| --- | --- |
| `npm pack --pack-destination /tmp/ecc-publication-smoke-dd9ud5 --json` | 已创建 `ecc-universal-2.0.0-rc.1.tgz`，用于本地安装冒烟测试 |
| `npm install --prefix /tmp/ecc-publication-smoke-dd9ud5 /tmp/ecc-publication-smoke-dd9ud5/ecc-universal-2.0.0-rc.1.tgz` | 新增 8 个包 |
| `node /tmp/ecc-publication-smoke-dd9ud5/node_modules/ecc-universal/scripts/ecc.js --help` | 输出了 ECC 选择性安装 CLI 帮助信息 |
| `node /tmp/ecc-publication-smoke-dd9ud5/node_modules/ecc-universal/scripts/catalog.js profiles --json` | 返回了 6 个安装配置 (install profiles)：`minimal`、`core`、`developer`、`security`、`research`、`full` |
| `find /tmp/ecc-publication-smoke-dd9ud5/node_modules/ecc-universal -path '*__pycache__*' -o -name '*.pyc' -o -name '*.pyo' -o -name '*.pyd'` | 无输出 |

## 插件及工具链证据 (Plugin And Harness Evidence)

| 发布面 | 命令 | 结果 |
| --- | --- | --- |
| Claude 插件清单 (Claude plugin manifest) | `claude plugin validate .claude-plugin/plugin.json` | 通过 |
| Claude 插件标签预检查 (Claude plugin tag preflight) | `claude plugin tag .claude-plugin --dry-run` | 被不相关的未跟踪 `docs/drafts/` 阻断 |
| Claude 插件标签强制空运行 (Claude plugin tag forced dry-run) | `claude plugin tag .claude-plugin --dry-run --force` | 将在 HEAD 处创建 `ecc--v2.0.0-rc.1`；真实发布时除非维护者决定，否则请勿使用 `--force` |
| Codex 市场 CLI (Codex marketplace CLI) | `codex plugin marketplace --help` 及子命令帮助 | 支持 `add`、`upgrade` 和 `remove`；`add` 支持仓库和本地市场根目录 |
| OpenCode 包 | `npm run build:opencode` | 通过 |
| Claude 钩子/插件路由 | `node tests/hooks/hooks.test.js` | 通过 `236/236` |
| Codex 发布面 | `node tests/docs/ecc2-release-surface.test.js` | 通过 `18/18` |
| Agent/目录元数据 | `node tests/scripts/catalog.test.js` | 通过 `7/7` |
| 可观测性门控 (Observability gate) | `npm run observability:ready` | 通过 `16/16` |

## 干净签出的 Claude 插件冒烟测试 (Clean-Checkout Claude Plugin Smoke)

此后续检查使用了一个分离头指针 (detached HEAD) 的干净工作树 (worktree)，位于 `/tmp/ecc-clean-plugin-evidence`，提交哈希为 `bfacf37715b39655cbc2c48f12f2a35c67cb0253`。它使用了独立的临时家目录 (`HOME=/tmp/ecc-clean-plugin-home`) 和临时本地项目 (`/tmp/ecc-plugin-install-smoke`)，因此不会写入用户的真实 Claude 插件配置。

| 命令 | 结果 |
| --- | --- |
| `git -C /tmp/ecc-clean-plugin-evidence status --short --branch` | `## HEAD (no branch)`，无脏文件或未跟踪文件 |
| `claude plugin validate .claude-plugin/plugin.json` | 通过 |
| `claude plugin validate .claude-plugin/marketplace.json` | 通过 |
| `claude plugin tag .claude-plugin --dry-run` | 无需 `--force` 即通过；将在 HEAD 处创建 `ecc--v2.0.0-rc.1` 并推送 `refs/tags/ecc--v2.0.0-rc.1` |
| 使用临时 `HOME` 执行 `claude plugin marketplace add /tmp/ecc-clean-plugin-evidence --scope local` | 在本地设置中添加了市场 `ecc` |
| 使用临时 `HOME` 执行 `claude plugin list --available --json` | 列出了 `ecc@ecc`，版本 `2.0.0-rc.1`，来源 `./` |
| 使用临时 `HOME` 执行 `claude plugin install ecc@ecc --scope local` | 在本地范围内安装了 `ecc@ecc` |
| 使用临时 `HOME` 执行 `claude plugin list --json` | 列出了 `ecc@ecc`，版本 `2.0.0-rc.1`，已启用，本地范围，安装路径位于 `/tmp/ecc-clean-plugin-home/.claude/plugins/cache/ecc/ecc/2.0.0-rc.1` |
| 使用临时 `HOME` 执行 `claude plugin uninstall ecc@ecc --scope local` | 成功卸载；最终插件列表为 `[]` |

## 公告占位符检查 (Announcement Placeholder Check)

禁止占位符扫描仅返回了发布就绪检查清单 (publication-readiness checklist) 中提及这些禁止占位符的行。未发现启动包 (launch-pack) 占位符实例。

## 剩余阻塞项 (Remaining Blockers)

- 创建或验证 GitHub 预发布版 `v2.0.0-rc.1`。
- 使用 npm 分发包标签 `next` 发布 `ecc-universal@2.0.0-rc.1`。
- 仅在获得明确批准后创建并推送 Claude 插件标签。干净签出的空运行和临时安装冒烟测试现已通过。
- 确认实时的 Claude、Codex、OpenCode 市场提交通道，或记录手动提交的所有者和状态。
- 在发布文案中使用 ECC Tools 的计费、应用及市场声明前先进行验证。
- 在正式版 (release) 及包/插件 URL 确认存在后，使用真实 URL 刷新公告文案。
