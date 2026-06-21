---
name: api-connector-builder
description: 根据目标仓库的现有集成模式精确构建新的 API 连接器或提供程序。在需要添加一个或多个集成而不发明第二种架构时使用。
origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# API 连接器构建器 (API Connector Builder)

在需要添加仓库原生集成接口时使用。这不是通用 HTTP 客户端。

关键是与宿主仓库的模式保持一致：

- 连接器布局
- 配置模式
- 认证模型
- 错误处理
- 测试风格
- 注册/发现连接

## 使用时机

- "为该项目构建 Jira 连接器"
- "添加一个符合现有模式的 Slack 提供程序"
- "为该 API 创建新的集成"
- "构建与仓库连接器风格匹配的插件"

## 防护规则

- 如果仓库已有集成架构，不要发明新的集成架构。
- 不要仅从供应商文档入手。先从仓库内现有的连接器开始。
- 如果仓库期望注册连接、测试和文档，不要止步于传输代码。
- 如果仓库有新的现行模式，不要盲目模仿旧连接器。

## 工作流程

### 1. 学习仓库风格

检查至少两个现有连接器/提供程序，映射出以下方面：

- 文件布局
- 抽象边界
- 配置模型
- 重试/分页约定
- 注册钩子
- 测试夹具和命名

### 2. 确定目标集成范围

仅定义仓库实际需要的接口：

- 认证流程
- 关键实体
- 核心读/写操作
- 分页与速率限制
- Webhook 或轮询模型

### 3. 使用仓库原生层构建

通用分层：

- 配置/模式
- 客户端/传输层
- 映射层
- 连接器/提供程序入口点
- 注册
- 测试

### 4. 对照源模式进行验证

新连接器应在代码库中看起来自然而明显，而非从其他生态系统导入而来。

## 参考结构

### 提供程序风格

```text
providers/
  existing_provider/
    __init__.py
    provider.py
    config.py
```

### 连接器风格

```text
integrations/
  existing/
    client.py
    models.py
    connector.py
```

### TypeScript 插件风格

```text
src/integrations/
  existing/
    index.ts
    client.ts
    types.ts
    test.ts
```

## 质量检查清单

- [ ] 与现有仓库内集成模式一致
- [ ] 配置验证存在
- [ ] 认证和错误处理明确
- [ ] 分页/重试行为符合仓库规范
- [ ] 注册/发现连接已完成
- [ ] 测试反映宿主仓库的风格
- [ ] 如果仓库要求，文档/示例已更新

## 相关技能

- `backend-patterns`
- `mcp-server-patterns`
- `github-ops`
