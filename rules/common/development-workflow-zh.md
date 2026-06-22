# 开发工作流 (Development Workflow)

> 本文档扩展了 [common/git-workflow.md](./git-workflow.md)，描述了在 git 操作之前发生的完整功能开发流程。

功能实现工作流 (Feature Implementation Workflow) 描述了开发管线：研究、规划、TDD（测试驱动开发）、代码审查，然后提交到 git。

## 功能实现工作流 (Feature Implementation Workflow)

0. **研究复用 (Research & Reuse)** _（在任何新实现之前必须执行）_
   - **优先进行 GitHub 代码搜索：** 在编写任何新代码之前，先运行 `gh search repos` 和 `gh search code` 查找现有实现、模板和模式。
   - **其次查阅库文档：** 在实现之前，使用 Context7 或主要供应商文档确认 API 行为、包使用和版本特定细节。
   - **仅当前两者不足时使用 Exa：** 在 GitHub 搜索和主要文档之后，再使用 Exa 进行更广泛的研究或发现。
   - **检查包注册表：** 在编写工具代码之前，搜索 npm、PyPI、crates.io 等注册表。优先使用经过实战检验的库而非手写方案。
   - **搜索可适配的实现：** 寻找能解决 80% 以上问题且可 fork、移植或封装的开源项目。
   - 在满足需求的前提下，优先采用或移植经过验证的方案，而非从头编写全新代码。

1. **先做规划 (Plan First)**
   - 使用 **planner** agent 创建实现计划
   - 在编码前生成规划文档：PRD（产品需求文档）、架构、系统设计、技术文档、任务清单
   - 识别依赖和风险
   - 分解为阶段

2. **TDD（测试驱动开发）方法**
   - 使用 **tdd-guide** agent
   - 先编写测试（RED 阶段）
   - 实现代码使测试通过（GREEN 阶段）
   - 重构（IMPROVE 阶段）
   - 验证 80% 以上覆盖率

3. **代码审查 (Code Review)**
   - 编写代码后立即使用 **code-reviewer** agent
   - 处理 CRITICAL 和 HIGH 级别的问题
   - 尽可能修复 MEDIUM 级别的问题

4. **提交与推送 (Commit & Push)**
   - 编写详细的提交消息
   - 遵循 conventional commits 格式
   - 查看 [git-workflow.md](./git-workflow.md) 了解提交消息格式和 PR 流程

5. **审查前检查 (Pre-Review Checks)**
   - 验证所有自动化检查（CI/CD）均已通过
   - 解决所有合并冲突
   - 确保分支与目标分支保持同步
   - 仅在这些检查通过后请求审查
