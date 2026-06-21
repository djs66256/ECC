---
description: 安全识别并移除死代码，每次更改后均通过验证确认。
translated_from: refactor-clean.md
translated_at: 2026-06-21
---

# 重构清理 (Refactor Clean)

安全识别并移除死代码，每一步都通过测试验证。

## 步骤 1：检测死代码 (Detect Dead Code)

根据项目类型运行分析工具：

| 工具 (Tool) | 检测内容 (What It Finds) | 命令 (Command) |
|------|--------------|---------|
| knip | 未使用的导出、文件、依赖 | `npx knip` |
| depcheck | 未使用的 npm 依赖 | `npx depcheck` |
| ts-prune | 未使用的 TypeScript 导出 | `npx ts-prune` |
| vulture | 未使用的 Python 代码 | `vulture src/` |
| deadcode | 未使用的 Go 代码 | `deadcode ./...` |
| cargo-udeps | 未使用的 Rust 依赖 | `cargo +nightly udeps` |

如果无可用工具，使用 Grep 查找零导入的导出：
```
# 查找导出，然后检查它们是否被导入
```

## 步骤 2：对发现进行分类 (Categorize Findings)

按安全层级对发现进行分类：

| 层级 (Tier) | 示例 (Examples) | 操作 (Action) |
|------|----------|--------|
| **SAFE** | 未使用的工具函数、测试辅助方法、内部函数 | 放心删除 |
| **CAUTION** | 组件、API 路由、中间件 | 确认无动态导入或外部消费者 |
| **DANGER** | 配置文件、入口文件、类型定义 | 先调查再处理 |

## 步骤 3：安全删除循环 (Safe Deletion Loop)

对每个 SAFE 项目：

1. **运行完整测试套件** — 建立基线（全部通过）
2. **删除死代码** — 使用 Edit 工具进行精确移除
3. **重新运行测试套件** — 验证没有破坏任何内容
4. **如果测试失败** — 立即用 `git checkout -- <file>` 回退并跳过此项目
5. **如果测试通过** — 继续下一个项目

## 步骤 4：处理 CAUTION 项目 (Handle CAUTION Items)

在删除 CAUTION 项目之前：
- 搜索动态导入：`import()`、`require()`、`__import__`
- 搜索字符串引用：路由名称、配置中的组件名称
- 检查是否从公开的包 API 导出
- 确认无外部消费者（如已发布，检查依赖方）

## 步骤 5：合并重复项 (Consolidate Duplicates)

移除死代码后，查找：
- 高度相似的重复函数（相似度 >80%）—— 合并为一个
- 冗余的类型定义 —— 合并整理
- 无实际价值的包装函数 —— 内联化
- 无用途的重新导出 —— 移除间接层

## 步骤 6：总结 (Summary)

报告结果：

```
Dead Code Cleanup
──────────────────────────────
Deleted:   12 unused functions
           3 unused files
           5 unused dependencies
Skipped:   2 items (tests failed)
Saved:     ~450 lines removed
──────────────────────────────
All tests passing PASS:
```

## 规则 (Rules)

- **未经测试绝不可删除**
- **一次只删除一项** — 原子化变更便于回滚
- **不确定时跳过** — 宁可保留死代码，也不要破坏生产环境
- **清理时不重构** — 职责分离（先清理，后重构）
