---
description: 增量式修复 Go 构建错误、go vet 警告和 linter 问题。调用 go-build-resolver 智能体进行最小化、精准的修复。
translated_from: go-build.md
translated_at: 2026-06-21
---

# Go 构建与修复

该命令调用 **go-build-resolver** 智能体，通过最小化变更增量式修复 Go 构建错误。

## 该命令的作用

1. **执行诊断**：运行 `go build`、`go vet`、`staticcheck`
2. **解析错误**：按文件分组并按严重程度排序
3. **增量修复**：每次修复一个错误
4. **验证每次修复**：每次变更后重新执行构建
5. **报告摘要**：显示已修复内容和待处理项

## 何时使用

在以下情况下使用 `/go-build`：
- `go build ./...` 构建失败并报错
- `go vet ./...` 报告问题
- `golangci-lint run` 显示警告
- 模块依赖已损坏
- 拉取了破坏构建的变更后

## 执行的诊断命令

```bash
# 主要构建验证
go build ./...

# 静态分析
go vet ./...

# 扩展 lint 检查（如果可用）
staticcheck ./...
golangci-lint run

# 模块问题检查
go mod verify
go mod tidy -v
```

## 会话示例

```text
用户：/go-build

智能体：
# Go 构建解析

## 初始诊断

$ go build ./...
internal/service/user.go:25:15: undefined: UserRepository
internal/handler/api.go:42:9: cannot use x (type string) as type int
internal/handler/api.go:58:2: missing return at end of function

发现错误数：3

## 修复 1：未定义标识符

文件：internal/service/user.go:25
错误：undefined: UserRepository
原因：缺少 import

// 已添加 Import
import "project/internal/repository"

// 变更
var repo UserRepository
// 改为
var repo repository.UserRepository

$ go build ./...
# 剩余 2 个错误

## 修复 2：类型不兼容

文件：internal/handler/api.go:42
错误：cannot use x (type string) as type int

// 变更
count := params.Get("count")
// 改为
countStr := params.Get("count")
count, _ := strconv.Atoi(countStr)

$ go build ./...
# 剩余 1 个错误

## 修复 3：缺少 return

文件：internal/handler/api.go:58
错误：missing return at end of function

func GetUser(id string) (*User, error) {
    if id == "" {
        return nil, ErrInvalidID
    }
    user := findUser(id)
    // 已添加 Return
    return user, nil
}

$ go build ./...
# 构建成功！

## 最终验证

$ go vet ./...
# 无问题

$ go test ./...
ok      project/internal/service   0.015s
ok      project/internal/handler   0.023s

## 摘要

| 指标 | 数量 |
|---------|---------|
| 已修复的构建错误 | 3 |
| 已修复的 vet 警告 | 0 |
| 已修改的文件 | 2 |
| 剩余问题 | 0 |

构建状态：成功
```

## 常见已修复错误

| 错误 | 典型修复方式 |
|-------|-----------------|
| `undefined: X` | 添加 import 或修正拼写错误 |
| `cannot use X as Y` | 类型转换或修正赋值 |
| `missing return` | 添加 return 语句 |
| `X does not implement Y` | 添加缺失的方法 |
| `import cycle` | 重构包结构 |
| `declared but not used` | 删除或使用该变量 |
| `cannot find package` | 执行 `go get` 或 `go mod tidy` |

## 修复策略

1. **优先修复构建错误** - 代码必须能够编译
2. **其次修复 vet 警告** - 修正可疑的构造
3. **最后修复 linter 警告** - 代码风格和最佳实践
4. **一次只修复一个** - 每次变更都进行验证
5. **最小化变更** - 只修复，不重构

## 停止条件

如果出现以下情况，智能体将停止并报告：
- 同一错误在 3 次尝试后仍然存在
- 修复引入了更多错误
- 需要架构性变更
- 缺少外部依赖

## 相关命令

- `/go-test` - 构建成功后运行测试
- `/go-review` - 审查代码质量

## 关联资源

- 智能体：`agents/go-build-resolver.md`
- 技能：`skills/golang-patterns/`

