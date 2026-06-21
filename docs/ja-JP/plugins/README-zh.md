# 插件与市场

插件通过新的工具和功能扩展 Claude Code。本指南仅涵盖安装部分 -- 关于何时使用以及为何使用，请参阅[完整文章](https://x.com/affaanmustafa/status/2012378465664745795)。

---

## 市场

市场是可安装插件的仓库。

### 添加市场

```bash
# 公式 Anthropic マーケットプレイスを追加
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official

# コミュニティマーケットプレイスを追加
# mgrep plugin by @mixedbread-ai
claud plugin marketplace add https://github.com/mixedbread-ai/mgrep
```

### 推荐市场

| 市场 | 来源 |
|-------------|--------|
| claude-plugins-official | `anthropics/claude-plugins-official` |
| claude-code-plugins | `anthropics/claude-code` |
| Mixedbread-Grep | `mixedbread-ai/mgrep` |

---

## 安装插件

```bash
# プラグインブラウザを開く
/plugins

# または直接インストール
claude plugin install typescript-lsp@claude-plugins-official
```

### 推荐插件

**开发:**
- `typescript-lsp` - TypeScript 智能
- `pyright-lsp` - Python 类型检查
- `hookify` - 通过对话创建 Hook
- `code-simplifier` - 代码重构

**代码质量:**
- `code-review` - 代码审查
- `pr-review-toolkit` - PR 自动化
- `security-guidance` - 安全检查

**搜索:**
- `mgrep` - 增强搜索（优于 ripgrep）
- `context7` - 实时文档搜索

**工作流:**
- `commit-commands` - Git 工作流
- `frontend-patterns` - UI 模式
- `feature-dev` - 功能开发

---

## 快速设置

```bash
# マーケットプレイスを追加
claude plugin marketplace add https://github.com/anthropics/claude-plugins-official
# mgrep plugin by @mixedbread-ai
claud plugin marketplace add https://github.com/mixedbread-ai/mgrep

# /pluginsを開き、必要なものをインストール
```

---

## 插件文件位置

```
~/.claude/plugins/
|-- cache/                    # ダウンロードされたプラグイン
|-- installed_plugins.json    # インストール済みリスト
|-- known_marketplaces.json   # 追加されたマーケットプレイス
|-- marketplaces/             # マーケットプレイスデータ
```
