---
translated_from: go-microservice-CLAUDE.md
translated_at: 2026-06-22
---

# Go 微服务 — 项目 CLAUDE.md

> 一个面向 Go 微服务（含 PostgreSQL、gRPC 和 Docker）的真实世界示例。
> 将其复制到你的项目根目录，并根据你的服务进行自定义。

## 项目概述

**技术栈：** Go 1.22+、PostgreSQL、gRPC + REST（grpc-gateway）、Docker、sqlc（类型安全 SQL）、Wire（依赖注入）

**架构：** 整洁架构（Clean Architecture），包含领域层（domain）、仓储层（repository）、服务层（service）和处理器层（handler）。gRPC 作为主要传输协议，附带 REST 网关（gateway）供外部客户端使用。

## 关键规则

### Go 约定

- 遵循 Effective Go 和 Go 代码审查评论指南（Go Code Review Comments guide）
- 使用 `errors.New` / `fmt.Errorf` 并以 `%w` 包装错误——绝不通过字符串匹配比较错误
- 不使用 `init()` 函数——在 `main()` 或构造函数中显式初始化
- 不使用全局可变状态——通过构造函数传递依赖
- 上下文（Context）必须作为第一个参数，并在所有层中传递

### 数据库

- 所有查询放在 `queries/` 中，使用纯 SQL——sqlc 生成类型安全的 Go 代码
- 迁移脚本放在 `migrations/` 中，使用 golang-migrate——绝不直接修改数据库
- 多步骤操作使用事务，通过 `pgx.Tx` 实现
- 所有查询必须使用参数化占位符（`$1`、`$2`）——绝不使用字符串格式化

### 错误处理

- 返回错误，不要 panic——panic 仅用于真正不可恢复的情况
- 包装错误并附带上下文：`fmt.Errorf("creating user: %w", err)`
- 在 `domain/errors.go` 中定义哨兵错误（sentinel errors），用于业务逻辑
- 在处理器层将领域错误映射为 gRPC 状态码

```go
// Domain layer — sentinel errors
var (
    ErrUserNotFound  = errors.New("user not found")
    ErrEmailTaken    = errors.New("email already registered")
)

// Handler layer — map to gRPC status
func toGRPCError(err error) error {
    switch {
    case errors.Is(err, domain.ErrUserNotFound):
        return status.Error(codes.NotFound, err.Error())
    case errors.Is(err, domain.ErrEmailTaken):
        return status.Error(codes.AlreadyExists, err.Error())
    default:
        return status.Error(codes.Internal, "internal error")
    }
}
```

### 代码风格

- 代码和注释中不使用 emoji
- 导出的类型和函数必须有文档注释（doc comments）
- 函数尽量保持在 50 行以内——提取辅助函数
- 对含多个用例的所有逻辑使用表驱动测试（table-driven tests）
- 信号通道优先使用 `struct{}`，而非 `bool`

## 文件结构

```
cmd/
  server/
    main.go              # 入口点，Wire 注入，优雅关闭（graceful shutdown）
internal/
  domain/                # 业务类型和接口
    user.go              # 用户实体和仓储接口
    errors.go            # 哨兵错误
  service/               # 业务逻辑
    user_service.go
    user_service_test.go
  repository/            # 数据访问（sqlc 生成 + 自定义）
    postgres/
      user_repo.go
      user_repo_test.go  # 使用 testcontainers 的集成测试
  handler/               # gRPC + REST 处理器
    grpc/
      user_handler.go
    rest/
      user_handler.go
  config/                # 配置加载
    config.go
proto/                   # Protobuf 定义
  user/v1/
    user.proto
queries/                 # sqlc 的 SQL 查询
  user.sql
migrations/              # 数据库迁移
  001_create_users.up.sql
  001_create_users.down.sql
```

## 关键模式

### 仓储接口

```go
type UserRepository interface {
    Create(ctx context.Context, user *User) error
    FindByID(ctx context.Context, id uuid.UUID) (*User, error)
    FindByEmail(ctx context.Context, email string) (*User, error)
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id uuid.UUID) error
}
```

### 带依赖注入的服务

```go
type UserService struct {
    repo   domain.UserRepository
    hasher PasswordHasher
    logger *slog.Logger
}

func NewUserService(repo domain.UserRepository, hasher PasswordHasher, logger *slog.Logger) *UserService {
    return &UserService{repo: repo, hasher: hasher, logger: logger}
}

func (s *UserService) Create(ctx context.Context, req CreateUserRequest) (*domain.User, error) {
    existing, err := s.repo.FindByEmail(ctx, req.Email)
    if err != nil && !errors.Is(err, domain.ErrUserNotFound) {
        return nil, fmt.Errorf("checking email: %w", err)
    }
    if existing != nil {
        return nil, domain.ErrEmailTaken
    }

    hashed, err := s.hasher.Hash(req.Password)
    if err != nil {
        return nil, fmt.Errorf("hashing password: %w", err)
    }

    user := &domain.User{
        ID:       uuid.New(),
        Name:     req.Name,
        Email:    req.Email,
        Password: hashed,
    }
    if err := s.repo.Create(ctx, user); err != nil {
        return nil, fmt.Errorf("creating user: %w", err)
    }
    return user, nil
}
```

### 表驱动测试

```go
func TestUserService_Create(t *testing.T) {
    tests := []struct {
        name    string
        req     CreateUserRequest
        setup   func(*MockUserRepo)
        wantErr error
    }{
        {
            name: "valid user",
            req:  CreateUserRequest{Name: "Alice", Email: "alice@example.com", Password: "secure123"},
            setup: func(m *MockUserRepo) {
                m.On("FindByEmail", mock.Anything, "alice@example.com").Return(nil, domain.ErrUserNotFound)
                m.On("Create", mock.Anything, mock.Anything).Return(nil)
            },
            wantErr: nil,
        },
        {
            name: "duplicate email",
            req:  CreateUserRequest{Name: "Alice", Email: "taken@example.com", Password: "secure123"},
            setup: func(m *MockUserRepo) {
                m.On("FindByEmail", mock.Anything, "taken@example.com").Return(&domain.User{}, nil)
            },
            wantErr: domain.ErrEmailTaken,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            repo := new(MockUserRepo)
            tt.setup(repo)
            svc := NewUserService(repo, &bcryptHasher{}, slog.Default())

            _, err := svc.Create(context.Background(), tt.req)

            if tt.wantErr != nil {
                assert.ErrorIs(t, err, tt.wantErr)
            } else {
                assert.NoError(t, err)
            }
        })
    }
}
```

## 环境变量

```bash
# Database
DATABASE_URL=postgres://user:pass@localhost:5432/myservice?sslmode=disable

# gRPC
GRPC_PORT=50051
REST_PORT=8080

# Auth
JWT_SECRET=           # 生产环境从保险库（vault）加载
TOKEN_EXPIRY=24h

# Observability
LOG_LEVEL=info        # debug, info, warn, error
OTEL_ENDPOINT=        # OpenTelemetry 收集器
```

## 测试策略

```bash
/go-test             # Go 的 TDD 工作流
/go-review           # Go 专用代码审查
/go-build            # 修复构建错误
```

### 测试命令

```bash
# Unit tests (fast, no external deps)
go test ./internal/... -short -count=1

# Integration tests (requires Docker for testcontainers)
go test ./internal/repository/... -count=1 -timeout 120s

# All tests with coverage
go test ./... -coverprofile=coverage.out -count=1
go tool cover -func=coverage.out  # 摘要
go tool cover -html=coverage.out  # 浏览器

# Race detector
go test ./... -race -count=1
```

## ECC 工作流

```bash
# Planning
/plan "Add rate limiting to user endpoints"

# Development
/go-test                  # 带 Go 特定模式的 TDD

# Review
/go-review                # Go 惯用法、错误处理、并发
/security-scan            # 密钥和漏洞扫描

# Before merge
go vet ./...
staticcheck ./...
```

## Git 工作流

- `feat:` 新功能、`fix:` 错误修复、`refactor:` 代码重构
- 从 `main` 创建功能分支，需要 PR
- CI：`go vet`、`staticcheck`、`go test -race`、`golangci-lint`
- 部署：CI 中构建 Docker 镜像，部署到 Kubernetes
