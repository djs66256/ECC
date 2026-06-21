---
translated_from: test-coverage.md
translated_at: 2026-06-21
---

# 测试覆盖率

分析测试覆盖率，并生成缺失的测试。

1. 带覆盖率运行测试：npm test --coverage 或 pnpm test --coverage

2. 分析覆盖率报告 (coverage/coverage-summary.json)

3. 识别覆盖率低于80%阈值的文件

4. 对每个覆盖率不足的文件：
   - 分析未经测试的代码路径
   - 生成函数的单元测试
   - 生成API的集成测试
   - 生成关键流程的E2E测试

5. 验证新测试是否通过

6. 显示覆盖率指标的前后对比

7. 确保整个项目覆盖率在80%以上

重点事项：
- 快乐路径场景
- 错误处理 (Error Handling)
- 边界情况（null、undefined、空值）
- 边界条件
