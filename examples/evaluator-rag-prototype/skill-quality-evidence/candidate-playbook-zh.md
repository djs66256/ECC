# 技能质量证据手册 (Skill Quality Evidence Playbook)

候选 ID: `evidence-backed-skill-amendment`

当 PR（Pull Request，拉取请求）或后续提议新增、重写或修订技能（skill）、代理（agent）、命令（command）或规则指南界面（guidance surface）时，请使用本手册（playbook）。

## 可接受的路径 (Accepted Path)

1. 指明被修改的指南界面及其源文件。
2. 从 `docs/SKILL-DEVELOPMENT-GUIDE.md` 中获取质量契约（quality contract）。
3. 将提议的变更与 `skills/*/SKILL.md` 下相近且有针对性的示例进行对比。
4. 记录证明变更合理的证据来源：
   - 观察到的技能运行失败；
   - 用户反馈；
   - 重复出现的审查发现；
   - 参考集（reference set）中的空白；
   - 失败的示例或回归测试。
5. 保持范围狭窄。一项技能应覆盖一个领域、工作流或可复用的模式。
6. 仅在示例可以验证时添加或更新它们。
7. 运行相关的验证关卡：
   - `node scripts/ci/validate-skills.js`
   - `node tests/lib/skill-improvement.test.js`
   - `node tests/lib/skill-evolution.test.js`
   - `npm run catalog:check`
   - 当涉及示例时，运行特定语言的示例命令，如 `npx tsc --noEmit`、`python -m py_compile` 或 `go build`。
8. 在维护者 PR 正文或交接文档中记录验证输出、来源归属（source attribution）和回滚（rollback）说明。

## 应拒绝的路径 (Rejected Path)

不得仅因措辞"听起来更好"就推进含糊的技能重写，除非有观察到的失败证据、示例或参考集作为支撑。

不得合并跨领域的全能技能，这类技能会重复已有针对性技能或使激活行为更不可预测。

不得将私有的操作者上下文、机密信息、令牌（token, 令牌）、个人路径、客户数据或未发布的发布声明复制到技能中。

不得通过评估器运行（evaluator run）更新包清单、插件清单、目录、发布说明或发布状态。

## 最低验证要求 (Minimum Validation)

- `node scripts/ci/validate-skills.js`
- 当目录/包可见的技能界面发生变化时，运行 `npm run catalog:check`
- 当修订行为发生变化时，运行有针对性的技能改进（skill-improvement）或技能演化（skill-evolution）回归测试
- 对被修改的示例进行特定语言的编译/检查（lint）
- `git diff --check`
- 当文档或手册被修改时，进行 Markdown 检查（lint）

保留所贡献技能材料的来源归属，并为未来的维护者 PR 提供回滚指南。
