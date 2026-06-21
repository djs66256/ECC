---
description: 逐步修复 Go build 错误、go vet 警告和 linter 问题。调用 go-build-resolver 代理进行最小精度的修复。
translated_from: go-build.md
translated_at: 2026-06-21
---

# Go Build and Fix

此命令调用 **go-build-resolver** 代理，以最小的变更逐步修复 Go build 错误。

## 此命令的功能

1. **执行诊断**：运行 `go build`、`go vet`、`staticcheck`
2. **分析错误**：按文件分组并按严重程度排序
3. **逐步修复**：一次只修复一个错误
4. **验证每次修复**：每次更改后重新执行 build
5. **汇总报告**：显示已修复和遗留的问题

## 使用时机

在以下情况应使用 `/go-build`：
- `go build ./...` 因错误失败时
- `go vet ./...` 报告问题时
- `golangci-lint run` 显示警告时
- 模块依赖关系损坏时
- 拉取变更后 build 被破坏时

## 执行的诊断命令

```bash
# 基本 build 检查
go build ./...

# 静态分析
go vet ./...

# 扩展 lint（可用时）
staticcheck ./...
golangci-lint run

# 模块问题
go mod verify
go mod tidy -v
```

## 示例会话

````text
User: /go-build

Agent:
# Go Build 解决

## 初始诊断

```bash
$ go build ./...
internal/service/user.go:25:15: undefined: UserRepository
internal/handler/api.go:42:9: cannot use x (type string) as type int
internal/handler/api.go:58:2: missing return at end of function
```

发现错误：3个

## 修复 1：未定义的标识符

文件：internal/service/user.go:25
错误：undefined: UserRepository
原因：缺少 import

```go
// 添加 import
import "project/internal/repository"

// 变更前
var repo UserRepository
// 变更后
var repo repository.UserRepository
```

```bash
$ go build ./...
# 剩余 2 个错误
```

## 修复 2：类型不匹配

文件：internal/handler/api.go:42
错误：cannot use x (type string) as type int

```go
// 变更前
count := params.Get("count")
// 变更后
countStr := params.Get("count")
count, _ := strconv.Atoi(countStr)
```

```bash
$ go build ./...
# 剩余 1 个错误
```

## 修复 3：缺少 return

文件：internal/handler/api.go:58
错误：missing return at end of function

```go
func GetUser(id string) (*User, error) {
    if id == "" {
        return nil, ErrInvalidID
    }
    user := findUser(id)
    // 添加缺少的 return
    return user, nil
}
```

```bash
$ go build ./...
# Build 成功！
```

## 最终验证

```bash
$ go vet ./...
# 无问题

$ go test ./...
ok      project/internal/service   0.015s
ok      project/internal/handler   0.023s
```

## 总结

| 项目 | 数量 |
|------|------|
| 已修复的 Build 错误 | 3 |
| 已修复的 Vet 警告 | 0 |
| 已修改的文件 | 2 |
| 遗留问题 | 0 |

Build 状态：PASS：成功
````

## 常见错误

| 错误 | 通用修复方法 |
|------|-------------------|
| `undefined: X` | 添加 import 或修正拼写错误 |
| `cannot use X as Y` | 修改类型转换或赋值 |
| `missing return` | 添加 return 语句 |
| `X does not implement Y` | 添加缺失的方法 |
| `import cycle` | 重构包结构 |
| `declared but not used` | 移除变量或使用它 |
| `cannot find package` | 执行 `go get` 或 `go mod tidy` |

## 修复策略

1. **先修复 Build 错误** — 代码必须能够编译
2. **再处理 Vet 警告** — 修复可疑结构
3. **最后处理 Lint 警告** — 优化风格和最佳实践
4. **一次只修复一个** — 每次变更后验证
5. **最小化变更** — 仅做修复，不做重构

## 终止条件

代理在以下情况会中止并报告：
- 尝试 3 次后同一错误仍然存在
- 修复导致更多错误
- 需要架构变更
- 缺少外部依赖

## 相关命令

- `/go-test` — build 成功后运行测试
- `/go-review` — 代码质量审查
- `/verify` — 完整验证流程

## 相关资源

- 代理：`agents/go-build-resolver.md`
- 技能：`skills/golang-patterns/`
