# 开发工作流

> 本文档通过完整的特性开发流程（在 Git 操作之前进行）扩展了 [common/git-workflow.md](./git-workflow.md)。

Feature Implementation Workflow（特性实现工作流）定义了开发管线（pipeline）：研究、规划、TDD（测试驱动开发）、代码审查，然后提交到 Git。

## 特性实现工作流

0. **研究与复用** _（每次新实现前必须执行）_
   - **首先进行 GitHub 代码搜索：** 在编写新代码之前，运行 `gh search repos` 和 `gh search code` 查找现有实现、模板和模式（pattern）。
   - **其次查阅库文档：** 在实现之前，使用 Context7 或主要供应商文档验证 API 行为、包使用情况和版本特定细节。
   - **当前两者不足时使用 Exa：** 在 GitHub 搜索和主要文档之后，使用 Exa 进行更广泛的网络研究或探索。
   - **检查包注册表：** 在编写工具代码之前，搜索 npm、PyPI、crates.io 和其他注册表。优先使用经过测试的库，而不是自己实现解决方案。
   - **寻找可适配的实现：** 寻找能解决 80% 以上问题、可 fork、可移植或可封装的开源项目。
   - 当满足需求时，优先采用或移植经过验证的方案，而不是从头编写新代码。

1. **先规划**
   - 使用 **planner** agent 创建实现计划
   - 在编码前创建规划文档：PRD、architecture（架构设计）、system_design（系统设计）、tech_doc（技术文档）、task_list（任务列表）
   - 确定依赖关系和风险
   - 分阶段实施

2. **TDD 方法**
   - 使用 **tdd-guide** agent
   - 先编写测试（RED 阶段）
   - 实现功能以通过测试（GREEN 阶段）
   - 重构（IMPROVE 阶段）
   - 验证 80% 以上的覆盖率

3. **代码审查**
   - 编写代码后立即使用 **code-reviewer** agent
   - 处理 CRITICAL 和 HIGH 级别的问题
   - 尽可能修复 MEDIUM 级别的问题

4. **提交与推送**
   - 详细的提交信息
   - 遵循 Conventional commits（约定式提交）格式
   - 有关提交信息格式和 PR 流程，请参阅 [git-workflow.md](./git-workflow.md)
