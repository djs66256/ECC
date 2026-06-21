---
name: springboot-verification
description: Spring Boot 项目的验证循环：构建、静态分析、带覆盖率的测试、安全扫描，以及在发布或 PR 前的差异审查。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Spring Boot 验证循环

在 PR 前、重大变更后、部署前执行。

## 阶段1：构建

```bash
mvn -T 4 clean verify -DskipTests
# 或者
./gradlew clean assemble -x test
```

如果构建失败，则暂停并修复。

## 阶段2：静态分析

Maven（常用插件）:
```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
```

Gradle（如果已配置）:
```bash
./gradlew checkstyleMain pmdMain spotbugsMain
```

## 阶段3：测试 + 覆盖率

```bash
mvn -T 4 test
mvn jacoco:report   # 检查覆盖率是否达到 80% 以上
# 或者
./gradlew test jacocoTestReport
```

报告:
- 总测试数、通过/失败
- 覆盖率%（行/分支）

## 阶段4：安全扫描

```bash
# 依赖项 CVE 检查
mvn org.owasp:dependency-check-maven:check
# 或者
./gradlew dependencyCheckAnalyze

# 密钥检查（git）
git secrets --scan  # 如果已配置
```

## 阶段5：Lint/格式化（可选关卡）

```bash
mvn spotless:apply   # 如果使用 Spotless 插件
./gradlew spotlessApply
```

## 阶段6：差异审查

```bash
git diff --stat
git diff
```

检查清单:
- 没有残留的调试日志（`System.out`、未加防护的 `log.debug`）
- 有意义的错误信息和 HTTP 状态码
- 在必要的位置添加了事务和验证
- 配置变更已记录在文档中

## 输出模板

```
验证报告
===================
构建:       [通过/失败]
静态分析:   [通过/失败] (spotbugs/pmd/checkstyle)
测试:       [通过/失败] (X/Y 通过, Z% 覆盖率)
安全性:     [通过/失败] (发现 CVE: N)
差异:       [X 个文件已变更]

整体:       [已就绪 / 未就绪]

需要修复的问题:
1. ...
2. ...
```

## 持续模式

- 发生重大变更时，或在长时间会话中每 30~60 分钟重新执行各阶段
- 保持短循环: `mvn -T 4 test` + spotbugs 以快速获取反馈

**注意**: 快速反馈胜过迟来的意外。严格把关，在生产系统中将警告视为缺陷。
