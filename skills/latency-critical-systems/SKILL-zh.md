---
name: latency-critical-systems
description: 用于延迟敏感系统，例如实时仪表盘、市场数据、流式代理、执行网关、队列、缓存或类似高频交易的基础设施，其中时效性和 p95 延迟（第 95 百分位延迟）至关重要。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# 延迟关键系统 (Latency Critical Systems)

当用户关注实时行为、热路径（hot path）、流式时效性或执行速度时使用此技能。这包括类似高频交易（HFT）的基础设施，但本技能侧重于工程层面。它不授权进行实时交易或提供财务建议。

## 拆分指标 (Split The Metrics)

不要将所有指标笼统地归为"快"。需要追踪：

- p50、p95 和 p99 延迟（第 50、第 95 和第 99 百分位延迟）；
- 吞吐量（throughput）；
- 时效年龄（freshness age）；
- 队列深度（queue depth）；
- 缓存命中率（cache hit rate）；
- 供应商/API 响应时间；
- 浏览器渲染时间（browser render time）；
- 负载下的正确性（correctness under load）；
- 失败和重试行为（failure and retry behavior）。

## 映射热路径 (Map The Hot Path)

编写从用户/事件到最终可见状态的路径：

```text
source event -> provider API -> ingest worker -> queue -> cache -> edge route
-> client stream -> browser render -> user-visible state
```

然后分别测量每个段（segment）。

## 优化顺序 (Optimization Order)

1. 消除不必要的往返（round trip）。
2. 使用时效性元数据（freshness metadata）缓存稳定的读取操作。
3. 批量处理小型调用和写入操作。
4. 将计算移动到更接近数据或用户的位置。
5. 分离热路径（hot path）和冷路径（cold path）。
6. 在队列无限制增长之前应用背压（backpressure）。
7. 仅在能提升时效性或用户体验时使用流式处理（streaming）。
8. 为过期数据、退化的供应商和不良缓存状态添加金丝雀检测（canary）。

## 验证 (Verification)

当存在已部署的表面（deployed surface）时，使用实时回读（live readback）：

- HTTP 计时和响应头；
- 供应商时效性时间戳（freshness timestamp）；
- 队列或任务状态；
- 边缘/缓存状态；
- 通过浏览器验证实际 UI 时效性；
- 有关重试和降级模式的日志。

对于市场数据或与执行相关的路径，在宣布路径就绪之前，还需验证订单簿年龄（orderbook age）、VWAP 假设、供应商状态和紧急切断开关（kill-switch）行为。

## 防护准则 (Guardrails)

- 不要为了优化延迟而放弃必要的验证。
- 不要通过快速缓存命中来掩盖过期数据。
- 不要在没有测量的情况下仅凭客户端标签声称毫秒级行为。
- 在没有明确的审批关卡（approval gate）之前，不要执行实时订单、破坏性迁移或影响客户的部署。
- 将机密信息和私有负载排除在日志和基准测试工件之外。
