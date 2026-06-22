---
paths:
  - "**/app/**/*.py"
  - "**/fastapi/**/*.py"
  - "**/*_api.py"
translated_from: fastapi.md
translated_at: 2026-06-22
---
# FastAPI 规则

在遵循通用 Python 规则的基础上，对 FastAPI 项目使用以下规则。

## 结构

- 在 `create_app()` 中构建应用。
- 保持路由层精简；将持久化和业务行为移至服务层或 CRUD 辅助函数。
- 将请求模式、更新模式和响应模式分开定义。
- 将会话和认证放在依赖项中。

## 异步

- 对于执行 I/O 操作的端点，使用 `async def`。
- 在异步端点中使用异步数据库和异步 HTTP 客户端。
- 不要在异步路由中调用 `requests`、同步 SQLAlchemy 会话或阻塞式文件/网络操作。

## 依赖注入

```python
@router.get("/users/{user_id}")
async def get_user(
    user_id: str,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    ...
```

不要在路由处理器内部创建 `SessionLocal()` 或长生命周期客户端。

## 模式（Schemas）

- 永远不要在响应模型中包含密码、密码哈希、访问令牌、刷新令牌或内部认证状态。
- 在返回业务数据的端点上使用 `response_model`。
- 当 Pydantic 能够表达校验规则时，使用字段约束而非手写验证逻辑。

## 安全

- 保持 CORS 来源与环境相关。
- 不要将通配符来源与带凭证的 CORS 结合使用。
- 验证 JWT 的过期时间、签发者、受众和算法。
- 对认证和写密集型端点进行速率限制。
- 从日志中抹除凭据、Cookie、授权标头和令牌。

## 测试

- 重写 `Depends` 所引用的具体依赖。
- 在测试之后清除 `app.dependency_overrides`。
- 对于异步应用，优先使用异步测试客户端。

参见技能：`fastapi-patterns`。
