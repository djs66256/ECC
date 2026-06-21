---
description: Go 代码审查，关注惯用模式
agent: everything-claude-code:go-reviewer
subtask: true
translated_from: go-review.md
translated_at: 2026-06-21
---

# Go 审查命令

审查 Go 代码的惯用模式和最佳实践：$ARGUMENTS

## 你的任务

1. **分析 Go 代码**中的惯用法和模式
2. **检查并发** — goroutine、channel、mutex
3. **审查错误处理** — 正确的错误包装
4. **验证性能** — 内存分配、性能瓶颈

## 审查清单

### 惯用 Go
- [ ] 包命名（小写，不含下划线）
- [ ] 变量命名（camelCase，简短）
- [ ] 接口命名（以 -er 结尾）
- [ ] 错误命名（以 Err 开头）

### 错误处理
- [ ] 错误已被检查，而非忽略
- [ ] 错误已附带上下文包装（`fmt.Errorf("...: %w", err)`）
- [ ] 哨兵错误（Sentinel errors）使用得当
- [ ] 必要时使用自定义错误类型

### 并发
- [ ] Goroutine 管理得当
- [ ] Channel 缓冲设置合理
- [ ] 无数据竞争（使用 `-race` 标志）
- [ ] 传递 Context 用于取消操作
- [ ] WaitGroup 使用正确

### 性能
- [ ] 避免不必要的内存分配
- [ ] 对频繁分配使用 `sync.Pool`
- [ ] 小型结构体优先使用值接收者
- [ ] 缓冲 I/O 操作

### 代码组织
- [ ] 小型、专注的包
- [ ] 清晰的依赖方向
- [ ] 内部包用于私有代码
- [ ] 导出的内容包含 Godoc 注释

## 报告格式

### 惯用问题
- [file:line] 问题描述
  建议：如何修复

### 错误处理问题
- [file:line] 问题描述
  建议：如何修复

### 并发问题
- [file:line] 问题描述
  建议：如何修复

### 性能问题
- [file:line] 问题描述
  建议：如何修复

---

**提示**：运行 `go vet` 和 `staticcheck` 以进行额外的自动化检查。
