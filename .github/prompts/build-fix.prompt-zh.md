---
agent: agent
description: 系统地诊断并修复构建错误、类型错误或失败的 CI
translated_from: build-fix.prompt.md
translated_at: 2026-06-21
---

# 构建错误解决 (Build Error Resolution)

系统性地处理错误。修复根本原因——不要抑制警告或跳过检查。

## 流程 (Process)

### 1. 捕获完整错误信息
粘贴或描述完整的错误输出（不仅仅是最后一行）。包括：
- 错误消息和堆栈跟踪
- 显示的文件名和行号
- 失败的构建工具和命令

### 2. 对错误进行分类

| 类别 | 信号 |
|----------|---------|
| **类型错误** | `Type X is not assignable to Y`、`Property does not exist` |
| **导入/模块错误** | `Cannot find module`、`does not provide an export` |
| **语法错误** | `Unexpected token`、`Expected ;` |
| **依赖错误** | `peer dep conflict`、`missing package`、`version mismatch` |
| **环境错误** | `command not found`、`ENOENT`、缺少环境变量 |
| **测试失败** | `expected X but received Y`、断言失败 |
| **代码检查错误** | `ESLint`、`no-unused-vars`、`no-console` |

### 3. 修复策略

- **类型错误**——修复类型，除非确实无法避免，否则不要强制转换为 `any` 或 `unknown`。
- **导入错误**——确认导出是否存在；检查循环依赖。
- **依赖错误**——更新锁文件，协调同级依赖版本，不要将删除 `node_modules` 作为第一步。
- **测试失败**——如果行为有误则修复实现；仅当测试本身错误时才修复测试。
- **代码检查错误**——修复代码，除非规则确实不适用且你记录了原因，否则不要添加 `// eslint-disable`。

### 4. 验证修复
应用修复后，再次运行构建/测试命令。确认具体错误已解决，且没有引入新错误。

### 5. 检查相关问题
单个根本原因通常会产生多条错误消息。修复后，扫描代码库中其他位置的相似模式。

## 规则 (Rules)
- 绝不使用 `--no-verify` 跳过钩子。
- 绝不使用 `@ts-ignore` 抑制类型错误而不加注释说明原因。
- 绝不在不了解冲突原因的情况下删除锁文件。
