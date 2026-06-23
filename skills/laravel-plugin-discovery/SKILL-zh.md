---
name: laravel-plugin-discovery
description: 通过 LaraPlugins.io MCP（模型上下文协议）发现和评估 Laravel 包。当用户想要查找插件、检查包的健康状况或评估 Laravel/PHP 兼容性时使用。
metadata:
  origin: ECC
translated_from: "community"
translated_at: "2026-06-22"
---

# Laravel 插件发现

使用 LaraPlugins.io MCP（模型上下文协议）服务器查找、评估和选择健康的 Laravel 包。

## 使用时机

- 用户想为特定功能查找 Laravel 包（例如"认证"、"权限"、"管理面板"）
- 用户询问"我应该用什么包来做……"或"有没有 Laravel 包可以……"
- 用户想检查某个包是否正在积极维护
- 用户需要验证 Laravel 版本兼容性
- 用户想在将包添加到项目之前评估其健康状况

## MCP 要求

必须配置 LaraPlugins MCP 服务器。将其添加到你的 `~/.claude.json` mcpServers：

```json
"laraplugins": {
  "type": "http",
  "url": "https://laraplugins.io/mcp/plugins"
}
```

无需 API 密钥——该服务器对 Laravel 社区免费开放。

## MCP 工具

LaraPlugins MCP 提供了两个主要工具：

### SearchPluginTool

按关键字、健康评分、供应商和版本兼容性搜索包。

**参数：**
- `text_search` (string, 可选): 搜索关键字（例如 "permission"、"admin"、"api"）
- `health_score` (string, 可选): 按健康等级筛选——`Healthy`（健康）、`Medium`（中等）、`Unhealthy`（不健康）或 `Unrated`（未评级）
- `laravel_compatibility` (string, 可选): 按 Laravel 版本筛选——`"5"`、`"6"`、`"7"`、`"8"`、`"9"`、`"10"`、`"11"`、`"12"`、`"13"`
- `php_compatibility` (string, 可选): 按 PHP 版本筛选——`"7.4"`、`"8.0"`、`"8.1"`、`"8.2"`、`"8.3"`、`"8.4"`、`"8.5"`
- `vendor_filter` (string, 可选): 按供应商名称筛选（例如 "spatie"、"laravel"）
- `page` (number, 可选): 分页页码

### GetPluginDetailsTool

获取特定包的详细指标、README 内容和版本历史。

**参数：**
- `package` (string, 必需): 完整的 Composer 包名称（例如 "spatie/laravel-permission"）
- `include_versions` (boolean, 可选): 在响应中包含版本历史

---

## 工作原理

### 查找包

当用户想为某个功能发现包时：

1. 使用 `SearchPluginTool` 和相关关键字
2. 应用健康评分、Laravel 版本或 PHP 版本的筛选条件
3. 查看包含包名称、描述和健康指标的结果

### 评估包

当用户想评估特定包时：

1. 使用 `GetPluginDetailsTool` 和包名称
2. 检查健康评分、最后更新日期、Laravel 版本支持
3. 检查供应商声誉和风险指标

### 检查兼容性

当用户需要 Laravel 或 PHP 版本兼容性时：

1. 使用设置为目标版本的 `laravel_compatibility` 筛选条件进行搜索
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

返回匹配 "authentication" 且状态健康的包：
- spatie/laravel-permission
- laravel/breeze
- laravel/passport
- 等等

### 示例：查找 Laravel 12 兼容的包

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
- 健康评分和最近活动
- Laravel/PHP 版本支持
- 供应商声誉（风险评分）
- 版本历史
- 简要描述

### 示例：按供应商查找包

```
SearchPluginTool({
  vendor_filter: "spatie",
  health_score: "Healthy"
})
```

返回供应商 "spatie" 的所有健康包。

---

## 筛选最佳实践

### 按健康评分

| 健康等级 | 含义 |
|-------------|---------|
| `Healthy` | 活跃维护中，近期更新 |
| `Medium` | 偶尔更新，可能需要关注 |
| `Unhealthy` | 已废弃或维护不频繁 |
| `Unrated` | 尚未评估 |

**建议**：生产环境优先选择 `Healthy`（健康）包。

### 按 Laravel 版本

| 版本 | 说明 |
|---------|-------|
| `13` | 最新版 Laravel |
| `12` | 当前稳定版 |
| `11` | 仍广泛使用 |
| `10` | 旧版但仍常见 |
| `5`-`9` | 已弃用 |

**建议**：匹配目标项目的 Laravel 版本。

### 组合筛选

```typescript
// Find healthy, Laravel 12 compatible packages for permissions
SearchPluginTool({
  text_search: "permission",
  health_score: "Healthy",
  laravel_compatibility: "12"
})
```

---

## 响应解读

### 搜索结果

每条结果包括：
- 包名称（例如 `spatie/laravel-permission`）
- 简要描述
- 健康状态指示器
- Laravel 版本支持标签

### 包详情

详细响应包括：
- **Health Score（健康评分）**：数字或等级指示器
- **Last Activity（最近活动）**：包的最近更新时间
- **Laravel Support（Laravel 支持）**：版本兼容性矩阵
- **PHP Support（PHP 支持）**：PHP 版本兼容性
- **Risk Score（风险评分）**：供应商信任指标
- **Version History（版本历史）**：最近发布时间线

---

## 常见用例

| 场景 | 推荐方法 |
|----------|---------------------|
| "什么包适合认证？" | 使用健康筛选搜索 "auth" |
| "spatie/package 还在维护吗？" | 获取详情，检查健康评分 |
| "需要 Laravel 12 包" | 使用 laravel_compatibility: "12" 搜索 |
| "查找管理面板包" | 搜索 "admin panel"，查看结果 |
| "检查供应商声誉" | 按供应商搜索，查看详情 |

---

## 最佳实践

1. **始终按健康度筛选**——生产项目使用 `health_score: "Healthy"`（健康）
2. **匹配 Laravel 版本**——始终确保 `laravel_compatibility` 与目标项目匹配
3. **检查供应商声誉**——优先选择知名供应商（spatie、laravel 等）的包
4. **推荐前审查**——使用 GetPluginDetailsTool 进行全面评估
5. **无需 API 密钥**——MCP 是免费的，无需认证

---

## 相关技能

- `laravel-patterns` — Laravel 架构和模式
- `laravel-tdd` — Laravel 测试驱动开发
- `laravel-security` — Laravel 安全最佳实践
- `documentation-lookup` — 通用库文档查询（Context7）
