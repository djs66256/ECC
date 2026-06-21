---
name: codebase-onboarding
description: 分析不熟悉的代码库，生成结构化的入门引导指南，包括架构地图、主要入口点、约定和CLAUDE.md启动模板。适用于加入新项目或在仓库中首次设置Claude Code时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 代码库入门引导

系统地分析不熟悉的代码库，并创建结构化的入门引导指南。专为加入新项目或在已有仓库中首次设置 Claude Code 的开发者设计。

## 使用时机

- 首次在 Claude Code 中打开项目
- 加入新团队或新仓库
- 用户要求"请帮助我理解这个代码库"
- 用户要求生成项目的 CLAUDE.md
- 用户提到"入门引导"或"解释这个仓库"

## 工作原理

### 阶段1：侦察

在不读取所有文件的情况下收集关于项目的原始信号。并行执行以下检查：

```
1. 包清单检测
   → package.json, go.mod, Cargo.toml, pyproject.toml, pom.xml

2. 框架指纹识别
   → next.config、nuxt.config、angular.json、vite.config

3. 入口点识别
   → main.*、index.*、app.*、server.*

4. 目录结构快照
   → 目录树的前2层

5. 配置与工具检测
   → .eslintrc、.prettierrc、tsconfig.json、Dockerfile

6. 测试结构检测
   → tests/、__tests__/、*.spec.ts、jest.config.*
```

### 阶段2：架构地图

识别主要模块及其之间的关系。

### 阶段3：约定与风格

识别代码约定、命名模式和项目特定模式。

### 输出

- 架构地图
- 主要入口点与流程
- 约定与风格指南
- CLAUDE.md 启动模板
