---
description: 修复 Go 构建和静态检查错误
agent: everything-claude-code:go-build-resolver
subtask: true
translated_from: go-build.md
translated_at: 2026-06-21
---

# Go 构建命令

修复 Go 构建、静态检查和编译错误：$ARGUMENTS

## 你的任务

1. **运行 go build**：`go build ./...`
2. **运行 go vet**：`go vet ./...`
3. **逐个修复错误**
4. **验证修复**未引入新错误

## 常见 Go 错误

### 导入错误 (Import Errors)
```
imported and not used: "package"
```
**修复**：移除未使用的导入或使用 `_` 前缀

### 类型错误 (Type Errors)
```
cannot use x (type T) as type U
```
**修复**：添加类型转换或修正类型定义

### 未定义错误 (Undefined Errors)
```
undefined: identifier
```
**修复**：导入包、定义变量或修正拼写错误

### 静态检查错误 (Vet Errors)
```
printf: call has arguments but no formatting directives
```
**修复**：添加格式化指令或移除参数

## 修复顺序

1. **导入错误** — 修复或移除导入
2. **类型定义** — 确保类型存在
3. **函数签名** — 匹配参数
4. **静态检查警告** — 处理静态分析结果

## 构建命令

```bash
# Build all packages
go build ./...

# Build with race detector
go build -race ./...

# Build for specific OS/arch
GOOS=linux GOARCH=amd64 go build ./...

# Run go vet
go vet ./...

# Run staticcheck
staticcheck ./...

# Format code
gofmt -w .

# Tidy dependencies
go mod tidy
```

## 验证

修复后：
```bash
go build ./...    # Should succeed
go vet ./...      # Should have no warnings
go test ./...     # Tests should pass
```

---

**重要**：仅修复错误。不要重构，不要改进。用最少的变更让构建通过。
