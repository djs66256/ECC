---
name: instinct-status
description: 以置信度等级显示已习得的本能（项目级 + 全局级）
command: true
translated_from: instinct-status.md
translated_at: 2026-06-22
---

# Instinct Status 命令

按领域分组显示当前项目已习得的本能和全局本能。

## 实现方式

使用 `hooks/hooks.json` 和其他斜杠命令（`/sessions`、`/skill-health`）所用的解析器（环境变量 → 标准安装 → 已知插件根目录 → 插件缓存 → 回退）来运行 instinct CLI。这可以避免当 `CLAUDE_PLUGIN_ROOT` 未设置而旧的 `~/.claude/skills/continuous-learning-v2/` 目录仍然存在时出现的路径偏差问题 (#2037)。

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var r=(()=>{var e=process.env.CLAUDE_PLUGIN_ROOT;if(e&&e.trim())return e.trim();var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(f.existsSync(p.join(d,q)))return d;for(var s of [['ecc'],['ecc@ecc'],['marketplaces','ecc'],['everything-claude-code'],['everything-claude-code@everything-claude-code'],['marketplaces','everything-claude-code']]){var l=p.join(d,'plugins',...s);if(f.existsSync(p.join(l,q)))return l}try{for(var g of ['ecc','everything-claude-code']){var b=p.join(d,'plugins','cache',g);for(var o of f.readdirSync(b,{withFileTypes:true})){if(!o.isDirectory())continue;for(var v of f.readdirSync(p.join(b,o.name),{withFileTypes:true})){if(!v.isDirectory())continue;var c=p.join(b,o.name,v.name);if(f.existsSync(p.join(c,q)))return c}}}}catch(x){}return d})();console.log(r)")}"
python3 "$ECC_ROOT/skills/continuous-learning-v2/scripts/instinct-cli.py" status
```

## 使用方式

```
/instinct-status
```

## 执行步骤

1. 检测当前项目上下文（git remote/path hash）
2. 从 `~/.claude/homunculus/projects/<project-id>/instincts/` 读取项目本能
3. 从 `~/.claude/homunculus/instincts/` 读取全局本能
4. 按优先级规则合并（ID 冲突时项目级覆盖全局级）
5. 按领域分组显示，附带置信度条和观察统计信息

## 输出格式

```
============================================================
  INSTINCT STATUS - 12 total
============================================================

  Project: my-app (a1b2c3d4e5f6)
  Project instincts: 8
  Global instincts:  4

## PROJECT-SCOPED (my-app)
  ### WORKFLOW (3)
    ███████░░░  70%  grep-before-edit [project]
              trigger: when modifying code

## GLOBAL (apply to all projects)
  ### SECURITY (2)
    █████████░  85%  validate-user-input [global]
              trigger: when handling user input
```
