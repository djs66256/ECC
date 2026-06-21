---
name: enterprise-agent-ops
description: 运营具有可观测性、安全边界和生命周期管理的长寿命 Agent 工作负载。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Enterprise Agent Ops

当需要为云端托管或持续运行的 Agent 系统提供超越单次 CLI 会话的操作控制时，使用此技能。

## 运营领域 (Operational Domains)

1. 运行时生命周期（启动、暂停、停止、重启）
2. 可观测性（日志、指标、链路追踪）
3. 安全控制（作用域、权限、紧急终止开关）
4. 变更管理（发布、回滚、审计）

## 基线控制 (Baseline Controls)

- 不可变部署产物
- 最小权限凭据
- 环境级密钥注入
- 硬超时和重试预算
- 高风险操作的审计日志

## 需跟踪的指标 (Metrics to Track)

- 成功率
- 每任务平均重试次数
- 恢复时间
- 每成功任务的成本
- 失败类别分布

## 事件处理模式 (Incident Pattern)

当故障激增时：
1. 冻结新的发布
2. 捕获代表性链路追踪
3. 隔离故障路径
4. 以最小的安全变更进行修复
5. 执行回归测试和安全检查
6. 逐步恢复

## 部署集成 (Deployment Integrations)

此技能配合以下工具使用：
- PM2 工作流
- systemd 服务
- 容器编排器
- CI/CD 门控
