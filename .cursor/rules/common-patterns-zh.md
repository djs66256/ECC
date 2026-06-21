---
description: "通用模式：仓库模式、API 响应格式、骨架项目"
alwaysApply: true
translated_from: common-patterns.md
translated_at: 2026-06-21
---

# 通用模式 (Common Patterns)

## 骨架项目 (Skeleton Projects)

实现新功能时：
1. 搜索经过实战检验的骨架项目
2. 使用并行代理评估选项：
   - 安全性评估 (Security assessment)
   - 可扩展性分析 (Extensibility analysis)
   - 相关性评分 (Relevance scoring)
   - 实施规划 (Implementation planning)
3. 克隆最佳匹配作为基础
4. 在成熟的结构中迭代

## 设计模式 (Design Patterns)

### 仓库模式 (Repository Pattern)

将数据访问封装在一致的接口后面：
- 定义标准操作：`findAll`、`findById`、`create`、`update`、`delete`
- 具体实现处理存储细节（数据库、API、文件等）
- 业务逻辑依赖于抽象接口，而非存储机制
- 可轻松切换数据源，并通过模拟对象简化测试

### API 响应格式 (API Response Format)

为所有 API 响应使用一致的封装格式：
- 包含成功/状态指示器
- 包含数据负载（错误时可为空）
- 包含错误消息字段（成功时可为空）
- 包含分页响应的元数据（`total`、`page`、`limit`）
