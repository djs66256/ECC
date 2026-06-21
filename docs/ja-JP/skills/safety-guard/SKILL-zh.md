---
name: safety-guard
description: 在生产环境下作业或让代理自主运行时，请使用此技能以防止破坏性操作。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Safety Guard — 防止破坏性操作

## 使用时机

- 在生产环境下作业时
- 代理自主运行时（全自动模式）
- 需要限制对特定目录的编辑时
- 敏感操作时（迁移、部署、数据变更）

## 工作原理

共有三种保护模式：

### 模式1：Careful 模式（谨慎模式）

在执行前检测破坏性命令并发出警告：

```
监视模式：
- rm -rf（特别是针对 /、~ 或项目根目录）
- git push --force
- git reset --hard
- git checkout .（放弃所有更改）
- DROP TABLE / DROP DATABASE
- docker system prune
- kubectl delete
- chmod 777
- sudo rm
- npm publish（误发布）
- 包含 --no-verify 的所有命令
```

检测到时：显示命令内容，请求确认，并提示更安全的替代方案。

### 模式2：Freeze 模式（冻结模式）

锁定对特定目录树的文件编辑：

```
/safety-guard freeze src/components/
```

对 `src/components/` 之外的 Write/Edit 操作会被阻止并附带说明。适用于希望将代理集中在特定领域，避免接触无关代码的场景。

### 模式3：Guard 模式（Guard 模式）（Careful + Freeze 的组合）

两种保护同时生效。是为自主代理提供的最高安全模式。

```
/safety-guard guard --dir src/api/ --allow-read-all
```

代理可以读取所有内容，但只能写入 `src/api/`。破坏性命令在任何位置都会被阻止。

### 解锁

```
/safety-guard off
```

## 实现

使用 PreToolUse 钩子检测 Bash、Write、Edit、MultiEdit 工具的调用。在执行前，对照当前启用的规则检查命令/路径。

## 集成

- 在 `codex -a never` 会话中默认启用
- 与 ECC 2.0 的可观测性风险评分结合使用
- 将所有被阻止的操作记录到 `~/.claude/safety-guard.log`
