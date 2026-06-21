# 重构清理 (Refactor Clean)

安全地识别并移除死代码 (dead code)，每一步都通过测试验证。

## 第一步：检测死代码

根据项目类型运行分析工具：

| 工具 (Tool) | 功能 (What It Finds) | 命令 (Command) |
|------|--------------|---------|
| knip | 未使用的导出、文件、依赖 | `npx knip` |
| depcheck | 未使用的 npm 依赖 | `npx depcheck` |
| ts-prune | 未使用的 TypeScript 导出 | `npx ts-prune` |
| vulture | 未使用的 Python 代码 | `vulture src/` |
| deadcode | 未使用的 Go 代码 | `deadcode ./...` |
| cargo-udeps | 未使用的 Rust 依赖 | `cargo +nightly udeps` |

如果没有可用工具，使用 Grep 查找零导入的导出：
```
# Find exports, then check if they're imported anywhere
```

## 第二步：对发现进行分类

将发现按安全等级分类：

| 等级 (Tier) | 示例 (Examples) | 操作 (Action) |
|------|----------|--------|
| **SAFE** | 未使用的工具函数、测试辅助函数、内部函数 | 放心删除 |
| **CAUTION** | 组件、API 路由、中间件 | 确认没有动态导入 (dynamic import) 或外部消费者 |
| **DANGER** | 配置文件、入口点、类型定义 | 操作前先调查 |

## 第三步：安全删除循环

对每个 SAFE 项：

1. **运行完整的测试套件** — 建立基线（全部通过）
2. **删除死代码** — 使用 Edit 工具进行精确删除
3. **再次运行测试套件** — 确认没有破坏任何功能
4. **如果测试失败** — 立即用 `git checkout -- <file>` 回退并跳过此项
5. **如果测试通过** — 继续下一项

## 第四步：处理 CAUTION 项

在删除 CAUTION 项之前：
- 查找动态导入：`import()`、`require()`、`__import__`
- 查找字符串引用：路由名称、配置文件中的组件名称
- 确认是否为包的公共 API 所导出
- 确认没有外部消费者（如果已发布，检查依赖方）

## 第五步：合并重复项

删除死代码后，查找：
- 几乎重复的函数（相似度 >80%） — 合并为一个
- 冗余的类型定义 — 合并
- 无价值的包装函数 — 内联化 (inline)
- 无意义的再导出 — 消除间接层

## 第六步：总结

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

## 规则

- **绝不在运行测试前删除**
- **每次只删除一项** — 原子化变更便于回滚 (rollback)
- **如有疑问，跳过** — 保留死代码比破坏生产环境更好
- **清理期间不要重构** — 职责分离（先清理，后重构）
