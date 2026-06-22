---
name: api-connector-builder
description: 通过精准匹配目标仓库现有集成模式，构建新的 API 连接器或 Provider。在需要新增集成而不另创一套架构时使用。
metadata:
  origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: 2026-06-22
---

# API 连接器构建器 (API Connector Builder)

当任务是要为仓库添加原生集成接口，而非仅仅一个通用 HTTP 客户端时使用本技能。

关键在于匹配宿主仓库的模式：

- 连接器布局 (connector layout)
- 配置模式 (config schema)
- 认证模型 (auth model)
- 错误处理 (error handling)
- 测试风格 (test style)
- 注册/发现机制 (registration/discovery wiring)

## 何时使用 (When to Use)

- "构建这个项目的 Jira 连接器"
- "按照现有模式添加 Slack Provider"
- "为此 API 创建新的集成"
- "构建一个匹配仓库连接器风格的插件"

## 防护准则 (Guardrails)

- 当仓库已有集成架构时，不要发明新的架构
- 不要仅从供应商文档入手；先查看仓库中已有的连接器
- 如果仓库期望注册机制、测试和文档，不要止步于传输层代码
- 如果仓库已有更新的当前模式，不要照搬旧连接器

## 工作流 (Workflow)

### 1. 学习仓库风格 (Learn the house style)

检查至少 2 个现有连接器/Provider，梳理以下内容：

- 文件布局
- 抽象边界
- 配置模型
- 重试 / 分页约定
- 注册钩子
- 测试夹具和命名方式

### 2. 界定目标集成范围 (Narrow the target integration)

只定义仓库实际需要的接口：

- 认证流程
- 关键实体
- 核心读写操作
- 分页和速率限制
- Webhook 或轮询模型

### 3. 按仓库原生层次构建 (Build in repo-native layers)

典型层次：

- 配置/模式
- 客户端/传输层
- 映射层
- 连接器/Provider 入口
- 注册
- 测试

### 4. 对照源模式验证 (Validate against the source pattern)

新连接器在代码库中应当看起来自然契合，而非来自另一个不同生态的引入。

## 参考结构 (Reference Shapes)

### Provider 风格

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

## 质量检查清单 (Quality Checklist)

- [ ] 匹配仓库现有的集成模式
- [ ] 配置验证存在
- [ ] 认证和错误处理明确
- [ ] 分页/重试行为遵循仓库规范
- [ ] 注册/发现机制完整
- [ ] 测试镜像宿主仓库的风格
- [ ] 如果仓库要求，文档/示例已更新

## 相关技能 (Related Skills)

- `backend-patterns`
- `mcp-server-patterns`
- `github-ops`
