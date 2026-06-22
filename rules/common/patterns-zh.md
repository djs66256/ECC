---
translated_from: patterns.md
translated_at: 2026-06-22
---

# 通用模式 (Common Patterns)

## 骨架项目 (Skeleton Projects)

在实现新功能时：
1. 寻找经过实战检验的骨架项目
2. 使用并行 Agent 评估候选方案：
   - 安全性评估
   - 可扩展性分析
   - 相关性评分
   - 实现方案规划
3. 克隆最佳匹配作为基础
4. 在经过验证的结构内进行迭代

## 设计模式 (Design Patterns)

### 仓储模式 (Repository Pattern)

将数据访问封装在一致的接口之后：
- 定义标准操作：findAll、findById、create、update、delete
- 具体实现负责处理存储细节（数据库、API、文件等）
- 业务逻辑依赖于抽象接口，而非存储机制
- 便于轻松切换数据源，并简化使用模拟对象 (mock) 进行测试

### API 响应格式 (API Response Format)

为所有 API 响应使用一致的封装结构：
- 包含成功/状态指示器
- 包含数据负载（出错时可为空）
- 包含错误消息字段（成功时可为空）
- 包含分页响应的元数据（total、page、limit）
