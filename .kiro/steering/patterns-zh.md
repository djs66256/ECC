---
inclusion: auto
description: 常用设计模式，包括仓库模式、API 响应格式和骨架项目方法
translated_from: patterns.md
translated_at: 2026-06-21
---

# 常用模式 (Common Patterns)

## 骨架项目 (Skeleton Projects)

在实现新功能时：
1. 搜索经过实战检验的骨架项目
2. 使用并行 agent 评估选项：
   - 安全评估
   - 可扩展性分析
   - 相关性评分
   - 实现规划
3. 克隆最匹配的项目作为基础
4. 在成熟的架构内进行迭代

## 设计模式 (Design Patterns)

### 仓库模式 (Repository Pattern)

将数据访问封装在一致的接口之后：
- 定义标准操作：findAll、findById、create、update、delete
- 具体实现处理存储细节（数据库、API、文件等）
- 业务逻辑依赖于抽象接口，而非存储机制
- 便于切换数据源，并通过 mock 简化测试

### API 响应格式 (API Response Format)

对所有 API 响应使用一致的数据信封：
- 包含成功/状态指示器
- 包含数据负载（出错时为 null）
- 包含错误消息字段（成功时为 null）
- 包含分页响应的元数据（total、page、limit）
