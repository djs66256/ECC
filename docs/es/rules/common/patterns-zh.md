# 通用模式 (Common Patterns)

## 骨架项目 (Scaffold Projects)

在实现新功能时：
1. 寻找经过实战检验的骨架项目
2. 使用并行代理评估各项选项：
   - 安全性评估
   - 可扩展性分析
   - 相关性评分
   - 实现计划
3. 克隆最佳匹配作为基础
4. 在经测试的结构内迭代开发

## 设计模式 (Design Patterns)

### 仓库模式 (Repository Pattern)

将数据访问封装在一致的接口之后：
- 定义标准操作：findAll、findById、create、update、delete
- 具体实现负责处理存储细节（数据库、API、文件等）
- 业务逻辑依赖于抽象接口，而非存储机制
- 允许轻松切换数据源，并通过模拟（mock）简化测试

### API 响应格式 (API Response Format)

对所有 API 响应使用一致的封装格式：
- 包含成功/状态指示器
- 包含数据负载（错误时为 null）
- 包含错误消息字段（成功时为 null）
- 包含分页响应的元数据（total、page、limit）
