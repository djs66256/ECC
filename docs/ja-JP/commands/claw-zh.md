---
description: 启动 NanoClaw v2 — ECC 的持久化、零依赖 REPL，具备模型路由、技能热加载、分支、压缩、导出和指标功能。
translated_from: claw.md
translated_at: 2026-06-21
---

# Claw 命令

启动一个交互式 AI 代理会话，具有持久化的 Markdown 历史和操作控制功能。

## 使用方法

```bash
node scripts/claw.js
```

或者通过 npm：

```bash
npm run claw
```

## 环境变量

| 变量 | 默认值 | 说明 |
|----------|---------|-------------|
| `CLAW_SESSION` | `default` | 会话名称（字母数字 + 连字符） |
| `CLAW_SKILLS` | *(空)* | 启动时加载的技能列表，以逗号分隔 |
| `CLAW_MODEL` | `sonnet` | 会话的默认模型 |

## REPL 命令

```text
/help                          显示帮助
/clear                         清除当前会话历史
/history                       显示完整对话历史
/sessions                      列出已保存的会话
/model [name]                  显示/设置模型
/load <skill-name>             将技能热加载到上下文
/branch <session-name>         对当前会话创建分支
/search <query>                跨会话搜索查询
/compact                       压缩旧轮次，保留最近的上下文
/export <md|json|txt> [path]   导出会话
/metrics                       显示会话指标
exit                           退出
```

## 说明

* NanoClaw 保持零依赖。
* 会话保存在 `~/.claude/claw/<session>.md` 中。
* 压缩会保留最近的轮次，并写入压缩头部。
* 导出支持 Markdown、JSON 轮次和纯文本格式。
