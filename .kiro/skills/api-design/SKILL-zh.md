---
name: api-design
description: >
  面向生产环境的 REST API 设计模式，涵盖资源命名、状态码、分页、过滤、错误响应、版本控制和速率限制。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# API 设计模式 (API Design Patterns)

关于设计一致、对开发者友好的 REST API 的约定与最佳实践。

## 何时启用

- 设计新的 API 端点
- 审查现有 API 契约
- 添加分页、过滤或排序功能
- 实现 API 的错误处理
- 规划 API 版本控制策略
- 构建面向公众或合作伙伴的 API

## 资源设计 (Resource Design)

### URL 结构 (URL Structure)

```
# 资源名称为名词、复数、小写、kebab-case 格式
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PUT    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id

# 表示关联关系的子资源
GET    /api/v1/users/:id/orders
POST   /api/v1/users/:id/orders

# 无法映射到 CRUD 的操作（谨慎使用动词）
POST   /api/v1/orders/:id/cancel
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
```

### 命名规则 (Naming Rules)

```
# 推荐写法
/api/v1/team-members          # 多词资源使用 kebab-case
/api/v1/orders?status=active  # 使用查询参数进行过滤
/api/v1/users/123/orders      # 使用嵌套资源表示所属关系

# 不推荐写法
/api/v1/getUsers              # URL 中包含动词
/api/v1/user                  # 使用单数（应采用复数形式）
/api/v1/team_members          # URL 中使用 snake_case
/api/v1/users/123/getOrders   # 嵌套资源中使用动词
```

## HTTP 方法与状态码 (HTTP Methods and Status Codes)

### 方法语义 (Method Semantics)

| 方法 | 幂等 | 安全 | 用途 |
|--------|-----------|------|---------|
| GET | 是 | 是 | 获取资源 |
| POST | 否 | 否 | 创建资源、触发操作 |
| PUT | 是 | 否 | 完整替换资源 |
| PATCH | 否* | 否 | 部分更新资源 |
| DELETE | 是 | 否 | 删除资源 |

*通过正确实现可使 PATCH 具有幂等性

### 状态码参考 (Status Code Reference)

```
# 成功响应
200 OK                    — GET、PUT、PATCH（包含响应体）
201 Created               — POST（包含 Location 标头）
204 No Content            — DELETE、PUT（无响应体）

# 客户端错误
400 Bad Request           — 校验失败、JSON 格式错误
401 Unauthorized          — 缺少或无效的身份验证
403 Forbidden             — 已验证但未获授权
404 Not Found             — 资源不存在
409 Conflict              — 重复条目、状态冲突
422 Unprocessable Entity  — 语义无效（JSON 格式正确但数据有误）
429 Too Many Requests     — 超出速率限制

# 服务器错误
500 Internal Server Error — 意外故障（绝不暴露细节）
502 Bad Gateway           — 上游服务故障
503 Service Unavailable   — 临时过载，包含 Retry-After 标头
```

### 常见错误 (Common Mistakes)

```
# 不推荐：一律返回 200
{ "status": 200, "success": false, "error": "Not found" }

# 推荐：按语义使用 HTTP 状态码
HTTP/1.1 404 Not Found
{ "error": { "code": "not_found", "message": "User not found" } }

# 不推荐：对校验错误返回 500
# 推荐：返回 400 或 422 并附带字段级详细信息

# 不推荐：对已创建资源返回 200
# 推荐：返回 201 并包含 Location 标头
HTTP/1.1 201 Created
Location: /api/v1/users/abc-123
```

## 响应格式 (Response Format)

### 成功响应 (Success Response)

```json
{
  "data": {
    "id": "abc-123",
    "email": "alice@example.com",
    "name": "Alice",
    "created_at": "2025-01-15T10:30:00Z"
  }
}
```

### 集合响应（含分页）(Collection Response with Pagination)

```json
{
  "data": [
    { "id": "abc-123", "name": "Alice" },
    { "id": "def-456", "name": "Bob" }
  ],
  "meta": {
    "total": 142,
    "page": 1,
    "per_page": 20,
    "total_pages": 8
  },
  "links": {
    "self": "/api/v1/users?page=1&per_page=20",
    "next": "/api/v1/users?page=2&per_page=20",
    "last": "/api/v1/users?page=8&per_page=20"
  }
}
```

### 错误响应 (Error Response)

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address",
        "code": "invalid_format"
      },
      {
        "field": "age",
        "message": "Must be between 0 and 150",
        "code": "out_of_range"
      }
    ]
  }
}
```

### 响应封装变体 (Response Envelope Variants)

```typescript
// 选项 A：带数据封装（推荐用于公共 API）
interface ApiResponse<T> {
  data: T;
  meta?: PaginationMeta;
  links?: PaginationLinks;
}

interface ApiError {
  error: {
    code: string;
    message: string;
    details?: FieldError[];
  };
}

// 选项 B：扁平响应（更简单，常用于内部 API）
// Success: just return the resource directly
// Error: return error object
// Distinguish by HTTP status code
```

## 分页 (Pagination)

### 基于偏移量（简单）(Offset-Based)

```
GET /api/v1/users?page=2&per_page=20

# Implementation
SELECT * FROM users
ORDER BY created_at DESC
LIMIT 20 OFFSET 20;
```

**优点：** 易于实现，支持"跳转到第 N 页"
**缺点：** 大数据偏移量时性能差（OFFSET 100000），并发插入时结果不一致

### 基于游标（可扩展）(Cursor-Based)

```
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20

# Implementation
SELECT * FROM users
WHERE id > :cursor_id
ORDER BY id ASC
LIMIT 21;  -- fetch one extra to determine has_next
```

```json
{
  "data": [...],
  "meta": {
    "has_next": true,
    "next_cursor": "eyJpZCI6MTQzfQ"
  }
}
```

**优点：** 无论位置如何性能一致，并发插入时稳定
**缺点：** 无法跳转到任意页，游标不透明

### 何时使用哪种方式

| 使用场景 | 分页类型 |
|----------|----------------|
| 管理后台、小数据集（<1 万条） | 偏移量 |
| 无限滚动、信息流、大数据集 | 游标 |
| 公共 API | 游标（默认），可选偏移量 |
| 搜索结果 | 偏移量（用户期望页码） |

## 过滤、排序与搜索 (Filtering, Sorting, and Search)

### 过滤 (Filtering)

```
# 简单等值匹配
GET /api/v1/orders?status=active&customer_id=abc-123

# 比较运算符（使用方括号表示法）
GET /api/v1/products?price[gte]=10&price[lte]=100
GET /api/v1/orders?created_at[after]=2025-01-01

# 多个值（逗号分隔）
GET /api/v1/products?category=electronics,clothing

# 嵌套字段（点号表示法）
GET /api/v1/orders?customer.country=US
```

### 排序 (Sorting)

```
# 单字段（前缀 - 表示降序）
GET /api/v1/products?sort=-created_at

# 多字段（逗号分隔）
GET /api/v1/products?sort=-featured,price,-created_at
```

### 全文搜索 (Full-Text Search)

```
# 搜索查询参数
GET /api/v1/products?q=wireless+headphones

# 按字段搜索
GET /api/v1/users?email=alice
```

### 稀疏字段集 (Sparse Fieldsets)

```
# 仅返回指定字段（减少数据量）
GET /api/v1/users?fields=id,name,email
GET /api/v1/orders?fields=id,total,status&include=customer.name
```

## 身份验证与授权 (Authentication and Authorization)

### 基于令牌的身份验证 (Token-Based Auth)

```
# Bearer 令牌，通过 Authorization 标头传递
GET /api/v1/users
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...

# API 密钥（用于服务器间通信）
GET /api/v1/data
X-API-Key: sk_live_abc123
```

### 授权模式 (Authorization Patterns)

```typescript
// 资源级：检查所有权
app.get("/api/v1/orders/:id", async (req, res) => {
  const order = await Order.findById(req.params.id);
  if (!order) return res.status(404).json({ error: { code: "not_found" } });
  if (order.userId !== req.user.id) return res.status(403).json({ error: { code: "forbidden" } });
  return res.json({ data: order });
});

// 角色级：检查权限
app.delete("/api/v1/users/:id", requireRole("admin"), async (req, res) => {
  await User.delete(req.params.id);
  return res.status(204).send();
});
```

## 速率限制 (Rate Limiting)

### 标头 (Headers)

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000

# 超出限制时
HTTP/1.1 429 Too Many Requests
Retry-After: 60
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Try again in 60 seconds."
  }
}
```

### 速率限制等级 (Rate Limit Tiers)

| 等级 | 限制 | 窗口 | 使用场景 |
|------|-------|--------|----------|
| 匿名用户 (Anonymous) | 30/分钟 | 按 IP | 公共端点 |
| 已认证用户 (Authenticated) | 100/分钟 | 按用户 | 标准 API 访问 |
| 高级用户 (Premium) | 1000/分钟 | 按 API 密钥 | 付费 API 计划 |
| 内部服务 (Internal) | 10000/分钟 | 按服务 | 服务间通信 |

## 版本控制 (Versioning)

### URL 路径版本控制（推荐）(URL Path Versioning)

```
/api/v1/users
/api/v2/users
```

**优点：** 明确、易于路由、可缓存
**缺点：** 版本间 URL 会变化

### 标头版本控制 (Header Versioning)

```
GET /api/users
Accept: application/vnd.myapp.v2+json
```

**优点：** URL 干净整洁
**缺点：** 测试困难、容易遗漏

### 版本控制策略 (Versioning Strategy)

```
1. 从 /api/v1/ 开始——在确实需要之前不要引入版本
2. 最多维护 2 个活跃版本（当前版本 + 上一版本）
3. 弃用时间线：
   - 宣布弃用（公共 API 提前 6 个月通知）
   - 添加 Sunset 标头：Sunset: Sat, 01 Jan 2026 00:00:00 GMT
   - 日落日期后返回 410 Gone
4. 非破坏性变更无需新版本：
   - 向响应中添加新字段
   - 添加新的可选查询参数
   - 添加新的端点
5. 破坏性变更需要新版本：
   - 删除或重命名字段
   - 更改字段类型
   - 更改 URL 结构
   - 更改身份验证方式
```

## 实现模式 (Implementation Patterns)

### TypeScript (Next.js API 路由)

```typescript
import { z } from "zod";
import { NextRequest, NextResponse } from "next/server";

const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
});

export async function POST(req: NextRequest) {
  const body = await req.json();
  const parsed = createUserSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({
      error: {
        code: "validation_error",
        message: "Request validation failed",
        details: parsed.error.issues.map(i => ({
          field: i.path.join("."),
          message: i.message,
          code: i.code,
        })),
      },
    }, { status: 422 });
  }

  const user = await createUser(parsed.data);

  return NextResponse.json(
    { data: user },
    {
      status: 201,
      headers: { Location: `/api/v1/users/${user.id}` },
    },
  );
}
```

### Python (Django REST Framework)

```python
from rest_framework import serializers, viewsets, status
from rest_framework.response import Response

class CreateUserSerializer(serializers.Serializer):
    email = serializers.EmailField()
    name = serializers.CharField(max_length=100)

class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "email", "name", "created_at"]

class UserViewSet(viewsets.ModelViewSet):
    serializer_class = UserSerializer
    permission_classes = [IsAuthenticated]

    def get_serializer_class(self):
        if self.action == "create":
            return CreateUserSerializer
        return UserSerializer

    def create(self, request):
        serializer = CreateUserSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        user = UserService.create(**serializer.validated_data)
        return Response(
            {"data": UserSerializer(user).data},
            status=status.HTTP_201_CREATED,
            headers={"Location": f"/api/v1/users/{user.id}"},
        )
```

### Go (net/http)

```go
func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        writeError(w, http.StatusBadRequest, "invalid_json", "Invalid request body")
        return
    }

    if err := req.Validate(); err != nil {
        writeError(w, http.StatusUnprocessableEntity, "validation_error", err.Error())
        return
    }

    user, err := h.service.Create(r.Context(), req)
    if err != nil {
        switch {
        case errors.Is(err, domain.ErrEmailTaken):
            writeError(w, http.StatusConflict, "email_taken", "Email already registered")
        default:
            writeError(w, http.StatusInternalServerError, "internal_error", "Internal error")
        }
        return
    }

    w.Header().Set("Location", fmt.Sprintf("/api/v1/users/%s", user.ID))
    writeJSON(w, http.StatusCreated, map[string]any{"data": user})
}
```

## API 设计检查清单 (API Design Checklist)

在发布新端点之前：

- [ ] 资源 URL 符合命名规范（复数、kebab-case、不含动词）
- [ ] 使用正确的 HTTP 方法（GET 用于读取、POST 用于创建等）
- [ ] 返回适当的状态码（不一律返回 200）
- [ ] 使用 Schema 进行输入校验（Zod、Pydantic、Bean Validation）
- [ ] 错误响应采用包含错误码和消息的标准格式
- [ ] 列表端点已实现分页（游标或偏移量）
- [ ] 已要求身份验证（或已明确标记为公开）
- [ ] 已检查授权（用户只能访问自己的资源）
- [ ] 已配置速率限制
- [ ] 响应不泄露内部细节（堆栈跟踪、SQL 错误）
- [ ] 与现有端点命名风格一致（camelCase 或 snake_case）
- [ ] 已编写文档（更新 OpenAPI/Swagger 规范）
