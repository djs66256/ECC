---
name: agent-sort
description: 使用并行仓库感知的审查路径，将技能、命令、规则、钩子和扩展分类为 DAILY 和 LIBRARY 两个类别，从而为特定仓库构建基于证据的 ECC 安装计划。当项目需要将 ECC 精简为实际所需内容，而非加载完整包时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 智能分类（Agent Sort）

当仓库需要项目特定的 ECC 表面而非默认完整安装时，使用此技能。

目标不是猜测"看起来有用的东西"。目标是根据实际代码库中的证据对 ECC 组件进行分类。

## 使用时机

- 项目仅需要 ECC 的子集，而完整安装过于杂乱
- 仓库技术栈明确，但没有人愿意手动逐一筛选技能
- 团队希望基于 grep 证据而非主观意见实现可重复的安装决策
- 需要区分始终加载的日常（DAILY）工作流表面和可搜索的库/参考（LIBRARY）表面
- 仓库已漂移到错误的语言、规则或钩子集合，需要清理

## 不可协商的规则

- 以当前仓库为真实来源，而非个人偏好
- 所有 DAILY 决定必须引用具体的仓库证据
- LIBRARY 并不意味着"删除"；它意味着"保持可访问但默认不加载"
- 不要安装当前仓库无法使用的钩子、规则和脚本
- 优先使用 ECC 原生表面；不要引入第二套安装系统

## 产出物

按以下顺序生成产出物：

1. DAILY 清单
2. LIBRARY 清单
3. 安装计划
4. 验证报告
5. 如果项目需要路由器的可选 `skill-library` 路由器

## 分类模型

仅使用两个类别：

- `DAILY`
  - 应在该仓库的每个会话中加载
  - 与仓库的语言、框架、工作流或运维表面高度匹配
- `LIBRARY`
  - 保留有用，但默认加载不值得
  - 应通过搜索、路由器技能或选择性手动使用保持可访问

## 证据来源

进行分类前使用仓库本地的证据：

- 文件扩展名
- 包管理器和锁定文件
- 框架配置
- CI 和钩子配置
- 构建/测试脚本
- 导入和依赖清单
- 明确说明技术栈的仓库文档

有用的命令：

```bash
rg --files
rg -n "typescript|react|next|supabase|django|spring|flutter|swift"
cat package.json
cat pyproject.toml
cat Cargo.toml
cat pubspec.yaml
cat go.mod
```

## 并行审查路径

如果并行子代理可用，将审查分配到以下路径：

1. 代理
   - 分类 `agents/*`
2. 技能
   - 分类 `skills/*`
3. 命令
   - 分类 `commands/*`
4. 规则
   - 分类 `rules/*`
5. 钩子和脚本
   - 分类钩子表面、MCP 健康检查、辅助脚本、操作系统兼容性
6. 扩展
   - 分类上下文、示例、MCP 配置、模板、指导文档

如果子代理不可用，则按顺序执行相同的路径。

## 核心工作流

### 1. 阅读仓库

在分类任何内容之前，先确定实际的技术栈：

- 使用的语言
- 使用的框架
- 主要包管理器
- 测试技术栈
- lint/格式化技术栈
- 部署/运行时表面
- 已有的运维集成

### 2. 构建证据表

对所有候选表面进行记录：

- 组件路径
- 组件类型
- 建议的分类
- 仓库证据
- 简要理由说明

使用此格式：

```text
skills/frontend-patterns | skill | DAILY | 84 个 .tsx 文件, next.config.ts 存在 | 核心前端技术栈
skills/django-patterns   | skill | LIBRARY | 无 .py 文件, 无 pyproject.toml        | 此仓库未活跃使用
rules/typescript/*       | rules | DAILY | package.json + tsconfig.json             | 活跃的 TS 仓库
rules/python/*           | rules | LIBRARY | 零个 Python 源文件                   | 仅保持可访问
```

### 3. 决定 DAILY 还是 LIBRARY

提升为 `DAILY` 的条件：

- 仓库明确使用对应的技术栈
- 组件足够通用，在所有会话中都有用
- 仓库已经依赖对应的运行时或工作流

降级为 `LIBRARY` 的条件：

- 组件不匹配当前技术栈
- 仓库将来可能需要，但不需要每天使用
- 在没有即时相关性时增加上下文开销

### 4. 构建安装计划

将分类转化为具体操作：

- DAILY 技能 -> 安装或保留在 `.claude/skills/` 中
- DAILY 命令 -> 仅当仍有用时保留为显式 shim
- DAILY 规则 -> 仅安装对应的语言集
- DAILY 钩子/脚本 -> 仅保留兼容的项
- LIBRARY 表面 -> 通过搜索或 `skill-library` 保持可访问

如果仓库已使用选择性安装，则更新其计划而非创建另一套系统。

### 5. 创建可选库路由器

如果项目需要可搜索的库表面，则创建：

- `.claude/skills/skill-library/SKILL.md`

该路由器应包含：

- DAILY 和 LIBRARY 的简要说明
- 分组的关键词触发器
- 库参考所在的位置

不要在路由器中重复所有技能本体。

### 6. 验证结果

在计划应用后，确认：

- 所有 DAILY 文件存在于预期位置
- 旧的语言规则未保持活跃
- 未安装不兼容的钩子
- 最终的安装与实际仓库技术栈匹配

返回一份包含以下内容的紧凑报告：

- DAILY 数量
- LIBRARY 数量
- 已移除的旧表面
- 未解决的问题

## 交接

如果下一步是交互式安装或修复，交接给：

- `configure-ecc`

如果下一步是清理重复项或审查目录，交接给：

- `skill-stocktake`

如果下一步是更广泛的上下文精简，交接给：

- `strategic-compact`

## 输出格式

按以下顺序返回结果：

```text
STACK
- 语言/框架/运行时摘要

DAILY
- 带证据的始终加载项

LIBRARY
- 带证据的可搜索/参考项

INSTALL PLAN
- 应安装、删除或路由的项

VERIFICATION
- 已执行的检查及剩余差距
```
