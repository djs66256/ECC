# Refactor Clean

通过每一步的测试验证，安全地识别并移除死代码。

## 步骤 1：检测死代码 (Dead Code)

根据项目类型运行分析工具：

| 工具 (Tool) | 检测内容 | 命令 (Command) |
|------|--------------|---------|
| knip | 未使用的导出 (export)、文件、依赖 | `npx knip` |
| depcheck | 未使用的 npm 依赖 | `npx depcheck` |
| ts-prune | 未使用的 TypeScript 导出 (export) | `npx ts-prune` |
| vulture | 未使用的 Python 代码 | `vulture src/` |
| deadcode | 未使用的 Go 代码 | `deadcode ./...` |
| cargo-udeps | 未使用的 Rust 依赖 | `cargo +nightly udeps` |

如果没有可用的工具，使用 Grep 查找零导入 (import) 的导出 (export)：
```
# Export'ları bul, sonra herhangi bir yerde import edilip edilmediklerini kontrol et
```

## 步骤 2：对发现结果进行分类

按安全等级对发现结果进行排序：

| 等级 (Level) | 示例 | 操作 (Action) |
|------|----------|--------|
| **安全 (SAFE)** | 未使用的辅助函数、测试辅助函数、内部函数 | 安全删除 |
| **谨慎 (CAUTION)** | 组件 (Component)、API 路由 (Route)、中间件 (Middleware) | 确认没有动态导入或外部使用者 |
| **危险 (DANGER)** | 配置文件 (Config)、入口点、类型定义 | 在触碰之前先调查 |

## 步骤 3：安全删除循环

对每个安全 (SAFE) 项：

1. **运行完整测试套件** — 建立基线（全部通过）
2. **删除死代码** — 使用 Edit 工具进行精准删除
3. **重新运行测试套件** — 确认没有任何东西被破坏
4. **如果测试失败** — 立即使用 `git checkout -- <file>` 回退并跳过此项
5. **如果测试通过** — 继续处理下一项

## 步骤 4：处理谨慎 (CAUTION) 项

在删除谨慎 (CAUTION) 项之前：
- 搜索动态导入：`import()`, `require()`, `__import__`
- 搜索字符串引用：路由名称、配置中的组件名称
- 检查是否从公共包 API 导出
- 确认没有外部使用者（如果已发布，检查依赖方）

## 步骤 5：合并重复代码

移除死代码后，查找以下内容：
- 几乎相同的函数（超过 80% 相似）— 合并为一个
- 多余的类型定义 — 合并
- 没有价值的包装函数 — 内联化
- 没有意义的重新导出 (re-export) — 移除转发

## 步骤 6：总结

报告结果：

```
Ölü Kod Temizliği
──────────────────────────────
Silindi:   12 kullanılmayan fonksiyon
           3 kullanılmayan dosya
           5 kullanılmayan bağımlılık
Atlandı:   2 öğe (testler başarısız)
Kazanç:    ~450 satır kaldırıldı
──────────────────────────────
Tüm testler geçiyor PASS:
```

## 规则

- **在运行测试之前绝不删除**
- **一次只删除一个** — 原子性变更便于回退
- **如果不确定就跳过** — 保留死代码比破坏生产环境更好
- **清理时不要重构** — 分离关注点（先清理，再重构）
