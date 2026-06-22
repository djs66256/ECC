> 本文件对 [common/hooks.md](../common/hooks.md) 进行扩展，补充针对 Web 项目的钩子建议。

# Web 钩子 (Web Hooks)

## 推荐的 PostToolUse 钩子 (Recommended PostToolUse Hooks)

优先使用项目本地的工具。不要将钩子关联到远程的一次性包执行。

### 保存时格式化 (Format on Save)

编辑后使用项目现有的格式化工具入口：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm prettier --write \"$FILE_PATH\"",
        "description": "Format edited frontend files"
      }
    ]
  }
}
```

通过 `yarn prettier` 或 `npm exec prettier --` 等本地等价命令也可以，前提是它们使用仓库拥有的依赖。

### Lint 检查 (Lint Check)

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm eslint --fix \"$FILE_PATH\"",
        "description": "Run ESLint on edited frontend files"
      }
    ]
  }
}
```

### 类型检查 (Type Check)

使用 `--incremental` 标志，以便重新运行时复用之前的 `.tsbuildinfo` 文件（未变更代码仅需 1-3 秒，而非每次 30-60 秒）。将其包裹在 `timeout` 中，以便卡住的 tsc 进程能被操作系统回收，避免因编辑操作比 tsc 完成更快而累积多个进程。

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "timeout 60 pnpm tsc --noEmit --pretty false --incremental --tsBuildInfoFile node_modules/.cache/tsc-hook.tsbuildinfo",
        "description": "Type-check after frontend edits (incremental + timeout-capped)"
      }
    ]
  }
}
```

**为什么两个标志都重要：**
- 没有 `--incremental`，每次编辑都会从头重新检查整个项目。在真实的 Next.js 项目上，这会迅速累积：5-10 秒间隔的编辑操作加上 30-60 秒的 tsc 运行次数等于 N 个并发 tsc 进程。
- 没有 `timeout`，卡住的 tsc（传递依赖变更、类型检查器在递归类型上卡死）永远不会退出，并在父 shell 结束时成为孤儿进程。
- `--tsBuildInfoFile` 是必需的，因为 `--noEmit` 通常会阻止写入构建信息文件；显式指定路径可以保持增量检查正常工作。

如果在 Windows 上且没有 GNU coreutils，可以将 `timeout 60` 替换为 PowerShell 包装器，或依赖 Stop/SessionEnd 钩子来清理过期的 tsc 进程。

### CSS Lint

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm stylelint --fix \"$FILE_PATH\"",
        "description": "Lint edited stylesheets"
      }
    ]
  }
}
```

## PreToolUse 钩子 (PreToolUse Hooks)

### 文件大小防护 (Guard File Size)

拦截来自工具输入内容的过程写入（而非拦截可能尚不存在的文件）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const c=i.tool_input?.content||'';const lines=c.split('\\n').length;if(lines>800){console.error('[Hook] BLOCKED: File exceeds 800 lines ('+lines+' lines)');console.error('[Hook] Split into smaller modules');process.exit(2)}console.log(d)})\"",
        "description": "Block writes that exceed 800 lines"
      }
    ]
  }
}
```

## Stop 钩子 (Stop Hooks)

### 最终构建验证 (Final Build Verification)

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "pnpm build",
        "description": "Verify the production build at session end"
      }
    ]
  }
}
```

## 顺序 (Ordering)

推荐顺序：
1. 格式化
2. Lint 检查
3. 类型检查
4. 构建验证
