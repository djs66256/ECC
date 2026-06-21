---
description: 对 FastAPI 应用进行架构、异步正确性、依赖注入、Pydantic 模式、安全性、性能和可测试性方面的审查。
translated_from: fastapi-review.md
translated_at: 2026-06-21
---

# FastAPI 审查

调用 `fastapi-reviewer` agent 进行专项 FastAPI 审查。

## 使用方法

```text
/fastapi-review [file-or-directory]
```

## 审查领域

- 应用工厂、路由边界、中间件和异常处理器。
- Pydantic 请求与响应模式的分离。
- 数据库会话、认证、分页和设置的依赖注入。
- 异步数据库和外部 HTTP 模式。
- CORS、认证、速率限制、日志记录和密钥处理。
- OpenAPI 元数据和文档化的响应模型。
- 测试客户端设置和依赖覆盖（dependency overrides）。

## 预期输出

```text
[SEVERITY] Short issue title
File: path/to/file.py:42
Issue: What is wrong and why it matters.
Fix: Concrete change to make.
```

## 相关资源

- Agent：`fastapi-reviewer`
- Skill：`fastapi-patterns`
- 命令：`/python-review`
- Skill：`security-scan`
