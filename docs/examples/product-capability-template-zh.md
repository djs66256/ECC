# 产品能力模板 (Product Capability Template)

当产品意图已存在但实现约束尚不明确时，使用此模板。

其目的是创建一个持久的能力契约，而不是又一份模糊的规划文档。

## 能力 (Capability)

- **能力名称 (Capability name):**
- **来源 (Source):** 产品需求文档 / 议题 / 讨论 / 路线图 / 创始人备忘
- **主要执行者 (Primary actor):**
- **上线后的结果 (Outcome after ship):**
- **成功信号 (Success signal):**

## 产品意图 (Product Intent)

用一小段话描述面向用户可见的承诺。

## 约束条件 (Constraints)

列出在实现开始前必须成立的条件：

- 业务规则
- 范围边界
- 不变条件
- 发布约束
- 迁移约束
- 向后兼容约束
- 计费 / 认证 / 合规约束

## 执行者与界面 (Actors and Surfaces)

- 执行者
- 用户界面
- API 界面
- 自动化 / 运维界面
- 报表 / 仪表盘界面

## 状态与转换 (States and Transitions)

以显式状态和允许的转换来描述生命周期。

示例：

- `草稿 -> 激活 -> 暂停 -> 完成`
- `待审批 -> 已批准 -> 已配置 -> 已撤销`

## 接口契约 (Interface Contract)

- 输入
- 输出
- 必需的副作用
- 失败状态
- 重试 / 恢复
- 幂等性期望

## 数据影响 (Data Implications)

- 数据源
- 新的实体或字段
- 所有权边界
- 保留 / 删除期望

## 安全与策略 (Security and Policy)

- 信任边界
- 权限要求
- 滥用路径
- 策略 / 治理要求

## 非目标 (Non-Goals)

列出该能力明确不负责的事项。

## 待定问题 (Open Questions)

记录阻碍实现的未解决决策。

## 交接 (Handoff)

- **是否可开始实现？**
- **是否需要架构评审？**
- **是否需要产品澄清？**
- **下一个 ECC 通道：** `project-flow-ops` / `tdd-workflow` / `verification-loop` / 其他
