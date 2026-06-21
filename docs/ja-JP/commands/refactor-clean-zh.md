---
translated_from: refactor-clean.md
translated_at: 2026-06-21
---

# Refactor Clean

在测试验证中安全地识别并删除死代码 (dead code)：

1. 运行死代码分析工具：
   - knip：检测未使用的导出和文件
   - depcheck：检测未使用的依赖项
   - ts-prune：检测未使用的 TypeScript 导出

2. 在 .reports/dead-code-analysis.md 生成全面的分析报告

3. 将发现按重要程度分类：
   - SAFE：测试文件、未使用的工具
   - CAUTION：API 路由、组件
   - DANGER：配置文件、主入口点

4. 仅建议安全删除

5. 每次删除前：
   - 运行完整的测试套件
   - 确认测试通过
   - 应用更改
   - 重新运行测试
   - 如果测试失败则回滚

6. 显示已清理项目的摘要

请务必先运行测试，不要直接删除代码！
