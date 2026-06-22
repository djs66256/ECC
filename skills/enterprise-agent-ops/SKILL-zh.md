---
name: enterprise-agent-ops
description: 通过可观测性、安全边界和生命周期管理来运维长时间运行的 Agent 工作负载。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 企业级 Agent 运维 (Enterprise Agent Ops)

当需要为云端托管或持续运行的 Agent 系统（Agent system）提供超出单次 CLI 会话的操作控制时，使用本技能。

## 运维域 (Operational Domains)

1. 运行时生命周期（runtime lifecycle）——启动、暂停、停止、重启
2. 可观测性（observability）——日志、指标、链路追踪
3. 安全控制（safety controls）——作用域、权限、终止开关
4. 变更管理（change management）——发布、回滚、审计

## 基线控制 (Baseline Controls)

- 不可变的部署制品（immutable deployment artifact）
- 最小权限凭证（least-privilege credential）
- 环境级密钥注入（environment-level secret injection）
- 硬超时和重试预算（hard timeout and retry budget）
- 高风险操作的审计日志（audit log）

## 需跟踪的指标 (Metrics to Track)

- 成功率（success rate）
- 每任务平均重试次数（mean retries per task）
- 恢复时间（time to recovery）
- 每成功任务成本（cost per successful task）
- 失败类别分布（failure class distribution）

## 事件处理模式 (Incident Pattern)

当故障激增时：
1. 冻结新发布
2. 捕获代表性链路追踪
3. 隔离故障路由
4. 用最小安全变更进行修复
5. 执行回归测试和安全检查
6. 逐步恢复

## 部署集成 (Deployment Integrations)

本技能与以下工具配合使用：
- PM2 工作流
- systemd 服务
- 容器编排器（container orchestrator）
- CI/CD 门控（CI/CD gate）
