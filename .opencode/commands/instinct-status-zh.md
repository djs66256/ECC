---
description: 显示已习得的本能（项目级 + 全局级），附带置信度
agent: everything-claude-code:build
translated_from: instinct-status.md
translated_at: 2026-06-21
---

# 本能状态命令 (Instinct Status Command)

从 continuous-learning-v2 显示本能状态：$ARGUMENTS

## 你的任务 (Your Task)

使用与 `hooks/hooks.json` 相同的 walker 方法（环境变量 → 标准安装 → 已知插件根目录 → 插件缓存 → 回退）解析当前活跃的 ECC 插件根目录，然后运行本能 CLI。这可以避免在插件实际活跃于 `~/.claude/plugins/cache/...` (#2037) 下时，读取过时的旧版 `~/.claude/skills/continuous-learning-v2/` 安装。

```bash
ECC_ROOT="${CLAUDE_PLUGIN_ROOT:-$(node -e "var r=(()=>{var e=process.env.CLAUDE_PLUGIN_ROOT;if(e&&e.trim())return e.trim();var p=require('path'),f=require('fs'),h=require('os').homedir(),d=p.join(h,'.claude'),q=p.join('scripts','lib','utils.js');if(f.existsSync(p.join(d,q)))return d;for(var s of [['ecc'],['ecc@ecc'],['marketplaces','ecc'],['everything-claude-code'],['everything-claude-code@everything-claude-code'],['marketplaces','everything-claude-code']]){var l=p.join(d,'plugins',...s);if(f.existsSync(p.join(l,q)))return l}try{for(var g of ['ecc','everything-claude-code']){var b=p.join(d,'plugins','cache',g);for(var o of f.readdirSync(b,{withFileTypes:true})){if(!o.isDirectory())continue;for(var v of f.readdirSync(p.join(b,o.name),{withFileTypes:true})){if(!v.isDirectory())continue;var c=p.join(b,o.name,v.name);if(f.existsSync(p.join(c,q)))return c}}}}catch(x){}return d})();console.log(r)")}"
python3 "$ECC_ROOT/skills/continuous-learning-v2/scripts/instinct-cli.py" status
```

## 行为说明 (Behavior Notes)

- 输出包括项目作用域和全局作用域的本能。
- 当 ID 冲突时，项目级本能会覆盖全局级本能。
- 输出按领域分组并带有置信度条。
- 此命令在 v2.1 中不支持额外的过滤器。
