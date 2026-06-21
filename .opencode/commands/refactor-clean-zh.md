---
description: 移除死代码并合并重复内容
agent: everything-claude-code:refactor-cleaner
subtask: true
translated_from: refactor-clean.md
translated_at: 2026-06-21
---

# 重构清理命令 (Refactor Clean Command)

分析并清理代码库：$ARGUMENTS

## 你的任务

1. **检测死代码** — 使用分析工具
2. **识别重复内容**及合并机会
3. **安全移除**未使用代码并记录文档
4. **验证**未破坏任何功能

## 检测阶段

### 运行分析工具

```bash
# Find unused exports
npx knip

# Find unused dependencies
npx depcheck

# Find unused TypeScript exports
npx ts-prune
```

### 手动检查

- 未使用的函数（无调用者）
- 未使用的变量
- 未使用的导入
- 被注释掉的代码
- 不可达代码
- 未使用的 CSS 类

## 移除阶段

### 移除之前

1. **搜索使用情况** — grep、查找引用
2. **检查导出** — 可能被外部使用
3. **验证测试** — 没有测试依赖它
4. **记录移除信息** — git 提交消息

### 安全移除顺序

1. 首先移除未使用的导入
2. 移除未使用的私有函数
3. 移除未使用的导出函数
4. 移除未使用的类型/接口
5. 移除未使用的文件

## 合并阶段

### 识别重复

- 功能相似但有细微差异的函数
- 复制粘贴的代码块
- 重复的模式

### 合并策略

1. **提取工具函数** — 针对重复逻辑
2. **创建基类** — 针对相似类
3. **使用高阶函数** — 针对重复模式
4. **创建共享常量** — 针对魔法值

## 验证

清理之后：

1. `npm run build` — 构建成功
2. `npm test` — 所有测试通过
3. `npm run lint` — 无新增 lint 错误
4. 人工冒烟测试 — 功能正常

## 报告格式

```
Dead Code Analysis
==================

Removed:
- file.ts: functionName (unused export)
- utils.ts: helperFunction (no callers)

Consolidated:
- formatDate() and formatDateTime() → dateUtils.format()

Remaining (manual review needed):
- oldComponent.tsx: potentially unused, verify with team
```

---

**注意**：移除前务必验证。如有疑问，请询问或添加 `// TODO: verify usage` 注释。
