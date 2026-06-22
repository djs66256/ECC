# 插件与市场 (Plugins and Marketplaces)

插件为 Claude Code 扩展新的工具和能力。本指南仅涵盖安装操作——关于何时以及为何使用它们，请参阅[完整文章](https://x.com/affaanmustafa/status/2012378465664745795)。

---

## 市场 (Marketplaces)

市场是可安装插件的仓库。

### 添加市场 (Adding a Marketplace)

```bash
# Add official Anthropic marketplace
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official

# Add community marketplaces (mgrep by @mixedbread-ai)
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep
```

### 推荐市场 (Recommended Marketplaces)

| 市场 | 来源 |
|-------------|--------|
| claude-plugins-official | `anthropics/claude-plugins-official` |
| claude-code-plugins | `anthropics/claude-code` |
| Mixedbread-Grep (@mixedbread-ai) | `mixedbread-ai/mgrep` |

---

## 安装插件 (Installing Plugins)

```bash
# Open plugins browser
/plugins

# Or install directly
claude plugin install typescript-lsp@claude-plugins-official
```

### 推荐插件 (Recommended Plugins)

**开发 (Development):**
- `typescript-lsp` - TypeScript 智能提示
- `pyright-lsp` - Python 类型检查
- `hookify` - 以对话方式创建钩子
- `code-simplifier` - 代码重构

**代码质量 (Code Quality):**
- `code-review` - 代码审查
- `pr-review-toolkit` - PR 自动化
- `security-guidance` - 安全检查

**搜索 (Search):**
- `mgrep` - 增强搜索（优于 ripgrep）
- `context7` - 实时文档查询

**工作流 (Workflow):**
- `commit-commands` - Git 工作流
- `frontend-patterns` - UI 模式
- `feature-dev` - 功能开发

---

## 快速配置 (Quick Setup)

```bash
# Add marketplaces
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# Open /plugins and install what you need
```

---

## 插件文件位置 (Plugin Files Location)

```
~/.claude/plugins/
|-- cache/                    # Downloaded plugins
|-- installed_plugins.json    # Installed list
|-- known_marketplaces.json   # Added marketplaces
|-- marketplaces/             # Marketplace data
```
