---
name: agent-sort
description: 通过并行的、基于仓库的审查轮次，将技能、命令、规则、钩子及其他内容分类到"日常 (DAILY)"和"库 (LIBRARY)"两个分类中，为特定仓库构建有证据支撑的 ECC（Everything Claude Code）安装方案。当 ECC 应根据项目实际需求进行精简而非加载完整包时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Agent Sort（代理分类）

当仓库需要项目特定的 ECC 表面而非默认完整安装时，使用此技能。

目标不是猜测"什么感觉有用"。目标是根据实际代码库中的证据对 ECC 组件进行分类。

## 何时使用 (When to Use)

- 项目只需要 ECC 的一个子集，且完整安装过于杂乱
- 仓库技术栈清晰，但没有人想逐个手动挑选技能
- 团队希望获得基于 grep 证据（而非主观意见）的可重复安装决策
- 需要将始终加载的日常工作流表面与可搜索的库/参考表面分开
- 仓库已漂移到错误的语言、规则或钩子集，需要清理

## 不可协商的规则 (Non-Negotiable Rules)

- 以当前仓库为事实依据，而非通用偏好
- 每个"日常"决策必须引用具体的仓库证据
- "库"不意味着"删除"；意味着"保持可访问但不默认加载"
- 不要安装当前仓库无法使用的钩子、规则或脚本
- 优先使用 ECC 原生表面；不要引入第二套安装系统

## 输出 (Outputs)

按顺序生成以下工件：

1. 日常清单 (DAILY inventory)
2. 库清单 (LIBRARY inventory)
3. 安装方案 (install plan)
4. 验证报告 (verification report)
5. 可选的 `skill-library` 路由器（如果项目需要）

## 分类模型 (Classification Model)

仅使用两个分类：

- `DAILY`（日常）
  - 每个会话都应加载，针对该仓库
  - 与仓库的语言、框架、工作流或操作表面强匹配
- `LIBRARY`（库）
  - 值得保留，但不值得默认加载
  - 应可通过搜索、路由器技能或选择性手动使用来访问

## 证据来源 (Evidence Sources)

在进行任何分类之前，先使用仓库本地证据：

- 文件扩展名
- 包管理器和锁文件
- 框架配置
- CI 和钩子配置
- 构建/测试脚本
- 导入和依赖清单
- 明确描述技术栈的仓库文档

有用的命令包括：

```bash
rg --files
rg -n "typescript|react|next|supabase|django|spring|flutter|swift"
cat package.json
cat pyproject.toml
cat Cargo.toml
cat pubspec.yaml
cat go.mod
```

## 并行审查轮次 (Parallel Review Passes)

如果并行子代理可用，将审查分为以下轮次：

1. Agents（代理）
   - 分类 `agents/*`
2. Skills（技能）
   - 分类 `skills/*`
3. Commands（命令）
   - 分类 `commands/*`
4. Rules（规则）
   - 分类 `rules/*`
5. 钩子和脚本
   - 分类钩子表面、MCP 健康检查、辅助脚本和操作系统兼容性
6. 其他 (Extras)
   - 分类上下文、示例、MCP 配置、模板和指南文档

如果子代理不可用，则按顺序运行相同的轮次。

## 核心工作流 (Core Workflow)

### 1. 读取仓库 (Read the repo)

在对任何内容进行分类之前，先确定实际的栈信息：

- 使用的语言
- 使用的框架
- 主要包管理器
- 测试栈
- 代码检查/格式化栈
- 部署/运行时表面
- 已有的操作集成

### 2. 构建证据表 (Build the evidence table)

对于每个候选表面，记录：

- 组件路径
- 组件类型
- 建议的分类
- 仓库证据
- 简短理由

使用以下格式：

```text
skills/frontend-patterns | skill | DAILY | 84 .tsx files, next.config.ts present | core frontend stack
skills/django-patterns   | skill | LIBRARY | no .py files, no pyproject.toml       | not active in this repo
rules/typescript/*       | rules | DAILY | package.json + tsconfig.json            | active TS repo
rules/python/*           | rules | LIBRARY | zero Python source files             | keep accessible only
```

### 3. 决定日常或库 (Decide DAILY vs LIBRARY)

提升为"日常"当：

- 仓库明确使用匹配的技术栈
- 组件足够通用，有助于每个会话
- 仓库已经依赖相应的运行时或工作流

降级为"库"当：

- 组件不在技术栈范围内
- 仓库可能以后需要，但不是日常使用
- 增加了上下文开销但没有即时相关性

### 4. 构建安装方案 (Build the install plan)

将分类转化为操作：

- 日常技能 -> 安装或保留在 `.claude/skills/` 中
- 日常命令 -> 仅当仍有用时保留为显式 shim
- 日常规则 -> 仅安装匹配的语言集
- 日常钩子/脚本 -> 仅保留兼容的部分
- 库表面 -> 通过搜索或 `skill-library` 保持可访问

如果仓库已在使用选择性安装，则更新该方案而非创建另一套系统。

### 5. 创建可选的路由器库 (Create the optional library router)

如果项目需要可搜索的库表面，创建：

- `.claude/skills/skill-library/SKILL.md`

该路由器应包含：

- 对日常与库的简短说明
- 分组的触发关键词
- 库引用所在的位置

不要在每个路由器中重复每个技能的内容。

### 6. 验证结果 (Verify the result)

应用方案后，验证：

- 每个日常文件存在于预期位置
- 过时的语言规则未被保留激活
- 不兼容的钩子未被安装
- 最终安装结果确实与仓库技术栈匹配

返回一个简洁的报告，包含：

- 日常数量
- 库数量
- 已移除的过时表面
- 未解决的问题

## 交接 (Handoffs)

如果下一步是交互式安装或修复，交接给：

- `configure-ecc`

如果下一步是重叠清理或目录审查，交接给：

- `skill-stocktake`

如果下一步是更广泛的上下文精简，交接给：

- `strategic-compact`

## 输出格式 (Output Format)

按以下顺序返回结果：

```text
STACK
- language/framework/runtime summary

DAILY
- always-loaded items with evidence

LIBRARY
- searchable/reference items with evidence

INSTALL PLAN
- what should be installed, removed, or routed

VERIFICATION
- checks run and remaining gaps
```
