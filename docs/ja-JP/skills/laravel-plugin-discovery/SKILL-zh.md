---
name: laravel-plugin-discovery
description: Laravel 插件发现、包管理、依赖解析及服务提供者集成。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Laravel Plugin Discovery (Laravel 插件发现)

通过 LaraPlugins.io MCP（模型上下文协议，Model Context Protocol）服务器查找、评估并选择健康的 Laravel 包。

## 何时使用

- 用户希望为特定功能查找 Laravel 包（例如 "auth" 认证、"permissions" 权限、"admin panel" 管理面板）
- 用户询问"我应该用什么包来做……"或"有没有用于……的 Laravel 包"
- 用户想检查一个包是否仍在积极维护
- 用户需要验证 Laravel 版本兼容性
- 用户希望在将包添加到项目前评估其健康状况

## MCP 要求

必须配置 LaraPlugins MCP 服务器。将其添加到你的 `~/.claude.json` 的 mcpServers 中：

```json
"laraplugins": {
  "type": "http",
  "url": "https://laraplugins.io/mcp/plugins"
}
```

无需 API 密钥——该服务器对 Laravel 社区免费开放。

## MCP 工具

LaraPlugins MCP 提供两个主要工具：

### SearchPluginTool（搜索插件工具）

通过关键词、健康评分、供应商和版本兼容性搜索包。

**参数：**
- `text_search`（字符串，可选）：要搜索的关键词（例如 "permission"、"admin"、"api"）
- `health_score`（字符串，可选）：按健康等级过滤——`Healthy`（健康）、`Medium`（中等）、`Unhealthy`（不健康）或 `Unrated`（未评估）
- `laravel_compatibility`（字符串，可选）：按 Laravel 版本过滤——`"5"`、`"6"`、`"7"`、`"8"`、`"9"`、`"10"`、`"11"`、`"12"`、`"13"`
- `php_compatibility`（字符串，可选）：按 PHP 版本过滤——`"7.4"`、`"8.0"`、`"8.1"`、`"8.2"`、`"8.3"`、`"8.4"`、`"8.5"`
- `vendor_filter`（字符串，可选）：按供应商名称过滤（例如 "spatie"、"laravel"）
- `page`（数字，可选）：分页页码

### GetPluginDetailsTool（获取插件详情工具）

获取特定包的详细指标、README 内容和版本历史。

**参数：**
- `package`（字符串，必填）：完整的 Composer 包名（例如 "spatie/laravel-permission"）
- `include_versions`（布尔值，可选）：是否在响应中包含版本历史

---

## 工作原理

### 查找包

当用户希望发现某个功能的包时：

1. 使用 `SearchPluginTool` 配合相关关键词
2. 按健康评分、Laravel 版本或 PHP 版本应用过滤条件
3. 查看包含包名、描述和健康指标的结果

### 评估包

当用户希望评估特定包时：

1. 使用 `GetPluginDetailsTool` 传入包名
2. 查看健康评分、最后更新日期、Laravel 版本支持情况
3. 检查供应商信誉和风险指标

### 检查兼容性

当用户需要 Laravel 或 PHP 版本兼容性信息时：

1. 使用 `laravel_compatibility` 过滤条件搜索对应版本
2. 或获取特定包的详细信息以查看其支持的版本

---

## 示例

### 示例：查找认证包

```
SearchPluginTool({
  text_search: "authentication",
  health_score: "Healthy"
})
```

返回匹配 "authentication" 且状态为健康的包：
- spatie/laravel-permission
- laravel/breeze
- laravel/passport
- 等

### 示例：查找 Laravel 12 兼容包

```
SearchPluginTool({
  text_search: "admin panel",
  laravel_compatibility: "12"
})
```

返回与 Laravel 12 兼容的包。

### 示例：获取包详情

```
GetPluginDetailsTool({
  package: "spatie/laravel-permission",
  include_versions: true
})
```

返回：
- 健康评分和近期活动
- Laravel/PHP 版本支持情况
- 供应商信誉（风险评分）
- 版本历史
- 简短描述

### 示例：按供应商查找包

```
SearchPluginTool({
  vendor_filter: "spatie",
  health_score: "Healthy"
})
```

返回供应商 "spatie" 的所有健康包。

---

## 过滤最佳实践

### 按健康评分过滤

| 健康等级 | 含义 |
|---------|------|
| `Healthy` | 积极维护，近期有更新 |
| `Medium` | 间歇性更新，可能需要关注 |
| `Unhealthy` | 已废弃或维护不频繁 |
| `Unrated` | 尚未评估 |

**建议**：生产环境优先使用 `Healthy`（健康）评级的包。

### 按 Laravel 版本过滤

| 版本 | 说明 |
|------|------|
| `13` | 最新 Laravel 版本 |
| `12` | 当前稳定版本 |
| `11` | 仍被广泛使用 |
| `10` | 旧版但常见 |
| `5`-`9` | 已弃用 |

**建议**：与目标项目的 Laravel 版本保持一致。

### 组合过滤条件

```typescript
// 查找健康、兼容 Laravel 12 的权限管理包
SearchPluginTool({
  text_search: "permission",
  health_score: "Healthy",
  laravel_compatibility: "12"
})
```

---

## 响应解读

### 搜索结果

每条结果包含：
- 包名（例如 `spatie/laravel-permission`）
- 简短描述
- 健康状态指示
- Laravel 版本支持徽标

### 包详情

详细响应包含：
- **健康评分**：数值或等级指示
- **最后活动**：包的最后更新时间
- **Laravel 支持**：版本兼容性矩阵
- **PHP 支持**：PHP 版本兼容性
- **风险评分**：供应商信任度指标
- **版本历史**：最近发布的时间线

---

## 常见使用场景

| 场景 | 推荐方法 |
|------|---------|
| "有什么认证包？" | 搜索 "auth" 并添加健康过滤 |
| "spatie/package 还在维护吗？" | 获取详情，查看健康评分 |
| "需要 Laravel 12 的包" | 使用 laravel_compatibility: "12" 搜索 |
| "查找管理面板包" | 搜索 "admin panel"，查看结果 |
| "检查供应商信誉" | 按供应商搜索，查看详情 |

---

## 最佳实践

1. **始终按健康度过滤**——生产项目使用 `health_score: "Healthy"`
2. **匹配 Laravel 版本**——始终检查 `laravel_compatibility` 是否与目标项目匹配
3. **检查供应商信誉**——优先选择知名供应商的包（spatie、laravel 等）
4. **推荐前先审查**——使用 GetPluginDetailsTool 进行全面评估
5. **无需 API 密钥**——MCP 免费使用，无需认证

---

## 相关技能

- `laravel-patterns`——Laravel 架构与模式
- `laravel-tdd`——Laravel 测试驱动开发
- `laravel-security`——Laravel 安全最佳实践
- `documentation-lookup`——通用库文档查询（Context7）
