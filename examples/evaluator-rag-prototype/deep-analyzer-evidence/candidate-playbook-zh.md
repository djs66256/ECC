# 深度分析器证据手册 (Deep Analyzer Evidence Playbook)

候选 ID：`corpus-backed-analyzer-change`

当 PR 修改了仓库分析 (repository analysis)、提交分析 (commit analysis)、架构分类 (architecture classification)、工作流检测 (workflow detection)、模式检测 (pattern detection) 或深度分析风险分类 (deep-analysis risk-taxonomy) 行为时，请使用本手册。

## 可接受的路径

1. 命名已更改的分析器表面 (analyzer surface) 及源文件。
2. 从 `../ECC-Tools/README.md` 中获取深度分析器证据 (Deep Analyzer Evidence) 合约，并从 `../ECC-Tools/src/lib/analyzer.ts` 中获取后续逻辑。
3. 将变更与维护的语料库 (corpus) 或参考证据进行匹配：
   - `../ECC-Tools/src/analyzers/fixtures/deep-analyzer-corpus.ts`
   - `../ECC-Tools/src/analyzers/deep-analyzer-corpus.test.ts`
   - `../ECC-Tools/src/lib/analyzer.compare.test.ts`
4. 对比受影响行为的预期输出：
   - 文件夹类型 (folder type)；
   - 模块组织方式 (module organization)；
   - 测试位置 (test location)；
   - 主要语言 (primary language)；
   - 提交消息类型 (commit message type)；
   - 检测到的工作流名称 (detected workflow names)。
5. 为同一变更表面添加或更新分析器语料库、预期输出快照 (snapshot)、测试夹具 (fixtures)、基准测试 (benchmarks)、黄金用例 (golden cases)、评估集 (evals) 或参考集 (reference sets)。
6. 从 `../ECC-Tools/` 运行相关的验证门禁：
   - `npm test -- src/analyzers/deep-analyzer-corpus.test.ts src/lib/analyzer.compare.test.ts`
   - `npm run typecheck`
   - `npm run lint`
7. 在维护者 PR (Maintainer PR) 正文或交接文档中记录语料库案例、预期输出对比、验证输出及回滚说明。

## 拒绝的路径

未经语料库、快照、测试夹具、基准测试、黄金用例、评估集或参考集的证据支持，不得推动分析器阈值、分类或风险分类变更。

不得仅因为变更很小就抑制"深度分析器证据 (Deep Analyzer Evidence)" PR 风险桶。仅当同处一处的证据覆盖了相同的分析器表面时，才可抑制。

不得仅依赖宽泛的人工评审意见。分析器变更需要具有代表性的仓库形态或包含预期输出的提交历史案例。

不得从评估器运行结果中发布 PR 评论、创建检查运行、同步 Linear、发布包、编辑插件或创建发布工件。

## 最低验证要求

- `npm test -- src/analyzers/deep-analyzer-corpus.test.ts src/lib/analyzer.compare.test.ts`
- `npm run typecheck`
- `npm run lint`
- `git diff --check`
- 当修改文档或手册时运行 Markdown 检查 (Markdown lint)

为分析器证据保留来源归属信息，并为将来的维护者 PR 包含回滚指南。
