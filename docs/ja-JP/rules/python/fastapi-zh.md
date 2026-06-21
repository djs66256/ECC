---
paths:
  - "**/app/**/*.py"
  - "**/fastapi/**/*.py"
  - "**/*_api.py"
translated_from: fastapi.md
translated_at: 2026-06-21
---
# FastAPI 规则

在 FastAPI 项目中，请将这些规则与通用 Python 规则结合使用。

## 结构

- 将应用的构建放在 `create_app()` 中。
- 保持路由器精简；将持久化和业务逻辑移至服务或 CRUD 辅助函数中。
- 分离请求模式、更新模式和响应模式。
- 将数据库会话和认证放在依赖项中。

## 异步

- 对于执行 I/O 的端点，使用 `async def`。
- 在异步端点中使用异步数据库客户端和 HTTP 客户端。
- 不要从异步路由中调用 `requests`、同步 SQLAlchemy 会话或阻塞文件/网络操作。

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

不要在路由处理器中创建 `SessionLocal()` 或长生命周期客户端。

## 模式

- 不要在响应模型中包含密码、密码哈希、访问令牌、刷新令牌和内部认证状态。
- 对于返回应用程序数据的端点，使用 `response_model`。
- 如果可以通过 Pydantic 表达规则，使用字段约束代替手写验证。

## 安全

- CORS 来源应为环境特定。
- 不要将通配符来源与带凭证的 CORS 结合使用。
- 验证 JWT 的过期时间、签发者、受众和算法。
- 对认证和写负载高的端点应用速率限制。
- 从日志中移除认证信息、Cookie、Authorization 标头和令牌。

## 测试

- 覆盖 `Depends` 中使用的确切依赖项。
- 测试后清理 `app.dependency_overrides`。
- 对于异步应用程序，优先使用异步测试客户端。

请参阅技能：`fastapi-patterns`。
