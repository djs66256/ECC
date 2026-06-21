---
description: 以最小改动修复构建和 TypeScript 错误
agent: everything-claude-code:build-error-resolver
subtask: true
translated_from: build-fix.md
translated_at: 2026-06-21
---

# 构建修复命令 (Build Fix Command)

以最小改动修复构建和 TypeScript 错误：$ARGUMENTS

## 你的任务 (Your Task)

1. **运行类型检查**：`npx tsc --noEmit`
2. **收集所有错误**
3. **逐一修复错误**，每次做最小改动
4. **验证每次修复**不会引入新错误
5. **运行最终检查**，确认所有错误已解决

## 方法 (Approach)

### 应当 (DO)：
- PASS：使用正确的类型修复类型错误
- PASS：添加缺失的导入
- PASS：修复语法错误
- PASS：做最小改动
- PASS：保留现有行为
- PASS：每次修改后运行 `tsc --noEmit`

### 不应 (DON'T)：
- FAIL：重构代码
- FAIL：添加新功能
- FAIL：更改架构
- FAIL：使用 `any` 类型（除非绝对必要）
- FAIL：添加 `@ts-ignore` 注释
- FAIL：更改业务逻辑

## 常见错误修复 (Common Error Fixes)

| 错误 (Error) | 修复 (Fix) |
|-------|-----|
| 类型 'X' 不能赋值给类型 'Y' | 添加正确的类型注解 |
| 属性 'X' 不存在 | 将属性添加到接口或修复属性名称 |
| 找不到模块 'X' | 安装包或修复导入路径 |
| 类型 'X' 的参数不可分配 | 进行类型转换或修复函数签名 |
| 对象可能为 'undefined' | 添加空值检查或可选链 |

## 验证步骤 (Verification Steps)

修复后：
1. `npx tsc --noEmit` - 应显示 0 个错误
2. `npm run build` - 应成功
3. `npm test` - 测试应仍通过

---

**重要提示**：仅专注于修复错误。不做重构、不做改进、不做架构变更。以最小差异让构建变绿。
