# Hermes / OpenClaw 到 ECC 迁移指南

本文档是一份公开迁移指南，用于将 Hermes 或 OpenClaw 风格的操作员设置迁移到当前 ECC 模型。

目标不是逐字节复现一个私有操作员工作区。

目标是保留有用的工作流接口：

- 可复用的技能 (skills)
- 稳定的自动化入口点
- 跨工具链的可移植性
- 调度器 / 提醒 / 分发
- 持久化的上下文和操作员记忆 (operator memory)

同时移除应保持私有的部分：

- 密钥 (secrets)
- 个人数据集
- 账户令牌
- 仅限本地的业务工件

## 迁移论点

将 Hermes 和 OpenClaw 视作源系统，而非最终运行时环境。

ECC 是持久的公共系统：

- 技能 (skills)
- 代理 (agents)
- 命令 (commands)
- 钩子 (hooks)
- 安装接口
- 会话适配器
- ECC 2.0 控制面工作

Hermes 和 OpenClaw 是有价值的输入，因为它们包含可提炼为 ECC 原生接口的重复性操作员工作流。

这意味着最安全的最短路径是：

1. 提取可复用的行为
2. 将其转化为 ECC 原生的技能、钩子、文档或适配器工作
3. 将密钥和个人数据保留在仓库之外

## 当前工作区模型

坚持使用当前的工作区划分：

- 实时代码工作在 `~/GitHub` 下的克隆仓库中进行
- 仓库特定的活跃执行上下文存放在仓库级别的 `WORKING-CONTEXT.md` 中
- 更广泛的非代码上下文可存放在知识库/归档层中
- 跨机器的持久化真相应优先使用 GitHub、Linear 和知识库

不要在公共仓库内重建一个影子私有工作区。

## 翻译映射表

### 1. 调度器 / cron 层

源示例：

- `cron/scheduler.py`
- `jobs.py`
- 周期性的就绪检查或问责循环

翻译为：

- 可用的 Claude 原生调度功能
- 用于本地可重复性的 ECC 钩子/命令自动化
- `#1050` 议题下的 ECC 2.0 调度器工作

目前，仓库已经具备了正确的公共框架：

- 用于低延迟仓库本地自动化的钩子
- 用于显式操作员操作的命令
- 作为未来长期调度/控制面的 ECC 2.0

### 2. 网关 / 分发层

源示例：

- Hermes 网关
- 移动端分发 / 远程推送
- 活跃会话间的操作员路由

翻译为：

- ECC 会话适配器和控制面工作
- 编排/会话检查命令
- ECC 2.0 控制面待办事项：
  - `#1045`
  - `#1046`
  - `#1047`
  - `#1048`

公共仓库应描述适配器边界和控制面模型，而非假装远程操作员 shell 已经全面可用。

### 3. 记忆层

源示例：

- `memory_tool.py`
- 本地操作员记忆
- 业务/运维上下文存储

翻译为：

- `knowledge-ops`
- 仓库 `WORKING-CONTEXT.md`
- 基于 GitHub / Linear / 知识库的持久化上下文
- `#1049` 下的未来深度记忆工作

重要的区别在于：

- 仓库执行上下文应靠近仓库本身
- 更广泛的非代码记忆应存放在知识库/归档系统中
- 公共仓库应记录边界，而非存储私有记忆转储

### 4. 技能层

源示例：

- Hermes 技能
- OpenClaw 技能
- 生成的操作员手册

翻译为：

- 当工作流可复用时，转化为 ECC 原生顶级技能
- 当内容仅为模板时，转化为文档/示例
- 当行为是过程性的而非知识形态时，转化为钩子或命令

近期已按此方式提取的示例：

- `knowledge-ops`
- `github-ops`
- `hookify-rules`
- `automation-audit-ops`
- `email-ops`
- `finance-billing-ops`
- `messages-ops`
- `research-ops`
- `terminal-ops`
- `ecc-tools-cost-audit`

### 5. 工具 / 服务层

源示例：

- 自定义服务包装器
- 基于 API 密钥的本地工具
- 浏览器自动化粘合代码

翻译为：

- 当连接器存在时，使用 MCP 支持的接口
- 当工作流逻辑是真正的资产时，转化为 ECC 原生操作员技能
- 当缺失的部分是会话/运行时协调时，进行适配器/控制面工作

不要仅仅因为某个私有工作流依赖过第三方运行时，就将其引入 ECC。

如果某个工作流有价值：

1. 理解其行为
2. 重建最小化的 ECC 原生版本
3. 记录本地所需的认证/连接器

## 已公开存在的内容

当前仓库已覆盖迁移工作的重要组成部分：

- ECC 2.0 适配器/控制面发现文档
- 编排/会话检查基础组件
- 操作员工作流技能
- 成本 / 计费 / 工作流审计技能
- 跨工具链安装接口
- 用于配置和代理接口扫描的 AgentShield

这意味着迁移问题不再是"从零开始"。

主要是：

- 提炼缺失的私有工作流
- 澄清公共文档
- 持续推进 ECC 2.0 操作员/控制面建设

ECC 2.0 现在提供了一个有边界的迁移审计入口点：

- `ecc migrate audit --source ~/.hermes`
- `ecc migrate plan --source ~/.hermes --output migration-plan.md`
- `ecc migrate scaffold --source ~/.hermes --output-dir migration-artifacts`
- `ecc migrate import-skills --source ~/.hermes --output-dir migration-artifacts/skills`
- `ecc migrate import-tools --source ~/.hermes --output-dir migration-artifacts/tools`
- `ecc migrate import-plugins --source ~/.hermes --output-dir migration-artifacts/plugins`
- `ecc migrate import-schedules --source ~/.hermes --dry-run`
- `ecc migrate import-remote --source ~/.hermes --dry-run`
- `ecc migrate import-env --source ~/.hermes --dry-run`
- `ecc migrate import-memory --source ~/.hermes`

请优先使用该入口点来盘点遗留工作区，并将检测到的接口映射到当前的 ECC2 调度器、远程分发、记忆图谱、模板和手动翻译通道上。

## 仍属于待办事项的内容

剩余的大型迁移主题已在跟踪中：

- `#1051` Hermes/OpenClaw 迁移
- `#1049` 深度记忆层
- `#1050` 自主调度
- `#1048` 通用工具链兼容层
- `#1046` 代理编排器
- `#1045` 多会话 TUI 管理器
- `#1047` 可视化工区管理器

这些是未解决的控制面工作的正确归属位置。

不要因为公共文档存在就假装迁移已经"完成"。

## 推荐的上线顺序

1. 保持公共 ECC 仓库作为规范的可复用层。
2. 将可复用的 Hermes/OpenClaw 工作流逐个通道移植到 ECC 原生技能。
3. 将私有认证和个人上下文保留在仓库之外。
4. 使用 GitHub / Linear / 知识库系统作为持久化真相源。
5. 将 ECC 2.0 视为通往原生操作员 shell 的路径，而非最终产品。

## 决策规则

在审查 Hermes 或 OpenClaw 工件时，问：

1. 这是跨操作员可复用的，还是仅限个人使用？
2. 该资产主要是知识、过程还是运行时行为？
3. 它应该成为：
   - 一个技能 (skill)
   - 一个命令 (command)
   - 一个钩子 (hook)
   - 一份文档/示例
   - 一个控制面议题
4. 公开发布是否会泄露密钥、私有数据集或个人操作状态？

只发布可复用的接口。
