# 常见模式 (Common Patterns)

## 骨架项目 (Skeleton Projects)

实施新功能时：
1. 寻找经过测试的骨架项目 (skeleton projects)
2. 使用并行 agent 评估选项：
   - 安全评估
   - 可扩展性分析
   - 相关性评分
   - 实施规划
3. 克隆最佳匹配作为基础
4. 在已验证的结构内迭代

## 设计模式 (Design Patterns)

### Repository 模式 (Repository Pattern)

将数据访问封装在一致的接口之后：
- 定义标准操作：findAll、findById、create、update、delete
- 具体实现 (concrete implementations) 处理存储细节（数据库、API、文件等）
- 业务逻辑依赖于抽象接口 (abstract interface)，而非存储机制
- 便于更换数据源，并通过 mock 简化测试

### API 响应格式 (API Response Format)

对所有 API 响应使用一致的封装结构：
- 添加成功/状态指示
- 添加数据载荷 (data payload，错误时为 null)
- 添加错误消息字段（成功时为 null）
- 为分页响应添加元数据 (metadata)：total、page、limit
