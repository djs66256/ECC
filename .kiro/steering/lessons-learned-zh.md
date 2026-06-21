---
inclusion: auto
description: 项目特有的模式、偏好和随时间积累的经验教训（用户可编辑）
translated_from: lessons-learned.md
translated_at: 2026-06-21
---

# 经验教训 (Lessons Learned)

本文件记录了开发过程中产生的项目特有模式、编码偏好、常见陷阱以及架构决策。它作为一种持续学习的变通方案，让您可以手动记录模式。

**如何使用本文件：**
1. `extract-patterns` 钩子会在 agent 会话后建议模式
2. 审阅建议，将真正有用的模式添加到下方
3. 直接编辑本文件以捕获团队约定
4. 专注于项目特有的见解，而非通用最佳实践

---

## 项目特有模式 (Project-Specific Patterns)

*记录本项目特有的、团队应遵循的模式。*

### 示例：API 错误处理 (API Error Handling)
```typescript
// Always use our custom ApiError class for consistent error responses
throw new ApiError(404, 'Resource not found', { resourceId });
```

---

## 代码风格偏好 (Code Style Preferences)

*记录超出标准 lint 规则的团队偏好。*

### 示例：导入组织 (Import Organization)
```typescript
// Group imports: external, internal, types
import { useState } from 'react';
import { Button } from '@/components/ui';
import type { User } from '@/types';
```

---

## Kiro 钩子 (Kiro Hooks)

### `install.sh` 仅做新增操作 —— 不会更新已有安装
安装程序会跳过目标中已存在的任何文件（`if [ ! -f ... ]`）。在已包含 `.kiro/` 的文件夹上运行时，不会覆盖或更新钩子、agent 或 steering 文件。要向现有项目推送更新，请手动复制变更的文件，或先删除目标文件再重新运行安装程序。

### README.md 与钩子配置镜像对应 —— 保持同步
README.md 中的钩子表格和示例 5 记录了每个钩子的操作类型（`runCommand` 与 `askAgent`）及其行为。当更改钩子的 `then.type` 或行为时，请同时更新钩子文件和相应的 README 条目，以免产生误导性文档。

### 文件事件钩子优先使用 `askAgent` 而非 `runCommand`
`fileEdited` 或 `fileCreated` 事件上的 `runCommand` 钩子每次触发都会生成新的终端会话，造成摩擦。请改用 `askAgent`，让 agent 以内联方式处理任务。将 `runCommand` 保留给 `userTriggered` 钩子，此时手动、隔离的终端运行是预期的行为（例如 `quality-gate`）。

---

## 常见陷阱 (Common Pitfalls)

*记录曾经犯过的错误及如何避免。*

### 示例：数据库事务 (Database Transactions)
- 始终将多个数据库操作包装在事务中
- 记得在发生错误时处理回滚
- 不要忘记在 finally 块中关闭连接

---

## 架构决策 (Architecture Decisions)

*记录关键的架构决策及其理由。*

### 示例：状态管理 (State Management)
- **决策 (Decision)**：使用 Zustand 管理全局状态，使用 React Context 管理组件树
- **理由 (Rationale)**：Zustand 提供比 Redux 更好的性能和更简单的 API
- **权衡 (Trade-offs)**：生态工具不如 Redux 丰富，但足以满足我们的需求

---

## 备注 (Notes)

- 保持条目简洁且可操作
- 移除不再相关的模式
- 随项目演进更新模式
- 专注于本项目特有的内容
