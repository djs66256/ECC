---
name: mle-workflow
description: 生产级机器学习工程工作流，涵盖数据合约、可复现训练、模型评估、部署、监控和回滚。在构建、审查或强化 ML 系统（超出一次性 notebook 范畴）时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 机器学习工程工作流 (Machine Learning Engineering Workflow)

使用本技能将模型工作转化为生产级 ML 系统，具备清晰的数据合约、可重复的训练、可衡量的质量门禁、可部署的制品和可操作的监控。

## 何时激活 (When to Activate)

- 规划或审查生产级 ML 功能、模型刷新、排序系统、推荐系统、分类器、嵌入工作流或预测流水线
- 将 notebook 代码转换为可复用的训练、评估、批量推理或在线推理流水线
- 设计模型晋升标准、离线/在线评估、实验跟踪或回滚路径
- 调试由数据漂移、标签泄露、特征过期、制品不匹配或训练与服务逻辑不一致引起的故障
- 添加模型监控、金丝雀发布、影子流量或部署后的质量检查

## 范围校准 (Scope Calibration)

仅使用适合当前系统的通道。本技能适用于排序、搜索、推荐、分类器、预测、嵌入、LLM 工作流、异常检测和批量分析，但不应强制所有场景采用同一种架构。

- 不假设每个模型都有监督标签、在线服务、特征存储、PyTorch、GPU、人工审查、A/B 测试或实时反馈。
- 当数据合约、基线、评估脚本和回滚说明已足以使变更可审查时，不要添加繁重的 MLOps 基础设施。
- 当项目缺少标签、结果延迟、切片定义、生产流量或监控所有权时，务必将假设明确化。
- 将示例视为可互换的脚手架。将指标、服务模式、数据存储和发布机制替换为项目原生的等价物。

## 相关技能 (Related Skills)

- `python-patterns` 和 `python-testing`：用于 Python 实现和 pytest 覆盖率
- `pytorch-patterns`：用于深度学习模型、数据加载器、设备处理和训练循环
- `eval-harness` 和 `ai-regression-testing`：用于晋升门禁和辅助回归检查
- `database-migrations`、`postgres-patterns` 和 `clickhouse-io`：用于数据存储和分析接口
- `deployment-patterns`、`docker-patterns` 和 `security-review`：用于服务、密钥、容器和生产环境加固

## 复用 SWE 体系 (Reuse the SWE Surface)

不要将 MLE 视为与软件工程分离的领域。大多数 ECC SWE 工作流直接适用于 ML 系统，通常伴随着更严格的故障模式：

推荐的 `minimal --with capability:machine-learning` 安装方式可在本技能之外保留核心 agent 体系。对于仅技能或 agent 受限的环境，在目标支持 agent 的情况下，将 `skill:mle-workflow` 与 `agent:mle-reviewer` 配合使用。

| SWE 体系 (SWE surface) | MLE 用途 (MLE use) |
|-------------|---------|
| `product-capability` / `architecture-decision-records` | 将模型工作转化为明确的产品合约，记录不可逆的数据、模型和发布选择 |
| `repo-scan` / `codebase-onboarding` / `code-tour` | 在引入并行的 ML 栈之前，查找现有的训练、特征、服务、评估和监控路径 |
| `plan` / `feature-dev` | 将模型变更定义为包含数据、评估、服务和回滚阶段的产品能力 |
| `tdd-workflow` / `python-testing` | 在实现之前测试特征变换、分割逻辑、指标计算、制品加载和推理模式 |
| `code-reviewer` / `mle-reviewer` | 审查代码质量以及 ML 特有的泄露、可复现性、晋升和监控风险 |
| `build-fix` / `pr-test-analyzer` | 诊断 CI 故障、不稳定的评估、缺失的测试夹具以及环境特定的模型或依赖项故障 |
| `quality-gate` / `test-coverage` | 要求对变换、指标、推理合约、晋升门禁和回滚行为提供自动化证据 |
| `eval-harness` / `verification-loop` | 将离线指标、切片检查、延迟预算和回滚演练转化为可重复的门禁 |
| `ai-regression-testing` | 将每个生产缺陷保存为回归：缺失特征、过期标签、错误制品、模式漂移或服务不匹配 |
| `api-design` / `backend-patterns` | 设计预测 API、批处理作业、幂等重训练端点和响应信封 |
| `database-migrations` / `postgres-patterns` / `clickhouse-io` | 管理标签版本、特征快照、预测日志、实验指标和漂移分析 |
| `deployment-patterns` / `docker-patterns` | 打包可复现的训练和服务镜像，包含健康检查、资源限制和回滚 |
| `canary-watch` / `dashboard-builder` | 通过模型版本、切片、漂移、延迟、成本和延迟标签仪表板，使发布健康状态可见 |
| `security-review` / `security-scan` | 检查模型制品、notebook、提示词、数据集和日志中的密钥、PII、不安全的反序列化和供应链风险 |
| `e2e-testing` / `browser-qa` / `accessibility` | 测试使用预测结果的关键产品流程，包括可解释性和降级 UI 状态 |
| `benchmark` / `performance-optimizer` | 衡量吞吐量、p95 延迟、内存、GPU 利用率和每次预测或重训练的成本 |
| `cost-aware-llm-pipeline` / `token-budget-advisor` | 根据质量、延迟和预算路由 LLM/嵌入工作负载，而非默认使用最大的模型 |
| `documentation-lookup` / `search-first` | 在编码前验证模型服务、特征存储、向量数据库和评估工具当前的库行为 |
| `git-workflow` / `github-ops` / `opensource-pipeline` | 将 MLE 变更打包为可审查的内容，范围清晰、排除生成的制品、附带可复现的测试证据 |
| `strategic-compact` / `dmux-workflows` | 将长时间的 ML 工作拆分为并行的轨道：数据合约、评估框架、服务路径、监控和文档 |

## 十项 MLE 任务模拟 (Ten MLE Task Simulations)

在规划或审查 MLE 工作时使用这些模拟作为覆盖检查。一个强大的 MLE 工作流应将每项任务简化为明确的合约、可复用的 SWE 体系、自动化证据和可审查的制品。

| ID | 常见 MLE 任务 (Common MLE task) | 精简后的 ECC 路径 (Streamlined ECC path) | 必需输出 (Required output) | 覆盖的流水线通道 (Pipeline lanes covered) |
|----|-----------------|----------------------|-----------------|------------------------|
| MLE-01 | 定义模糊的预测、排序、推荐、分类、嵌入或预测能力 | `product-capability`, `plan`, `architecture-decision-records`, `mle-workflow` | 迭代摘要：命名谁关心、决策负责人、成功指标、不可接受的错误、假设、约束和首次实验 | 产品合约、利益相关者损失、风险、发布 |
| MLE-02 | 定义指标目标、标签、数据源和错误预算 | `repo-scan`, `database-reviewer`, `database-migrations`, `postgres-patterns`, `clickhouse-io` | 数据和指标合约：实体粒度、标签时间、标签置信度、特征时间、时间点关联、分割策略和数据集快照 | 数据合约、指标设计、泄露、可复现性 |
| MLE-03 | 在增加复杂度之前构建基线模型和评分路径 | `tdd-workflow`, `python-testing`, `python-patterns`, `code-reviewer` | 基线评分器：混淆矩阵、校准说明、延迟/成本估算、已知缺陷、分数形态和确定性的测试 | 基线、评分、测试、服务一致性 |
| MLE-04 | 根据关于什么区分结果的假设生成特征 | `python-patterns`, `pytorch-patterns`, `docker-patterns`, `deployment-patterns` | 特征计划和变换模块：信号来源、缺失值、异常值、相关性、泄露检查和训练/服务等价性 | 特征流水线、泄露、训练、制品 |
| MLE-05 | 在权衡下调整阈值、配置和模型复杂度 | `eval-harness`, `ai-regression-testing`, `quality-gate`, `test-coverage` | 阈值/配置报告：比较精确率、召回率、F1、AUC、校准、分组切片、延迟、成本、复杂度和可接受的错误类别 | 评估、阈值、晋升、回归 |
| MLE-06 | 进行错误分析，将错误转化为下一个实验 | `eval-harness`, `ai-regression-testing`, `mle-reviewer`, `silent-failure-hunter` | 错误聚类报告：假阳性、假阴性、模糊标签、过期特征、缺失信号和错误追踪，附带经验教训 | 错误分析、错误追踪、迭代、回归 |
| MLE-07 | 打包模型制品用于批量或在线推理 | `api-design`, `backend-patterns`, `security-review`, `security-scan` | 版本化制品包：预处理、配置、依赖约束、模式验证、安全加载和 PII 安全的日志 | 制品、安全、推理合约 |
| MLE-08 | 交付在线服务或批量评分并捕获反馈 | `api-design`, `backend-patterns`, `e2e-testing`, `browser-qa`, `accessibility` | 预测端点或批处理作业：响应信封、超时、批处理、降级、模型版本、置信度、反馈日志和产品流程测试 | 服务、批量推理、降级、用户工作流 |
| MLE-09 | 通过影子流量、金丝雀、A/B 测试或回滚发布模型 | `canary-watch`, `dashboard-builder`, `verification-loop`, `performance-optimizer` | 发布计划：流量分割、仪表板、p95 延迟、成本、质量护栏、回滚制品和回滚触发器 | 部署、金丝雀、回滚 |
| MLE-10 | 在生产模型上线后运行、调试和刷新 | `silent-failure-hunter`, `dashboard-builder`, `mle-reviewer`, `doc-updater`, `github-ops` | 观察账本和刷新计划：漂移检查、延迟标签健康、告警负责人、运行手册更新、重训练标准和 PR 证据 | 监控、事件响应、重训练 |

## 迭代摘要 (Iteration Compact)

在接触模型代码之前，将工作压缩为一个可审查的制品。它应足够简短以放入 PR 描述，且足够精确以便其他工程师能够质疑其中的权衡。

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

这个摘要是 MLE 领域中优秀 SWE 设计说明的等价物。它防止团队优化一个无人信任的指标、添加未能解决真正错误模式的特征，或在没有回滚方案的情况下交付复杂性。

## 决策大脑 (Decision Brain)

每当任务模糊、影响重大或指标繁多时，使用此循环：

1. 从决策出发，而非模型。明确会改变下游行为的操作。
2. 明确谁关心以及为什么。不同的利益相关者会为假阳性、假阴性、延迟、计算开销、不透明性或错失机会付出不同的代价。
3. 将模糊性转化为假设。询问什么信号可以区分结果，什么证据可以推翻该假设，以及什么简单基线应当难以被超越。
4. 在发明定制系统之前，先研究已有的成果或相近的已知问题。
5. 用 `(概率, 置信度) x (成本, 严重性, 重要性, 影响)` 为选择评分。
6. 考虑对抗行为、激励因素、选择性披露、分布偏移和反馈循环。
7. 优先选择能够减少最重要错误的、最简单的变更。简单并非偷懒；它是在保持迭代速度的同时最小化失误的方式。
8. 记录决策、证据、反驳论点和下一个可逆步骤。

## 指标与错误经济学 (Metric and Mistake Economics)

从失败成本而非习惯中选择指标：

- 尽早使用混淆矩阵，以便团队讨论具体的假阳性和假阴性，而非抽象的准确率。
- 当错误阳性决策的成本占主导时，优先使用精确率。
- 当遗漏阳性的成本占主导时，优先使用召回率。
- 仅在精确率/召回率的权衡真正平衡且可解释时，使用 F1。
- 当排序质量比单一阈值更重要时，使用 AUC 或排序指标。
- 将延迟、吞吐量、内存和成本作为一等指标进行追踪，因为它们决定了可行的模型复杂度。
- 在庆祝离线增益之前，与基线和当前生产模型进行比较。
- 将现实世界中的反馈信号视为带有偏差、延迟和覆盖缺口的时间延迟标签；未经分析不要将其视为真实答案。

每个指标选择都应说明：它使哪种错误更便宜，使哪种错误更可能发生，以及谁来承担该成本。

## 数据与特征假设 (Data and Feature Hypotheses)

特征应源自关于区分能力的理论：

- 文本、分类字段、数值历史、图关系、时效性、频率和聚合值是候选信号族，而非自动成为特征。
- 对于每个特征族，说明它为何能区分结果，以及它可能如何泄露未来信息。
- 对于噪声标签，考虑裁决机制、标签置信度、软目标或置信度加权。
- 对于类别不平衡，比较加权损失、重采样、阈值移动和校准决策规则。
- 对于缺失值，决定缺失是否具有信息量、是否可以插补，还是应选择弃权。
- 对于异常值，决定是裁剪、分桶、调查还是保留为罕见但重要的信号。
- 对于相关特征，检查它们是冗余、不稳定，还是充当不可用未来状态的代理变量。

在错误分析显示基线失败的原因可以被额外信号或容量合理修复之前，不要增加模型复杂度。

## 错误分析循环 (Error Analysis Loop)

在每次基线、训练运行、阈值变更或配置变更之后：

1. 将错误分为假阳性、假阴性、弃权、低置信度案例和系统故障。
2. 按共同特征聚类错误：语言、实体类型、来源、时间、地理位置、设备、稀疏性、时效性、特征新鲜度、标签来源或模型版本。
3. 区分模型错误、数据错误、标签歧义、产品歧义、仪表化缺口和服务不匹配。
4. 将每个主要聚类追踪到四种策略之一：更好的标签、更好的特征、更好的阈值/配置，或更好的产品降级方案。
5. 将每个重要错误保存为回归测试、评估切片、仪表板面板或运行手册条目。
6. 将下一次迭代写为可证伪的实验，而非含糊的"改进模型"任务。

最强的 MLE 循环不是 训练 -> 指标 -> 发布。而是 错误 -> 聚类 -> 假设 -> 实验 -> 证据 -> 更简单的系统。

## 观察账本 (Observation Ledger)

在代码、PR、实验报告或运行手册旁边维护一个精简的决策和证据轨迹：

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

使用账本使模型工作具有累积性。目标是让每次迭代都使下一个决策更加容易，而不仅仅是产生另一个制品。

## 核心工作流 (Core Workflow)

### 1. 定义预测合约 (Define the Prediction Contract)

在编写模型代码之前，捕获产品级别的合约：

- 预测目标和决策负责人
- 输入实体、输出模式、置信度/校准字段和允许的延迟
- 批量、在线、流式或混合服务模式
- 当模型、特征存储或依赖项不可用时的降级行为
- 高影响决策的人工审查或覆盖路径
- 输入、预测和标签的隐私、保留和审计要求

不要接受"改进模型"作为需求。将模型与可观察的产品行为和可衡量的验收门禁关联起来。

### 2. 锁定数据合约 (Lock the Data Contract)

每项 ML 任务都需要一个明确的数据合约：

- 实体粒度和主键
- 标签定义、标签时间戳和标签可用性延迟
- 特征时间戳、新鲜度 SLA 和时间点关联规则
- 训练、验证、测试和回测分割策略
- 必需的列、允许的空值、范围、类别和单位
- 不得进入训练制品或日志的 PII 或敏感字段
- 用于可复现性的数据集版本或快照 ID

首先防范泄露。如果某个特征在预测时不可用，或使用未来信息进行关联，则将其移除或移至纯分析路径。

### 3. 构建可复现的流水线 (Build a Reproducible Pipeline)

训练代码应可由其他工程师在无隐藏 notebook 状态的情况下运行：

- 对所有超参数和路径使用类型化配置文件或数据类
- 固定包和模型依赖版本
- 设置随机种子并记录任何非确定性 GPU 行为
- 记录数据集版本、代码 SHA、配置哈希、指标和制品 URI
- 将预处理逻辑与模型制品一起保存，而非单独保存在 notebook 中
- 保持训练、评估和推理变换共享或从同一来源生成
- 使每一步都是幂等的，以便重试不会损坏制品或指标

优先使用不可变值和纯变换函数。避免在特征生成期间修改共享数据框或全局配置。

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

### 4. 在晋升前评估 (Evaluate Before Promotion)

晋升标准应在训练完成前声明：

- 与基线模型和当前生产模型的比较
- 与产品行为对齐的主要指标
- 延迟、校准、公平性切片、成本和错误集中度的护栏指标
- 重要人群、地理区域、设备、语言或数据源的切片指标
- 当指标存在噪声时的置信区间或重复运行方差
- 高影响模型的失败示例需由人工审查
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

将离线指标用作门禁，而非保证。当模型改变产品行为时，在全面发布前规划影子评估、金丝雀发布或 A/B 测试。

### 5. 打包用于服务 (Package for Serving)

ML 制品仅在服务合约可测试时才算生产就绪：

- 模型制品包含版本、训练数据引用、配置和预处理
- 输入模式拒绝无效、过期或超出范围的特征
- 输出模式包含模型版本和置信度或解释字段（如有用）
- 服务路径具有超时、批处理、资源限制和降级行为
- CPU/GPU 需求明确且经过测试
- 预测日志避免 PII，并包含足够的标识符用于调试和标签关联
- 集成测试覆盖缺失特征、过期特征、错误类型、空批次和降级路径

绝不允许仅用于训练的特征代码与服务特征代码产生分歧，除非有测试证明两者等价。

### 6. 运行模型 (Operate the Model)

模型监控需要系统和质量两类信号：

- 可用性、错误率、超时率、队列深度和 p50/p95/p99 延迟
- 特征空值率、范围漂移、类别漂移和新鲜度漂移
- 预测分布漂移和置信度分布漂移
- 标签到达健康状况和延迟质量指标
- 业务 KPI 护栏和回滚触发器
- 用于金丝雀和回滚的每个版本仪表板

每次部署都应有回滚计划，明确指定先前的制品、配置、数据依赖和流量切换机制。

## 审查清单 (Review Checklist)

- [ ] 预测合约明确且可测试
- [ ] 数据合约定义了实体粒度、标签时间、特征时间和快照/版本
- [ ] 泄露风险已对照预测时的可用性进行了检查
- [ ] 训练可从代码、配置、数据版本和种子复现
- [ ] 指标与基线和当前生产模型进行了比较
- [ ] 高风险人群包含了切片指标和护栏
- [ ] 晋升门禁已自动化且在失败时阻断
- [ ] 训练和服务变换共享或通过了等价性测试
- [ ] 模型制品携带版本、配置、数据集引用和预处理
- [ ] 服务路径验证输入并具有超时、降级和回滚行为
- [ ] 监控涵盖系统健康、特征漂移、预测漂移和延迟标签
- [ ] 敏感数据已从制品、日志、提示词和示例中排除

## 反模式 (Anti-Patterns)

- 需要 notebook 状态才能复现模型
- 随机分割将未来数据泄露到验证或测试集中
- 特征关联忽略事件时间和标签可用性
- 离线指标提升而重要切片倒退
- 重复在测试集上调整阈值
- 训练预处理被手动复制到服务代码中
- 模型版本在预测日志中缺失
- 监控仅检查服务正常运行时间，而不检查数据或预测质量
- 回滚需要重训练而非切换到已知良好的制品

## 输出预期 (Output Expectations)

使用本技能时，返回具体的制品：数据合约、晋升门禁、流水线步骤、测试计划、部署计划或审查结果。指出阻碍生产就绪的未知项，而非用假设填充它们。
