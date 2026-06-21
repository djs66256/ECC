# 更新 Codemaps

分析代码库结构，生成精简 token 的架构文档。

## 步骤 1：扫描项目结构

1. 识别项目类型（monorepo、单应用、库、微服务）
2. 找到所有源代码目录（`src/`、`lib/`、`app/`、`packages/`）
3. 映射入口点（entry points，如 `main.ts`、`index.ts`、`app.py`、`main.go` 等）

## 步骤 2：生成 Codemaps

在 `docs/CODEMAPS/`（或 `.reports/codemaps/`）中创建或更新 codemaps：

| 文件 | 内容 |
|------|----------|
| `architecture.md` | 高层系统图、服务边界、数据流 |
| `backend.md` | API 路由、中间件链、服务到仓库的映射 |
| `frontend.md` | 页面树、组件层级、状态管理流程 |
| `data.md` | 数据库表、关系、迁移历史 |
| `dependencies.md` | 外部服务、第三方集成、共享库 |

### Codemap 格式

每个 codemap 应在 token 上保持精简 —— 针对 AI 上下文消耗进行优化：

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

## 步骤 3：差异检测

1. 如果存在之前的 codemap，计算差异百分比
2. 如果变更超过 30%，显示差异并在覆盖前请求用户批准
3. 如果变更不超过 30%，直接原地更新

## 步骤 4：添加元数据

在每个 codemap 中添加新鲜度标头（freshness header）：

```markdown
<!-- Generated: 2026-02-11 | Files scanned: 142 | Token estimate: ~800 -->
```

## 步骤 5：保存分析报告

在 `.reports/codemap-diff.txt` 中写入摘要：
- 自上次扫描以来添加/删除/修改的文件
- 检测到的新依赖项
- 架构变更（新路由、新服务等）
- 针对 90 天以上未更新的文档的过时警报

## 提示

- 关注**高层结构**，而非实现细节
- 优先使用**文件路径和函数签名**，而非完整代码块
- 保持每个 codemap 在 **1000 tokens 以下**，以便高效加载上下文
- 使用 ASCII 图表表示数据流，而非冗长的文字描述
- 在大型功能添加或重构会话后运行
