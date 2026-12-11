---
name: skill-workbench
description: 创建、改写或评测 Claude Code skill；诊断 skill 漏触发、误触发或触发后没有改善结果。处理 skill 本身，不代替现有 skill 执行业务任务。
argument-hint: '[write|test|improve] [目标、skill 路径或失败案例]'
---

# 写和测 Claude Code skill

按请求选模式：`write` 新建，`test` 只检查和评测，`improve` 修复已有 skill。自然语言同样有效。`test` 可以在临时目录准备评测，但不改被测 skill 与仓库配置。新建默认放在项目的 `.claude/skills/<name>/SKILL.md`；改写前先读目标和相关引用。

## 1. 先写用例

用一句话说清：收到什么请求，在什么约束下，交出什么可检查的结果。聚焦一个主要用途。比如，解释某个内部 API 的坑和验证一个产品流程通常是两个 skill。

优先用真实请求和失败记录；没有就用明确标为合成的例子。动笔前至少留一个典型请求、一个看似相关但不该触发的请求、一个会踩到关键陷阱或缺依赖的请求。为每条写下预期触发和可观察的结果。改版前保留旧版，作为对照。

## 2. 写最小可用版本

- **用 `description` 说明何时触发。** 用用户真正会说的话，点明最容易混淆的相邻任务。若流程只应由人启动，用 `disable-model-invocation: true`，并验证自动不触发、显式可调用。
- **正文写模型默认不会做的事。** 写清交付物、约束和完成证据。把已有失败放进 `Gotchas`，每条写明什么情况下会错、该怎么做、怎么确认。未复现的问题标为假设。只固定有依赖关系或安全要求的步骤，其余让模型按现场情况选择。
- **按需拆文件。** `SKILL.md` 保留每次都要读的内容。详情进 `references/`，模板进 `assets/`，稳定的重复操作或断言进 `scripts/`。在链接旁写明什么时候读或运行。先用一个文件，有需求再拆。
- **依赖要有退路。** 涉及配置、跨次状态、其他 skill、MCP、hook 或分发时，读 [扩展与分发](references/extensions.md)。

## 3. 分开验证触发和效果

按 [评测规程](references/evaluation.md) 做静态检查、触发测试和行为对照。测本 skill 时，用 [自测用例](evals/cases.md)。触发测试用原始用户请求，行为对照可以显式启用 skill。未经授权，不把项目材料提交给外部评测服务，也不为测试放宽工具权限。

## 4. 按失败证据迭代

漏触发或误触发，先改描述或调用设置；触发了但做错，查正文、引用条件和 Gotchas；操作不稳定，考虑加脚本和断言；缺配置或权限，修准备条件或退路。每轮只改一类原因，复跑失败用例和相邻正反例。把能复现的新陷阱和对应回归用例一起留下。

交付时列文件路径，分别报告静态检查、触发和行为的结果：`通过 / 失败 / 未运行`，给出证据或阻塞原因。手工推演不算真实会话通过；对照没显示改善，就如实报告。

来源：[Lessons from building Claude Code: How we use skills](https://claude.com/blog/lessons-from-building-claude-code-how-we-use-skills)。触发与行为对照是本 skill 在文章经验上补充的评测方法。
