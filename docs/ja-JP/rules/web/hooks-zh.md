---
translated_from: hooks.md
translated_at: 2026-06-21
---

> 此文件在 [common/hooks.md](../common/hooks.md) 的基础上扩展了 Web 特定钩子推荐事项。

# Web 钩子 (Web Hooks)

## 推荐的 PostToolUse 钩子

优先使用项目本地的工具。不要将钩子连接到远程的一次性包执行上。

### 保存时格式化

编辑后使用项目现有的格式化工具入口点：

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

使用 `yarn prettier` 或 `npm exec prettier --` 等等效本地命令也没问题，只要使用的是仓库拥有的依赖项即可。

### Lint 检查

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

### 类型检查

使用 `--incremental` 在重新执行时复用之前的 `.tsbuildinfo`（未变更代码只需 1-3 秒而非 30-60 秒）。用 `timeout` 包装以确保挂起的 tsc 进程能被操作系统回收 -- 这可以防止在编辑速度快于 tsc 完成时间时产生多进程堆积。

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

**两个标志都重要的原因：**

- 不使用 `--incremental` 时，每次编辑都会从头重新检查整个程序。在实际的 Next.js 项目中，这会迅速堆积：每 5-10 秒的编辑间隔 + 30-60 秒的 tsc 执行 = N 个并发的 tsc 进程。
- 不使用 `timeout` 时，挂起的 tsc（传递依赖变更、在递归类型上卡住的类型检查器）不会退出，并在父 shell 结束时成为孤儿进程。
- `--tsBuildInfoFile` 是必需的，因为 `--noEmit` 通常会抑制 buildinfo 的写入。通过显式指定路径，增量模式可以继续正常工作。

在缺少 GNU coreutils 的 Windows 上，将 `timeout 60` 替换为 PowerShell 包装器，或依赖 Stop/SessionEnd 钩子来清理停滞的 tsc 进程。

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

## PreToolUse 钩子

### 文件大小守卫

阻止从工具输入内容（而非尚不存在的文件）写入过大的内容：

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

## Stop 钩子

### 最终构建验证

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

## 顺序

推荐顺序：
1. 格式化
2. Lint
3. 类型检查
4. 构建验证
