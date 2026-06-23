---
name: mle-workflow
description: 面向数据合约、可复现训练、模型评估、部署、监控和回滚的生产级机器学习工程工作流。适用于构建、审查或加固超越一次性笔记本的ML（机器学习）系统。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 机器学习工程工作流 (Machine Learning Engineering Workflow)

使用本技能可将模型工作转化为一个生产级ML（机器学习）系统，具备清晰的数据合约、可重复的训练、可度量的质量门禁、可部署的制品（artifacts）和可运维的监控。

## 何时激活 (When to Activate)

- 规划或审查生产级ML（机器学习）特性、模型刷新、排序系统、推荐系统、分类器、嵌入工作流（embedding workflow）或预测管道（forecasting pipeline）
- 将笔记本（notebook）代码转换为可复用的训练、评估、批量推理（batch inference）或在线推理（online inference）管道（pipeline）
- 设计模型晋升标准（promotion criteria）、离线/在线评估、实验追踪或回滚（rollback）路径
- 调试由数据漂移（data drift）、标签泄漏（label leakage）、过时特征（stale features）、制品不匹配（artifact mismatch）或训练与服务逻辑不一致引起的问题
- 增加模型监控、金丝雀发布（canary rollout）、影子流量（shadow traffic）或部署后质量检查

## 范围校准 (Scope Calibration)

只使用适合当前系统的流程环节。本技能适用于排序、搜索、推荐、分类、预测、嵌入、LLM（大语言模型）工作流、异常检测和批量分析（batch analytics），但不应强行将单一架构套用于所有场景。

- 不要假设每个模型都有监督标签、在线服务、特征存储（feature store）、PyTorch、GPU（图形处理器）、人工审核、A/B test（A/B测试）或实时反馈。
- 当一份数据合约、基线（baseline）、评估脚本和回滚说明就足以让变更可审查时，不要增加繁重的MLOps（机器学习运维）机制。
- 当项目缺少标签、延迟结果、切片定义、生产流量或监控归属时，务必将假设明确说明。
- 将示例视为可互换的脚手架。将指标、服务模式、数据存储和发布机制替换为项目原生等价物。

## 相关技能 (Related Skills)

- `python-patterns` 和 `python-testing` 用于Python实现和pytest覆盖
- `pytorch-patterns` 用于深度学习模型、数据加载器、设备处理和训练循环
- `eval-harness` 和 `ai-regression-testing` 用于晋升门禁和Agent辅助的回归检查
- `database-migrations`、`postgres-patterns` 和 `clickhouse-io` 用于数据存储和分析层面
- `deployment-patterns`、`docker-patterns` 和 `security-review` 用于服务、密钥、容器和生产环境加固

## 复用SWE（软件工程）体系

不要将MLE（机器学习工程）视为与软件工程分离的领域。大多数ECC SWE工作流直接适用于ML（机器学习）系统，通常伴随着更严格的故障模式：

推荐的 `minimal --with capability:machine-learning` 安装方式在保持本技能可用的同时，也保留了核心Agent体系。对于仅技能或Agent受限的执行环境，在目标支持Agent的情况下，将 `skill:mle-workflow` 与 `agent:mle-reviewer` 配对使用。

| SWE体系 (SWE surface) | MLE用途 (MLE use) |
|-------------|---------|
| `product-capability` / `architecture-decision-records` | 将模型工作转化为明确的产品合约，并记录不可逆的数据、模型和发布选择 |
| `repo-scan` / `codebase-onboarding` / `code-tour` | 在引入并行ML（机器学习）技术栈前，先找到现有的训练、特征、服务、评估和监控路径 |
| `plan` / `feature-dev` | 将模型变更作为产品能力进行范围界定，包含数据、评估、服务和回滚阶段 |
| `tdd-workflow` / `python-testing` | 在实现之前测试特征变换、拆分逻辑、指标计算、制品加载和推理模式（inference schemas） |
| `code-reviewer` / `mle-reviewer` | 审查代码质量以及ML（机器学习）特有的泄漏、可复现性、晋升和监控风险 |
| `build-fix` / `pr-test-analyzer` | 诊断故障的CI（持续集成）、不稳定的评估、缺失的测试夹具以及环境特定的模型或依赖项故障 |
| `quality-gate` / `test-coverage` | 要求对变换、指标、推理合约、晋升门禁和回滚行为提供自动化证据 |
| `eval-harness` / `verification-loop` | 将离线指标、切片检查、延迟预算和回滚演练转化为可重复的门禁 |
| `ai-regression-testing` | 将每个生产错误保存为回归测试：缺失特征、过时标签、错误制品、模式漂移或服务不匹配 |
| `api-design` / `backend-patterns` | 设计预测API、批量作业、幂等（idempotent）重训练端点和响应封装 |
| `database-migrations` / `postgres-patterns` / `clickhouse-io` | 版本化标签、特征快照、预测日志、实验指标和漂移分析 |
| `deployment-patterns` / `docker-patterns` | 打包可复现的训练和服务镜像，包含健康检查、资源限制和回滚 |
| `canary-watch` / `dashboard-builder` | 通过模型版本、切片、漂移、延迟、成本和延迟标签仪表盘，让发布健康状态可见 |
| `security-review` / `security-scan` | 检查模型制品、笔记本、提示词、数据集和日志中是否包含密钥、PII（个人身份信息）、不安全的反序列化和供应链风险 |
| `e2e-testing` / `browser-qa` / `accessibility` | 测试消费预测结果的关键产品流程，包括可解释性和降级（fallback）UI状态 |
| `benchmark` / `performance-optimizer` | 测量吞吐量、p95延迟、内存、GPU利用率和每次预测或每次重训练的成本 |
| `cost-aware-llm-pipeline` / `token-budget-advisor` | 根据质量、延迟和预算来路由LLM（大语言模型）/嵌入工作负载，而不是默认使用最大模型 |
| `documentation-lookup` / `search-first` | 在编码之前验证模型服务、特征存储、向量数据库和评估工具的最新库行为 |
| `git-workflow` / `github-ops` / `opensource-pipeline` | 以清晰的变更范围、排除生成制品和可复现的测试证据来打包MLE（机器学习工程）变更以供审查 |
| `strategic-compact` / `dmux-workflows` | 将长时间的ML（机器学习）工作拆分为并行轨道：数据合约、评估框架、服务路径、监控和文档 |

## 十大MLE（机器学习工程）任务模拟 (Ten MLE Task Simulations)

在规划或审查MLE（机器学习工程）工作时，将这些仿真作为覆盖检查使用。一个强大的MLE工作流应将每个任务缩减为明确的合约、可复用的SWE（软件工程）体系、自动化证据和可审查的制品（artifact）。

| ID | 常见MLE（机器学习工程）任务 | 精简的ECC路径 | 所需输出 | 覆盖的管线环节 |
|----|-----------------|----------------------|-----------------|------------------------|
| MLE-01 | 界定一个模糊的预测、排序、推荐、分类、嵌入或预测能力 | `product-capability`, `plan`, `architecture-decision-records`, `mle-workflow` | 迭代摘要（Iteration Compact），明确谁关心、决策负责人、成功指标、不可接受的错误、假设、约束和首次实验 | 产品合约、利益相关者损失、风险、发布 |
| MLE-02 | 定义指标目标、标签、数据源和错误预算 | `repo-scan`, `database-reviewer`, `database-migrations`, `postgres-patterns`, `clickhouse-io` | 数据和指标合约，明确实体粒度、标签时机、标签置信度、特征时机、时间点连接、拆分策略和数据集快照 | 数据合约、指标设计、泄漏、可复现性 |
| MLE-03 | 在增加复杂度之前构建基线（baseline）模型和评分路径 | `tdd-workflow`, `python-testing`, `python-patterns`, `code-reviewer` | 基线评分器，包含混淆矩阵（confusion matrix）、校准说明、延迟/成本估算、已知弱点和关于评分形状及确定性的测试 | 基线、评分、测试、服务一致性 |
| MLE-04 | 基于关于什么区分结果（outcomes）的假设生成特征 | `python-patterns`, `pytorch-patterns`, `docker-patterns`, `deployment-patterns` | 特征计划和变换模块，涵盖信号来源、缺失值、异常值、相关性、泄漏检查和训练/服务等价性 | 特征管线、泄漏、训练、制品 |
| MLE-05 | 在权衡下调整阈值、配置和模型复杂度 | `eval-harness`, `ai-regression-testing`, `quality-gate`, `test-coverage` | 阈值/配置报告，比较精确率（precision）、召回率（recall）、F1分数（F1）、曲线下面积（AUC）、校准、群体切片、延迟、成本、复杂度和可接受错误类别 | 评估、阈值、晋升、回归 |
| MLE-06 | 运行错误分析并将错误转化为下一轮实验 | `eval-harness`, `ai-regression-testing`, `mle-reviewer`, `silent-failure-hunter` | 错误聚类报告，针对假阳性、假阴性、模糊标签、过时特征、缺失信号和错误追踪（bug traces），附经验总结 | 错误分析、错误追踪、迭代、回归 |
| MLE-07 | 打包用于批量推理或在线推理的模型制品 | `api-design`, `backend-patterns`, `security-review`, `security-scan` | 带版本号的制品包，包含预处理、配置、依赖约束、模式验证、安全加载和PII（个人身份信息）安全的日志 | 制品、安全、推理合约 |
| MLE-08 | 上线在线服务或批量评分，附带反馈捕获 | `api-design`, `backend-patterns`, `e2e-testing`, `browser-qa`, `accessibility` | 预测端点或批量作业，包含响应封装、超时、批处理、降级（fallback）、模型版本、置信度、反馈日志记录和产品流程测试 | 服务、批量推理、降级、用户工作流 |
| MLE-09 | 通过影子流量（shadow traffic）、金丝雀（canary）、A/B测试或回滚来发布模型 | `canary-watch`, `dashboard-builder`, `verification-loop`, `performance-optimizer` | 发布计划，明确流量分配、仪表盘、p95延迟、成本、质量护栏（guardrails）、回滚制品和回滚触发条件 | 部署、金丝雀、回滚 |
| MLE-10 | 在发布后运维、调试和刷新生产模型 | `silent-failure-hunter`, `dashboard-builder`, `mle-reviewer`, `doc-updater`, `github-ops` | 观察日志（Observation Ledger）和刷新计划，包含漂移检查、延迟标签健康、告警负责人、预案更新、重训练标准和PR（拉取请求）证据 | 监控、事件响应、重训练 |

## 迭代摘要 (Iteration Compact)

在触及模型代码之前，将工作压缩成一个可审查的制品。它应足够简短以放入PR（拉取请求）描述中，并且足够精确以便另一位工程师能够对权衡提出质疑。

```text
Goal:
Who cares:
Decision owner:
User or system action changed by the model:
Success metric:
Guardrail metrics:
Mistake budget:
Unacceptable mistakes:
Acceptable mistakes:
Assumptions:
Constraints:
Labels and data snapshot:
Baseline:
Candidate signals:
Threshold or config plan:
Eval slices:
Known risks:
Next experiment:
Rollback or fallback:
```

此摘要是MLE（机器学习工程）版的SWE（软件工程）设计记录。它防止团队优化一个没人信任的指标、添加不能解决真实错误模式的特征，或者在没有回滚的情况下交付复杂性。

## 决策大脑 (Decision Brain)

每当任务模糊、影响重大或指标密集时，使用此循环：

1. 从决策开始，而不是从模型开始。确定改变下游行为的具体行动。
2. 明确谁关心以及为什么。不同的利益相关者为假阳性、假阴性、延迟、计算开销、不透明性或错失机会付出不同的代价。
3. 将模糊性转化为假设。问什么信号能够区分结果，什么证据能够推翻它，以及什么简单的基线应该难以被击败。
4. 在发明自定制系统之前，研究现有成果或相近的已知问题。
5. 用 `(概率, 置信度) x (代价, 严重性, 重要性, 影响)` 对选择进行评分。
6. 考虑对抗性行为、激励、选择性披露、分布漂移（distribution shift）和反馈循环（feedback loops）。
7. 优先选择能减少最重要错误的最简单变更。简单不是懒惰；它是一种在保持迭代速度的同时最小化严重错误的方法。
8. 记录决策、证据、反驳论点和下一个可逆步骤。

## 指标与错误经济学 (Metric and Mistake Economics)

从失败代价出发选择指标，而非出于习惯：

- 尽早使用混淆矩阵（confusion matrix），让团队能够讨论具体的假阳性和假阴性，而非抽象的准确率。
- 当错误正向决策的代价占主导时，优先考虑精确率（precision）。
- 当漏掉正向结果的代价占主导时，优先考虑召回率（recall）。
- 仅当精确率/召回率的权衡真正平衡且可解释时，才使用F1分数（F1）。
- 当排序质量比单一阈值更重要时，使用曲线下面积（AUC）或排序指标。
- 将延迟、吞吐量、内存和成本作为一级指标追踪，因为它们决定了可行的模型复杂度。
- 在庆祝离线指标提升之前，先与基线（baseline）和当前生产模型进行比较。
- 将真实世界反馈信号视为带有偏差、滞后和覆盖缺口的延迟标签；未经分析，不要将其视为真实标签。

每个指标选择都应说明：它使哪种错误更便宜、哪种错误更可能发生，以及谁来承担该代价。

## 数据与特征假设 (Data and Feature Hypotheses)

特征应源于分离理论（theory of separation）：

- 文本、类别字段、数值历史、图关系、近因性、频率和聚合值是候选信号族（candidate signal families），而非自动特征。
- 对于每个特征族，说明它为什么能够区分结果，以及它可能如何泄露未来信息。
- 对于噪声标签，考虑仲裁、标签置信度、软目标（soft targets）或置信度加权。
- 对于类别不平衡，比较加权损失、重采样、阈值移动和校准后的决策规则。
- 对于缺失值，决定缺失是否具有信息性、是否可插补，或是应该放弃预测的原因。
- 对于异常值，决定是否裁剪、分桶、调查，或将其保留为罕见但重要的信号。
- 对于相关特征，检查它们是冗余的、不稳定的，还是不可用未来状态的代理。

在错误分析表明基线（baseline）因某个额外信号或模型容量有可能修复的原因而失败之前，不要增加模型复杂度。

## 错误分析循环 (Error Analysis Loop)

每次基线（baseline）、训练运行、阈值变更或配置变更之后：

1. 将错误拆分为假阳性、假阴性、放弃预测、低置信度案例和系统故障。
2. 按共有特征对错误进行聚类：语言、实体类型、来源、时间、地域、设备、稀疏性、近因性、特征新鲜度、标签来源或模型版本。
3. 将模型错误与数据缺陷、标签模糊性、产品模糊性、工具缺口和服务不匹配区分开来。
4. 将每个主要聚类追溯到四种行动之一：更好的标签、更好的特征、更好的阈值/配置，或更好的产品降级（fallback）。
5. 将每个重要错误保存为回归测试、评估切片、仪表盘面板或预案条目。
6. 将下一轮迭代写成一个可证伪的实验，而非一个模糊的"改进模型"任务。

最强大的MLE（机器学习工程）循环不是 训练 -> 指标 -> 发布。而是 错误 -> 聚类 -> 假设 -> 实验 -> 证据 -> 更简单的系统。

## 观察日志 (Observation Ledger)

在代码、PR（拉取请求）、实验报告或预案旁边，保留简洁的决策和证据记录：

```text
Iteration:
Change:
Why this mattered:
Metric movement:
Slice movement:
False positives:
False negatives:
Unexpected errors:
Decision:
Tradeoff accepted:
Lesson captured:
Regression added:
Debt created:
Next iteration:
```

使用日志使模型工作具有累积性。目标是让每一次迭代都使下一个决策更容易，而不仅仅是产出一个新的制品。

## 核心工作流 (Core Workflow)

### 1. 定义预测合约 (Define the Prediction Contract)

在编写模型代码之前明确产品级的合约：

- 预测目标和决策负责人
- 输入实体、输出模式、置信度/校准字段以及允许的延迟
- 批量、在线、流式或混合服务模式
- 当模型、特征存储或依赖不可用时的降级（fallback）行为
- 高影响决策的人工审核或覆盖路径
- 输入、预测和标签的隐私、保留和审计要求

不要接受"改进模型"作为需求。将模型与可观察的产品行为和可度量的验收门禁相关联。

### 2. 锁定数据合约 (Lock the Data Contract)

每项ML（机器学习）任务都需要一份明确的数据合约：

- 实体粒度和主键
- 标签定义、标签时间戳和标签可用性延迟
- 特征时间戳、新鲜度SLA（服务水平协议）和时间点连接规则
- 训练、验证、测试和回测的拆分策略
- 必需的列、允许的空值、范围、类别和单位
- 不得进入训练制品或日志的PII（个人身份信息）或敏感字段
- 数据集版本或快照ID，用于可复现性

首先防范泄漏。如果某个特征在预测时不可用，或使用未来信息进行连接，则将其移除或移至仅分析路径。

### 3. 构建可复现的管线 (Build a Reproducible Pipeline)

训练代码应能被另一位工程师运行，而不依赖隐藏的笔记本状态：

- 对所有超参数和路径使用类型化配置文件或数据类（dataclasses）
- 锁定包和模型依赖
- 设置随机种子并记录任何非确定性的GPU（图形处理器）行为
- 记录数据集版本、代码SHA、配置哈希、指标和制品URI
- 将预处理逻辑与模型制品一起保存，而不是单独保存在笔记本中
- 保持训练、评估和推理的变换共享或从同一来源生成
- 使每一步都幂等（idempotent），以便重试不会破坏制品或指标

优先使用不可变值和纯变换函数。避免在特征生成过程中修改共享数据框或全局配置。

```python
import hashlib
from dataclasses import dataclass
from pathlib import Path


@dataclass(frozen=True)
class TrainingConfig:
    dataset_uri: str
    model_dir: Path
    seed: int
    learning_rate: float
    batch_size: int


def artifact_name(config: TrainingConfig, code_sha: str) -> str:
    config_key = f"{config.dataset_uri}:{config.seed}:{config.learning_rate}:{config.batch_size}"
    config_hash = hashlib.sha256(config_key.encode("utf-8")).hexdigest()[:12]
    return f"{code_sha[:12]}-{config_hash}"
```

### 4. 晋升前评估 (Evaluate Before Promotion)

晋升标准应在训练完成之前声明：

- 与基线（baseline）模型和当前生产模型的比较
- 与产品行为对齐的主要指标
- 针对延迟、校准、公平性切片、成本和错误集中度的护栏指标（guardrail metrics）
- 针对重要群体、地域、设备、语言或数据源的切片指标
- 当指标有噪声时的置信区间或重复运行方差
- 高影响模型由人工审查失败示例
- 明确的"禁止发布"阈值

```python
PROMOTION_GATES = {
    "auc": ("min", 0.82),
    "calibration_error": ("max", 0.04),
    "p95_latency_ms": ("max", 80),
}


def assert_promotion_ready(metrics: dict[str, float]) -> None:
    missing = sorted(name for name in PROMOTION_GATES if name not in metrics)
    if missing:
        raise ValueError(f"Model promotion metrics missing required gates: {missing}")

    failures = {
        name: value
        for name, (direction, threshold) in PROMOTION_GATES.items()
        for value in [metrics[name]]
        if (direction == "min" and value < threshold)
        or (direction == "max" and value > threshold)
    }
    if failures:
        raise ValueError(f"Model failed promotion gates: {failures}")
```

使用离线指标作为门禁而非保证。当模型改变产品行为时，在全量发布之前规划影子评估、金丝雀（canary）发布或A/B测试（A/B测试）。

### 5. 为服务打包 (Package for Serving)

ML（机器学习）制品只有在服务合约可测试时才算是生产就绪：

- 模型制品包含版本、训练数据引用、配置和预处理
- 输入模式拒绝无效、过时或超出范围的特征
- 输出模式在必要时包含模型版本和置信度或解释字段
- 服务路径包含超时、批处理、资源限制和降级（fallback）行为
- CPU（中央处理器）/GPU（图形处理器）需求明确且经过测试
- 预测日志避免PII（个人身份信息），并包含足够的标识符用于调试和标签连接
- 集成测试覆盖缺失特征、过时特征、错误类型、空批处理和降级路径

绝不允许仅训练的特征代码与服务特征代码在没有证明等价性的测试的情况下出现分歧。

### 6. 运维模型 (Operate the Model)

模型监控需要系统和质量信号：

- 可用性、错误率、超时率、队列深度和p50/p95/p99延迟
- 特征空值率、范围漂移、类别漂移和新鲜度漂移
- 预测分布漂移和置信度分布漂移
- 标签到达健康状况和延迟质量指标
- 业务KPI（关键绩效指标）护栏和回滚触发条件
- 用于金丝雀（canary）和回滚的按版本仪表盘

每次部署都应有一个回滚计划，指明之前的制品、配置、数据依赖和流量切换机制。

## 审查清单 (Review Checklist)

- [ ] 预测合约明确且可测试
- [ ] 数据合约定义了实体粒度、标签时机、特征时机和快照/版本
- [ ] 泄漏风险已对照预测时可用性进行检查
- [ ] 训练可从代码、配置、数据版本和种子复现
- [ ] 指标与基线（baseline）和当前生产模型进行了比较
- [ ] 高风险群体的切片指标和护栏（guardrails）已包含
- [ ] 晋升门禁已自动化且默认拒绝
- [ ] 训练和服务变换已共享或经过等价性测试
- [ ] 模型制品包含版本、配置、数据集引用和预处理
- [ ] 服务路径验证输入并具有超时、降级（fallback）和回滚行为
- [ ] 监控覆盖系统健康、特征漂移、预测漂移和延迟标签
- [ ] 敏感数据已从制品、日志、提示词和示例中排除

## 反模式 (Anti-Patterns)

- 需要笔记本状态才能复现模型
- 随机拆分将未来数据泄露到验证集或测试集中
- 特征连接忽略了事件时间和标签可用性
- 离线指标提升，但重要切片退化
- 阈值在测试集上反复调优
- 训练预处理被手动复制到服务代码中
- 预测日志中缺少模型版本
- 监控仅检查服务正常运行时间而非数据或预测质量
- 回滚需要重新训练，而不是切换到已知良好的制品

## 输出期望 (Output Expectations)

使用本技能时，返回具体的制品：数据合约、晋升门禁、管线步骤、测试计划、部署计划或审查结果。明确指出阻碍生产就绪的未知因素，而不是用假设来填补它们。
