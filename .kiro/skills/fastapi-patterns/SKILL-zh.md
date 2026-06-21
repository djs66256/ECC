---
name: fastapi-patterns
description: FastAPI 模式：异步 API、依赖注入、Pydantic 请求与响应模型、OpenAPI 文档、测试、安全性及生产就绪
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# FastAPI 模式 (FastAPI Patterns)

面向生产的 FastAPI 服务模式。

## 何时使用 (When to Use)

- 构建或审查 FastAPI 应用。
- 拆分路由（routers）、模式（schemas）、依赖（dependencies）和数据库访问层。
- 编写调用数据库或外部服务的异步端点。
- 添加认证、授权、OpenAPI 文档、测试或部署配置。
- 检查 FastAPI PR 中是否有可复制的示例及生产环境风险。

## 工作原理 (How It Works)

将 FastAPI 应用视为一层轻量 HTTP 层，其下层依赖显式的依赖项和服务代码：

- `main.py` 负责应用构建、中间件、异常处理和路由注册。
- `schemas/` 负责 Pydantic 请求和响应模型。
- `dependencies.py` 负责数据库、认证、分页及请求作用域的依赖项。
- `services/` 或 `crud/` 负责业务逻辑和持久化操作。
- `tests/` 通过覆盖依赖项而非打开生产资源。

优先使用小型路由和显式的 `response_model` 声明。避免将原始 ORM 对象、密钥和框架全局变量暴露在响应模式中。

## 项目布局 (Project Layout)

```text
app/
|-- main.py
|-- config.py
|-- dependencies.py
|-- exceptions.py
|-- api/
|   `-- routes/
|       |-- users.py
|       `-- health.py
|-- core/
|   |-- security.py
|   `-- middleware.py
|-- db/
|   |-- session.py
|   `-- crud.py
|-- models/
|-- schemas/
`-- tests/
```

## 应用工厂 (Application Factory)

使用工厂函数，以便测试和工作进程可以在受控配置下构建应用。

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.api.routes import health, users
from app.config import settings
from app.db.session import close_db, init_db
from app.exceptions import register_exception_handlers


@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db()
    yield
    await close_db()


def create_app() -> FastAPI:
    app = FastAPI(
        title=settings.api_title,
        version=settings.api_version,
        lifespan=lifespan,
    )

    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.cors_origins,
        allow_credentials=bool(settings.cors_origins),
        allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
        allow_headers=["Authorization", "Content-Type"],
    )

    register_exception_handlers(app)
    app.include_router(health.router, prefix="/health", tags=["health"])
    app.include_router(users.router, prefix="/api/v1/users", tags=["users"])
    return app


app = create_app()
```

不要同时使用 `allow_origins=["*"]` 和 `allow_credentials=True`；浏览器会拒绝这种组合，且 Starlette 不允许在凭证请求中使用通配符来源。

## Pydantic 模式 (Pydantic Schemas)

将请求、更新和响应模型分开维护。

```python
from datetime import datetime
from typing import Annotated
from uuid import UUID

from pydantic import BaseModel, ConfigDict, EmailStr, Field


class UserBase(BaseModel):
    email: EmailStr
    full_name: Annotated[str, Field(min_length=1, max_length=100)]


class UserCreate(UserBase):
    password: Annotated[str, Field(min_length=12, max_length=128)]


class UserUpdate(BaseModel):
    email: EmailStr | None = None
    full_name: Annotated[str | None, Field(min_length=1, max_length=100)] = None


class UserResponse(UserBase):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    created_at: datetime
    updated_at: datetime
```

响应模型绝不能包含密码哈希、访问令牌、刷新令牌或内部授权状态。

## 依赖注入 (Dependencies)

使用依赖注入管理请求作用域内的资源。

```python
from collections.abc import AsyncIterator
from uuid import UUID

from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.security import decode_token
from app.db.session import session_factory
from app.models.user import User


oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")


async def get_db() -> AsyncIterator[AsyncSession]:
    async with session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise


async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db),
) -> User:
    payload = decode_token(token)
    user_id = UUID(payload["sub"])
    user = await db.get(User, user_id)
    if user is None:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED, detail="Invalid token")
    return user
```

避免在路由处理函数内部直接创建会话、客户端或凭证。

## 异步端点 (Async Endpoints)

当路由处理函数执行 I/O 操作时保持异步，并在其中使用异步库。

```python
from fastapi import APIRouter, Depends, Query
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.dependencies import get_current_user, get_db
from app.models.user import User
from app.schemas.user import UserResponse


router = APIRouter()


@router.get("/", response_model=list[UserResponse])
async def list_users(
    limit: int = Query(default=50, ge=1, le=100),
    offset: int = Query(default=0, ge=0),
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    result = await db.execute(
        select(User).order_by(User.created_at.desc()).limit(limit).offset(offset)
    )
    return result.scalars().all()
```

在异步处理函数中使用 `httpx.AsyncClient` 进行外部 HTTP 调用。不要在异步路由中调用 `requests`。

## 错误处理 (Error Handling)

集中管理领域异常，保持响应结构稳定。

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse


class ApiError(Exception):
    def __init__(self, status_code: int, code: str, message: str):
        self.status_code = status_code
        self.code = code
        self.message = message


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(ApiError)
    async def api_error_handler(request: Request, exc: ApiError):
        return JSONResponse(
            status_code=exc.status_code,
            content={"error": {"code": exc.code, "message": exc.message}},
        )
```

## OpenAPI 自定义 (OpenAPI Customization)

将自定义 OpenAPI 可调用对象赋值给 `app.openapi`；不要仅仅调用一次该函数。

```python
from fastapi import FastAPI
from fastapi.openapi.utils import get_openapi


def install_openapi(app: FastAPI) -> None:
    def custom_openapi():
        if app.openapi_schema:
            return app.openapi_schema
        app.openapi_schema = get_openapi(
            title="Service API",
            version="1.0.0",
            routes=app.routes,
        )
        return app.openapi_schema

    app.openapi = custom_openapi
```

## 测试 (Testing)

覆盖 `Depends` 所使用的依赖项，而不是覆盖路由处理函数从未引用的内部辅助函数。

```python
import pytest
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession

from app.dependencies import get_db
from app.main import create_app


@pytest.fixture
async def client(test_session: AsyncSession):
    app = create_app()

    async def override_get_db():
        yield test_session

    app.dependency_overrides[get_db] = override_get_db
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as test_client:
        yield test_client
    app.dependency_overrides.clear()
```

## 安全检查清单 (Security Checklist)

- 使用 `argon2-cffi`、`bcrypt` 或当前兼容 passlib 的哈希器对密码进行哈希处理。
- 验证 JWT 的签发者（issuer）、受众（audience）、过期时间（expiry）和签名算法。
- 将 CORS 来源配置为与环境相关。
- 对认证和写密集型端点设置速率限制。
- 对所有请求体使用 Pydantic 模型。
- 使用 ORM 参数绑定或 SQLAlchemy Core 表达式；绝不要使用 f-string 拼接 SQL。
- 从日志中删除令牌、授权头、Cookie 和密码。
- 在 CI 中运行依赖项审计工具。

## 性能检查清单 (Performance Checklist)

- 显式配置数据库连接池。
- 为列表端点添加分页功能。
- 注意 N+1 查询，有意识地使用即时加载（eager loading）。
- 在异步路径中使用异步 HTTP/数据库客户端。
- 在检查负载大小和 CPU 权衡后再添加压缩。
- 将稳定的昂贵读取结果缓存起来，并配合显式的失效策略。

## 示例 (Examples)

将这些示例作为模式参考，而非项目范围的模板：

- 应用工厂：在 `create_app` 中统一配置中间件和路由。
- 模式拆分：`UserCreate`、`UserUpdate` 和 `UserResponse` 拥有不同的职责。
- 依赖覆盖：测试直接覆盖 `get_db`。
- OpenAPI 自定义：将 `app.openapi = custom_openapi` 进行赋值。

## 参见 (See Also)

- Agent: `fastapi-reviewer`
- Command: `/fastapi-review`
- Skill: `python-patterns`
- Skill: `python-testing`
- Skill: `api-design`
