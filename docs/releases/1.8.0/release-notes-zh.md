# ECC v1.8.0 版本发布说明 (Release Notes)

## 定位 (Positioning)

ECC v1.8.0 将项目定位为一个 agent 工具链 (agent harness) 性能系统，而不仅仅是一个配置包。

## 主要改进 (Key Improvements)

- 稳定了钩子 (hooks) 与生命周期 (lifecycle) 行为。
- 扩展了评估 (eval) 与循环 (loop) 操作面。
- 升级 NanoClaw 用于实际运维。
- 改进了跨工具链 (cross-harness) 的对等性（Claude Code、Cursor、OpenCode、Codex）。

## 升级要点 (Upgrade Focus)

1. 验证你环境中的钩子配置文件 (hook profile) 默认值。
2. 运行 `/harness-audit` 为你的项目建立基线。
3. 使用 `/quality-gate` 和更新后的评估工作流 (eval workflow) 来确保一致性。
4. 审查参考生态系统的归属和许可说明：[reference-attribution.md](./reference-attribution.md)。
5. 为合作伙伴/赞助商视角，使用实时分发指标和谈话要点：[../business/metrics-and-sponsorship.md](../../business/metrics-and-sponsorship.md)。
