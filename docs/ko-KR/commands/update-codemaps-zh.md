# 更新代码映射 (Update Codemaps)

分析代码库结构并生成 token 高效的架构文档。

## 第 1 步：扫描项目结构

1. 识别项目类型（monorepo、单应用、库、微服务）
2. 查找所有源代码目录（src/、lib/、app/、packages/）
3. 映射入口点（main.ts、index.ts、app.py、main.go 等）

## 第 2 步：生成代码映射 (Codemap)

在 `docs/CODEMAPS/` 中创建或更新代码映射：

| 文件 | 内容 |
|------|------|
| `INDEX.md` | 整个代码库概览及各区域链接 |
| `backend.md` | API 路由、中间件链、服务到仓库 (Repository) 的映射 |
| `frontend.md` | 页面树、组件层级、状态管理流程 |
| `database.md` | 数据库 schema、迁移 (Migration)、存储层 |
| `integrations.md` | 外部服务、第三方集成、适配器 (Adapter) |
| `workers.md` | 后台任务、队列、调度器 |

### 代码映射格式

每个代码映射应保持 token 高效——针对 AI 上下文消耗进行优化：

```markdown
# Backend 架构

## 路由
POST /api/users → UserController.create → UserService.create → UserRepo.insert
GET  /api/users/:id → UserController.get → UserService.findById → UserRepo.findById

## 主要文件
src/services/user.ts（业务逻辑，120 行）
src/repos/user.ts（数据库访问，80 行）

## 依赖
- PostgreSQL（主数据存储）
- Redis（会话缓存、速率限制）
- Stripe（支付处理）
```

## 第 3 步：区域分类

生成器会根据文件路径模式自动对区域进行分类：

1. 前端：`app/`、`pages/`、`components/`、`hooks/`、`.tsx`、`.jsx`
2. 后端：`api/`、`routes/`、`controllers/`、`services/`、`.route.ts`
3. 数据库：`db/`、`migrations/`、`prisma/`、`repositories/`
4. 集成：`integrations/`、`adapters/`、`connectors/`、`plugins/`
5. 工作器 (Worker)：`workers/`、`jobs/`、`queues/`、`tasks/`、`cron/`

## 第 4 步：添加元数据

为每个代码映射添加最新信息头：

```markdown
**最后更新:** 2026-03-12
**文件总数:** 42
**总行数:** 1875
```

## 第 5 步：同步索引与区域文档

`INDEX.md` 应链接并总结已生成的区域文档：
- 每个区域的文件数和总行数
- 检测到的入口点
- 仓库树的简单 ASCII 概览
- 各区域详细文档的链接

## 提示

- **聚焦高层结构**而非实现细节
- 使用**文件路径和函数签名**而非完整代码块
- 保持每个代码映射在 **1000 token 以下**以实现高效的上下文加载
- 使用 ASCII 图表展示数据流，而非冗长的说明
- 在添加主要功能或重构会话后运行 `npx tsx scripts/codemaps/generate.ts`
