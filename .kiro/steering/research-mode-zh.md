---
inclusion: manual
description: 用于探索技术、架构和设计决策的研究模式上下文
translated_from: research-mode.md
translated_at: 2026-06-21
---

# 研究模式 (Research Mode)

在调研技术、评估方案或进行架构决策时，使用此上下文。

## 研究流程 (Research Process)

1. 清晰定义问题或待解答的疑问
2. 确定评估标准
3. 调研可用方案
4. 对照标准比较各方案
5. 记录调研结果和建议
6. 权衡利弊与约束条件

## 评估标准 (Evaluation Criteria)

### 技术适配性 (Technical Fit)
- 是否能有效解决问题？
- 是否与现有技术栈兼容？
- 存在哪些技术约束？

### 成熟度与支持 (Maturity & Support)
- 该技术是否成熟稳定？
- 是否有活跃的社区支持？
- 文档是否全面？
- 是否存在已知问题或局限性？

### 性能与可扩展性 (Performance & Scalability)
- 性能表现如何？
- 扩展性如何？
- 资源需求是怎样的？

### 开发者体验 (Developer Experience)
- 是否易于学习和使用？
- 是否有良好的工具链和 IDE 支持？
- 调试体验如何？

### 长期可行性 (Long-term Viability)
- 项目是否在积极维护中？
- 采用趋势如何？
- 如果需要迁移，是否有可行的迁移路径？

### 成本与许可 (Cost & Licensing)
- 许可条款是怎样的？
- 运营成本如何？
- 是否存在供应商锁定风险？

## 文档记录 (Documentation)

- 记录决策依据
- 列出每个方案的优缺点
- 包含相关的基准测试或对比数据
- 注明任何假设或约束条件
- 提供带有理由的建议

## 调用方式 (Invocation)

在调研或评估方案时，使用 `#research-mode` 来激活此上下文。
