---
name: parallel-execution-optimizer
description: 当用户希望通过并行工作、并发代理、批量工具调用、隔离工作树或多个独立验证通道来大幅加快任务完成速度，同时不损失正确性时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# 并行执行优化器 (Parallel Execution Optimizer)

当速度来源于同时执行独立工作时使用本技能：
仓库检查、文件读取、API检查、浏览器检查、构建/测试通道、
部署回读或多工作树实现轮次。

## 核心模式 (Core Pattern)

将紧迫性转化为行动前的依赖关系图。

1. 定义目标和完成信号。
2. 将工作拆分为通道 (lanes)。
3. 将每个通道标记为并行、顺序或门控。
4. 同时运行独立的读取/检查。
5. 按文件、工作树、分支、服务或数据集保持写入隔离。
6. 仅在证据显示通道兼容后进行合并。
7. 以验证表结束，而非模糊的速度声明。

## 通道矩阵 (Lane Matrix)

在大量推送之前，编写一个简洁的矩阵：

```text
Lane | Can run in parallel? | Write surface | Risk | Verification
Repo scan | yes | none | low | rg/git status outputs
Backend patch | maybe | src/api | medium | unit tests
Frontend patch | maybe | app/components | medium | browser screenshot
Deploy readback | after build | remote service | high | live URL + logs
```

仅当写入表面不冲突时，才并行运行通道。

## 执行规则 (Execution Rules)

- 批量处理文件读取、搜索、状态检查和元数据查询。
- 对大型不相关的实现通道使用隔离工作树。
- 在单独的会话中启动长时间运行的测试、构建、回填和部署，
  然后有目的地轮询它们。
- 如果某个通道发现阻碍因素并改变计划，暂停依赖的通道
  并更新矩阵。
- 不要让后台进程在轮次结束后继续存在，除非用户明确
  要求持续服务。
- 未经明确门控，不要并行化破坏性命令、迁移、对同一表的写入
  或影响线上客户的部署。

## 输出格式 (Output Shape)

报告时使用：

```text
Parallel execution result:
- Lanes run: 5
- Lanes completed: 4
- Blocked lane: deploy readback, waiting on DNS propagation
- Fast path found: batched repo scan + focused tests
- Verification: lint pass, unit pass, live smoke pass
```

## 失败模式 (Failure Modes)

- 过多并行导致冲突的编辑。
- 对工具进行基准测试而非对任务进行基准测试。
- 在正确性得到验证之前就将"快速"视为完成。
- 忘记轮询正在运行的会话。
- 在成功摘要中隐藏跳过的检查。
