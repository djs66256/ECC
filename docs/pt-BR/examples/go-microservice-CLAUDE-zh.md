# Go 微服务 — 项目 CLAUDE.md

> 一个使用 Go、PostgreSQL、gRPC 和 Docker 的微服务真实示例。
> 将其复制到项目根目录并根据你的服务进行自定义。

## 项目概览

**技术栈 (Stack):** Go 1.22+、PostgreSQL、gRPC + REST (grpc-gateway)、Docker、sqlc（SQL 类型安全）、Wire（依赖注入）

**架构 (Architecture):** 采用整洁架构 (Clean Architecture)，包含 domain（领域）、repository（仓库）、service（服务）和 handler（处理器）各层。以 gRPC 作为主要传输协议，并通过 REST 网关为外部客户端提供服务。

## 关键规则

### Go 约定

- 遵循 Effective Go 和 Go Code Review Comments 指南
- 使用 `errors.New` / `fmt.Errorf` 配合 `%w` 进行错误包装 — 绝不对错误进行字符串匹配
- 不使用 `init()` 函数 — 在 `main()` 或构造函数中进行显式初始化
- 不使用可变全局状态 — 通过构造函数传递依赖
- Context 应作为第一个参数，并在所有层中传播

### 数据库

- 所有查询以纯 SQL 形式放在 `queries/` 中 — sqlc 生成类型安全的 Go 代码
- 数据库迁移 (Migrations) 放在 `migrations/` 中，使用 golang-migrate — 绝不直接修改数据库
- 通过 `pgx.Tx` 使用事务处理多步骤操作
- 所有查询必须使用参数化占位符 (`$1`、`$2`) — 绝不使用字符串格式化

### 错误处理

- 返回错误，不要使用 panic — panic 仅用于真正不可恢复的情况
- 包装错误时添加上下文：`fmt.Errorf("creating user: %w", err)`
- 在 `domain/errors.go` 中定义哨兵错误 (sentinel errors) 用于业务逻辑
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

- 代码或注释中不使用 emoji
- 导出的类型和函数必须包含文档注释 (doc comments)
- 保持函数在 50 行以内 — 提取辅助函数
- 对多分支逻辑使用表驱动测试 (table-driven tests)
- 信号通道优先使用 `struct{}`，而非 `bool`

## 文件结构

```
cmd/
  server/
    main.go              # 入口点，Wire 注入，优雅关闭
internal/
  domain/                # 业务类型和接口
    user.go              # 用户实体和仓库接口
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

### 仓库接口 (Repository Interface)

```go
type UserRepository interface {
    Create(ctx context.Context, user *User) error
    FindByID(ctx context.Context, id uuid.UUID) (*User, error)
    FindByEmail(ctx context.Context, email string) (*User, error)
    Update(ctx context.Context, user *User) error
    Delete(ctx context.Context, id uuid.UUID) error
}
```

### 依赖注入的服务 (Service with Dependency Injection)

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

### 表驱动测试 (Table-Driven Tests)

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
JWT_SECRET=           # 生产环境从 vault 加载
TOKEN_EXPIRY=24h

# Observability
LOG_LEVEL=info        # debug, info, warn, error
OTEL_ENDPOINT=        # OpenTelemetry collector
```

## 测试策略

```bash
/go-test             # Go 的 TDD 工作流
/go-review           # Go 特定代码审查
/go-build            # 修复构建错误
```

### 测试命令

```bash
# 单元测试（快速，无外部依赖）
go test ./internal/... -short -count=1

# 集成测试（需要 Docker 用于 testcontainers）
go test ./internal/repository/... -count=1 -timeout 120s

# 所有测试（含覆盖率）
go test ./... -coverprofile=coverage.out -count=1
go tool cover -func=coverage.out  # 摘要
go tool cover -html=coverage.out  # 浏览器查看

# 竞态检测
go test ./... -race -count=1
```

## ECC 工作流

```bash
# 规划
/plan "为用户端点添加限流"

# 开发
/go-test                  # 使用 Go 特定模式的 TDD

# 审查
/go-review                # Go 惯用法、错误处理、并发
/security-scan            # 密钥和漏洞扫描

# 合并前
go vet ./...
staticcheck ./...
```

## Git 流程

- `feat:` 新功能、`fix:` 错误修复、`refactor:` 代码重构
- 功能分支从 `main` 创建，必须通过 PR
- CI 流程：`go vet`、`staticcheck`、`go test -race`、`golangci-lint`
- 部署：CI 构建 Docker 镜像并发布到 Kubernetes
