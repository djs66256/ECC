---
description: 审查FastAPI应用程序的架构、async正确性、依赖注入、Pydantic模式、安全性、性能和可测试性。
translated_from: fastapi-review.md
translated_at: 2026-06-21
---

# FastAPI 审查

调用 `fastapi-reviewer` 代理执行有针对性的 FastAPI 审查。

## 使用方法

```text
/fastapi-review [文件或目录]
```

## 审查领域

- 应用工厂、路由边界、中间件、异常处理器。
- Pydantic 请求与响应模式的分离。
- 数据库会话、认证、分页、配置的依赖注入。
- 异步数据库与外部 HTTP 模式。
- CORS、认证、速率限制、日志记录、密钥处理。
- OpenAPI 元数据与文档化的响应模型。
- 测试客户端设置与依赖项覆盖。

## 预期输出

```text
[SEVERITY] 问题的简短标题
File: path/to/file.py:42
Issue: 问题是什么以及为什么重要。
Fix: 应实施的具体变更。
```

## 相关

- 代理: `fastapi-reviewer`
- 技能: `fastapi-patterns`
- 命令: `/python-review`
- 技能: `security-scan`
