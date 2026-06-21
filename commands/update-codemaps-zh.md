---
description: 扫描项目结构并生成 token 精简的架构代码地图 (codemaps)。
translated_from: update-codemaps.md
translated_at: 2026-06-21
---

# 更新代码地图 (Update Codemaps)

分析代码库结构并生成 token 精简的架构文档。

## 第一步：扫描项目结构

1. 识别项目类型（monorepo、单应用、库、微服务）
2. 查找所有源代码目录（src/、lib/、app/、packages/）
3. 映射入口点（main.ts、index.ts、app.py、main.go 等）

## 第二步：生成代码地图

在 `docs/CODEMAPS/`（或 `.reports/codemaps/`）中创建或更新代码地图：

| 文件 | 内容 |
|------|------|
| `architecture.md` | 高层级系统图、服务边界、数据流 |
| `backend.md` | API 路由、中间件链、服务到仓储的映射 |
| `frontend.md` | 页面树、组件层级、状态管理流 |
| `data.md` | 数据库表、关系、迁移历史 |
| `dependencies.md` | 外部服务、第三方集成、共享库 |

### 代码地图格式

每个代码地图应为 token 精简模式，针对 AI 上下文消耗进行优化：

```markdown
# Backend Architecture

## Routes
POST /api/users → UserController.create → UserService.create → UserRepo.insert
GET  /api/users/:id → UserController.get → UserService.findById → UserRepo.findById

## Key Files
src/services/user.ts (business logic, 120 lines)
src/repos/user.ts (database access, 80 lines)

## Dependencies
- PostgreSQL (primary data store)
- Redis (session cache, rate limiting)
- Stripe (payment processing)
```

## 第三步：差异检测

1. 如果存在之前的代码地图，计算差异百分比
2. 如果变更超过 30%，展示差异并在覆盖前请求用户批准
3. 如果变更不超过 30%，直接原地更新

## 第四步：添加元数据

为每个代码地图添加新鲜度标记头：

```markdown
<!-- Generated: 2026-02-11 | Files scanned: 142 | Token estimate: ~800 -->
```

## 第五步：保存分析报告

将摘要写入 `.reports/codemap-diff.txt`：
- 自上次扫描以来新增/删除/修改的文件
- 检测到的新依赖
- 架构变更（新增路由、新增服务等）
- 超过 90 天未更新的文档的过期警告

## 提示

- 关注**高层级结构**，而非实现细节
- 优先使用**文件路径和函数签名**，而非完整代码块
- 将每个代码地图控制在 **1000 token 以内**，以实现高效上下文加载
- 使用 ASCII 图表示数据流，而非冗长的文字描述
- 在重大功能添加或重构后运行
