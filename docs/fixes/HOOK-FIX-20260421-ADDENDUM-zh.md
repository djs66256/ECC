# HOOK-FIX-20260421 补遗 — v2.1.116 argv 重复错误

已在晨间会话中以 commit 527c18b 修正。在夜间会话中进行额外验证，并确定了晨间修复未能覆盖的 Claude Code 特有 bug，因此记录本补遗。

## 晨间修复的形式

```json
"command": "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh pre"
```

直接将 `.sh` 文件作为 command 的形式。前提是由 Git Bash 通过 shebang 执行。

## 夜间额外验证发现的问题

在 Windows 上通过 Node.js 的 `child_process.spawn` 直接执行 `.sh` 文件会因 **EFTYPE** 失败：

```js
spawn('C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh',
      ['post'], {stdio:['pipe','pipe','pipe']});
// → Error: spawn EFTYPE (errno -4028)
```

添加 `shell:true` 后可通过 cmd.exe 执行，但仍存在依赖 Claude Code 侧实现的风险。

## 夜间应用的额外修复

将第一个 token 改为 `bash`（通过 PATH 解析）的显式调用更新：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "bash \"C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh\" pre"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "bash \"C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh\" post"
      }]
    }]
  }
}
```

此形式与 `~/.claude/hooks/hooks.json` 中 ECC 标准 observer 注册采用相同模式，且已有实际无错误运行的实绩。

### Node spawn 验证

```js
spawn('bash "C:/Users/sugig/.claude/skills/continuous-learning/hooks/observe-wrapper.sh" post',
      [], {shell:true});
// exit=0 → observations.jsonl 正常追记
```

## Claude Code v2.1.116 的 argv 重复错误（详细）

晨间修复文档中作为"Defect 2"记录了 `bash.exe: bash.exe: cannot execute binary file`，现已确定其根本机制，特此记录。

### 重现

```bash
"C:\Program Files\Git\bin\bash.exe" "C:\Program Files\Git\bin\bash.exe"
# stderr: "C:\Program Files\Git\bin\bash.exe: C:\Program Files\Git\bin\bash.exe: cannot execute binary file"
# exit: 126
```

bash 将 argv[1] 视为脚本并尝试读取。若 argv[1] 正是 bash.exe 自身，则检测到 ELF/PE 二进制文件后失败 → exit 126。错误信息完全一致。

### Claude Code 侧的行为

hook command 为 `"C:\Program Files\Git\bin\bash.exe" "C:\Users\...\wrapper.sh"`
时，v2.1.116 **推测会将第一个 token（即 bash.exe 的完整路径）同时传递给 argv[0] 和 argv[1]**。结果 bash 尝试将 argv[1] = bash.exe 作为脚本读取，并以 126 状态码崩溃。

### 规避方法

不要将第一个 token 设置为 bash.exe 的完整路径加上带空格路径：
1. `OK:` `bash`（PATH 解析的单一 token）— 夜间修复 / hooks.json 模式
2. `OK:` `.sh` 直接路径（依赖 Claude Code 的 .sh 处理）— 晨间修复
3. `BAD:` `"C:\Program Files\Git\bin\bash.exe" "<path>"` — 第一个 token 为带空格的引号路径

## 结论

晨间修复（直接指定 .sh）和夜间修复（显式 bash prefix）均不会触发 argv 重复错误，但**夜间修复对 Claude Code 实现依赖更少**，因此推荐。

不过晨间修复 commit 527c18b 已存在于 docs/fixes/ 中，因此通过追加本 Addendum 实现两种方案并存。下次 CLI 重启时，夜间修复将保留在实际运行环境中。

## 相关

- 晨间修复 commit: 527c18b
- 晨间修复文档: docs/fixes/HOOK-FIX-20260421.md
- 晨间修复应用脚本: docs/fixes/apply-hook-fix.sh
- 夜间修复记录（本地）: C:\Users\sugig\Documents\Claude\Projects\ECC作成\hook-fix-report-20260421.md
- 夜间修复应用文件: C:\Users\sugig\.claude\settings.local.json
- 夜间备份: C:\Users\sugig\.claude\settings.local.json.bak-hook-fix-20260421
