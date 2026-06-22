# GAN 风格 Harness（开发框架）示例

展示如何针对不同项目类型使用 Generator-Evaluator（生成器-评估器）harness 的示例。

## 快速开始（Quick Start）

```bash
# 全栈 Web 应用（使用全部三个 agent）
./scripts/gan-harness.sh "Build a project management app with Kanban boards and team collaboration"

# 前端设计（跳过 planner，专注于设计迭代）
GAN_SKIP_PLANNER=true ./scripts/gan-harness.sh "Create a stunning landing page for a crypto portfolio tracker"

# 仅 API（无需浏览器测试）
GAN_EVAL_MODE=code-only ./scripts/gan-harness.sh "Build a REST API for a recipe sharing platform with search and ratings"

# 紧预算（更少的迭代次数，更低的阈值）
GAN_MAX_ITERATIONS=5 GAN_PASS_THRESHOLD=6.5 ./scripts/gan-harness.sh "Build a todo app with categories and due dates"
```

## 示例：使用命令（Using the Command）

```bash
# 在 Claude Code 交互模式中：
/project:gan-build "Build a music streaming dashboard with playlists, visualizer, and social features"

# 带选项：
/project:gan-build "Build a recipe sharing platform" --max-iterations 10 --pass-threshold 7.5 --eval-mode screenshot
```

## 示例：手动三 Agent 运行（Manual Three-Agent Run）

如需最大控制，可分别运行每个 agent：

```bash
# 步骤 1：计划（生成 spec.md）
claude -p --model opus "$(cat agents/gan-planner.md)

Your brief: 'Build a retro game maker with sprite editor and level designer'

Write the full spec to gan-harness/spec.md and eval rubric to gan-harness/eval-rubric.md."

# 步骤 2：生成（迭代 1）
claude -p --model opus "$(cat agents/gan-generator.md)

Iteration 1. Read gan-harness/spec.md. Build the initial application.
Start dev server on port 3000. Commit as iteration-001."

# 步骤 3：评估（迭代 1）
claude -p --model opus "$(cat agents/gan-evaluator.md)

Iteration 1. Read gan-harness/eval-rubric.md.
Test http://localhost:3000. Write feedback to gan-harness/feedback/feedback-001.md.
Be ruthlessly strict."

# 步骤 4：生成（迭代 2 — 读取反馈）
claude -p --model opus "$(cat agents/gan-generator.md)

Iteration 2. Read gan-harness/feedback/feedback-001.md FIRST.
Address every issue. Then read gan-harness/spec.md for remaining features.
Commit as iteration-002."

# 重复步骤 3-4 直到满意
```

## 示例：自定义评估标准（Custom Evaluation Criteria）

针对非可视化项目（API、CLI、库），自定义评估量规（rubric）：

```bash
mkdir -p gan-harness
cat > gan-harness/eval-rubric.md << 'EOF'
# API Evaluation Rubric

### Correctness (weight: 0.4)
- Do all endpoints return expected data?
- Are edge cases handled (empty inputs, large payloads)?
- Do error responses have proper status codes?

### Performance (weight: 0.2)
- Response times under 100ms for simple queries?
- Database queries optimized (no N+1)?
- Pagination implemented for list endpoints?

### Security (weight: 0.2)
- Input validation on all endpoints?
- SQL injection prevention?
- Rate limiting implemented?
- Authentication properly enforced?

### Documentation (weight: 0.2)
- OpenAPI spec generated?
- All endpoints documented?
- Example requests/responses provided?
EOF

GAN_SKIP_PLANNER=true GAN_EVAL_MODE=code-only ./scripts/gan-harness.sh "Build a REST API for task management"
```

## 项目类型与推荐设置（Project Types and Recommended Settings）

| 项目类型（Project Type） | 评估模式（Eval Mode） | 迭代次数 | 阈值（Threshold） | 预估成本（Est. Cost） |
|------------------------|---------------------|----------|-----------------|---------------------|
| 全栈 Web 应用 | playwright | 10-15 | 7.0 | $100-200 |
| 着陆页（Landing page） | screenshot | 5-8 | 7.5 | $30-60 |
| REST API | code-only | 5-8 | 7.0 | $30-60 |
| CLI 工具 | code-only | 3-5 | 6.5 | $15-30 |
| 数据仪表盘（Data dashboard） | playwright | 8-12 | 7.0 | $60-120 |
| 游戏（Game） | playwright | 10-15 | 7.0 | $100-200 |

## 理解输出（Understanding the Output）

每次运行后，请检查：

1. **`gan-harness/build-report.md`** — 最终摘要，包含评分进展（score progression）
2. **`gan-harness/feedback/`** — 所有评估反馈（有助于理解质量演变）
3. **`gan-harness/spec.md`** — 完整规格说明（如需手动继续迭代时非常有用）
4. **评分进展（Score progression）** — 应显示稳步提升。平台期表明模型已达到其能力上限。

## 提示（Tips）

1. **从一个清晰的需求概要开始** — "用 X 和 Y 构建 Z" 远胜于"做个酷的东西"
2. **迭代次数不要少于 5 次** — 前 2-3 次迭代通常低于阈值
3. **UI 项目使用 `playwright` 模式** — 仅截图模式会遗漏交互类错误
4. **审阅反馈文件** — 即使最终评分通过，反馈中仍包含有价值的见解
5. **在 spec 上持续迭代** — 如果结果不理想，改进 `spec.md` 并使用 `--skip-planner` 重新运行
