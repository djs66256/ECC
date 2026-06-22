---
translated_from: README.md
translated_at: 2026-06-22
---

# ECC 2.0 Alpha

`ecc2/` 是目前基于 Rust 的 ECC 2.0 控制平面 (control-plane) 脚手架 (scaffold)。

它可以用作本地实验的 alpha 版本，但**并非**已完成的 ECC 2.0 产品。

## 目前已有的功能

- 终端 UI 仪表盘 (dashboard)
- 由 SQLite 支持的会话 (session) 存储
- 会话的启动 / 停止 / 恢复流程
- 后台守护进程 (daemon) 模式
- 可观测性 (observability) 与风险评分 (risk-scoring) 原语
- 感知工作树 (worktree) 的会话脚手架
- 基本的多个会话状态与输出追踪

## 设计目标

ECC 2.0 是位于各个独立工具集 (harness) 安装之上的层。

其目标是：

- 从一个界面管理多个代理会话
- 保持会话状态、输出和风险可见
- 增加编排 (orchestration)、工作树管理和审查控制
- 优先支持 Claude Code，同时不阻碍未来的工具集互操作性

## 当前状态

本目录应被视为：

- 真实的代码
- alpha 质量
- 可在本地构建和测试
- 尚未公开发布 (GA)

更广泛路线图的开放问题集位于主仓库问题跟踪器中，标记为 `ecc-2.0` 标签下。

## 运行

在仓库根目录下：

```bash
cd ecc2
cargo run
```

常用命令：

```bash
# 启动仪表盘
cargo run -- dashboard

# 启动一个新会话
cargo run -- start --task "audit the repo and propose fixes" --agent claude --worktree

# 列出会话
cargo run -- sessions

# 检查会话
cargo run -- status latest

# 停止会话
cargo run -- stop <session-id>

# 恢复失败/已停止的会话
cargo run -- resume <session-id>

# 运行守护进程循环
cargo run -- daemon
```

## 验证

```bash
cd ecc2
cargo test
```

## 尚缺少的功能

Alpha 版本缺少定义 ECC 2.0 的更高层级运维 (operator) 界面：

- 更丰富的多代理编排
- 明确的代理间委托 (agent-to-agent delegation) 与摘要
- 可视化工作树 / 差异审查 (diff review) 界面
- 更强的外部工具集兼容性
- 更深层的记忆与路线图感知规划层
- 发布打包与安装方案

## 仓库规则

不要因为脚手架能编译通过就宣称 `ecc2/` 已完成。

正确的表述是：

- ECC 2.0 alpha 版本已存在
- 可用于内部/运维人员测试
- 尚未完成完整的发布版本
