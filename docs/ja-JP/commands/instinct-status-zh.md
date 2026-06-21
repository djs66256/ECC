---
name: instinct-status
description: 显示所有已学习的直觉 (instinct) 及其置信度等级
command: true
translated_from: instinct-status.md
translated_at: 2026-06-21
---

# 直觉状态命令 (Instinct Status)

显示所有已学习的直觉 (instinct)，按领域分组并附带置信度分数。

## 实现

使用与 `hooks/hooks.json` 及其他斜杠命令（`/sessions`、`/skill-health`）相同的解析器（环境变量 → 标准安装 → 已知插件根目录 → 插件缓存 → 回退）来执行直觉 CLI。这样可以避免当 `CLAUDE_PLUGIN_ROOT` 未设置且遗留的 `~/.claude/skills/continuous-learning-v2/` 目录仍然存在时发生的路径分歧 (#2037)。

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var r=(()=>{var e=process.env.CLAUDE_PLUGIN_ROOT;if(e&&e.trim())return e.trim();var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(f.existsSync(p.join(d,q)))return d;for(var s of [['ecc'],['ecc@ecc'],['marketplaces','ecc'],['everything-claude-code'],['everything-claude-code@everything-claude-code'],['marketplaces','everything-claude-code']]){var l=p.join(d,'plugins',...s);if(f.existsSync(p.join(l,q)))return l}try{for(var g of ['ecc','everything-claude-code']){var b=p.join(d,'plugins','cache',g);for(var o of f.readdirSync(b,{withFileTypes:true})){if(!o.isDirectory())continue;for(var v of f.readdirSync(p.join(b,o.name),{withFileTypes:true})){if(!v.isDirectory())continue;var c=p.join(b,o.name,v.name);if(f.existsSync(p.join(c,q)))return c}}}}catch(x){}return d})();console.log(r)")}"
python3 "$ECC_ROOT/skills/continuous-learning-v2/scripts/instinct-cli.py" status
```

## 使用方法

```
/instinct-status
/instinct-status --domain code-style
/instinct-status --low-confidence
```

## 执行内容

1. 从 `~/.claude/homunculus/instincts/personal/` 读取所有直觉文件
2. 从 `~/.claude/homunculus/instincts/inherited/` 读取继承的直觉
3. 按领域分组，并附带置信度条显示

## 输出格式

```
 instinctステータス
==================

## コードスタイル (4 instincts)

### prefer-functional-style
トリガー: 新しい関数を書くとき
アクション: クラスより関数型パターンを使用
信頼度: ████████░░ 80%
ソース: session-observation | 最終更新: 2025-01-22

### use-path-aliases
トリガー: モジュールをインポートするとき
アクション: 相対インポートの代わりに@/パスエイリアスを使用
信頼度: ██████░░░░ 60%
ソース: repo-analysis (github.com/acme/webapp)

## テスト (2 instincts)

### test-first-workflow
トリガー: 新しい機能を追加するとき
アクション: テストを先に書き、次に実装
信頼度: █████████░ 90%
ソース: session-observation

## ワークフロー (3 instincts)

### grep-before-edit
トリガー: コードを変更するとき
アクション: Grepで検索、Readで確認、次にEdit
信頼度: ███████░░░ 70%
ソース: session-observation

---
合計: 9 instincts (4個人, 5継承)
オブザーバー: 実行中 (最終分析: 5分前)
```

## 标志

- `--domain <name>`: 按领域过滤（code-style、testing、git等）
- `--low-confidence`: 仅显示置信度 < 0.5 的直觉
- `--high-confidence`: 仅显示置信度 >= 0.7 的直觉
- `--source <type>`: 按来源过滤（session-observation、repo-analysis、inherited）
- `--json`: 以 JSON 格式输出，供程序使用
