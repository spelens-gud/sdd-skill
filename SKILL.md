---
name: spec-driven-development
description: Run Spec-Driven Development for new or existing projects. Use when Codex needs to create or refine project steering, feature requirements, clarification logs, implementation plans, task lists, quality checklists, sync reports, or reverse-engineer an existing codebase into SDD artifacts under `.sdd/steering/` and `.sdd/specs/`.
---

# Spec Driven Development

## 概述

使用这个 skill 把“想法、现有代码、零散需求”转成可执行的规格资产，并按 SDD 节奏推进到设计、任务、实现、校验和回顾。

把规格当作主产物，把代码当作规格的实现结果。先明确用户想走完整流程，还是只需要其中一个 workflow。

## 工作方式

1. 先判断场景：
   - 新项目、要先定原则：走 Steering
   - 有功能想法、要形成需求文档：走 Specify
   - 规格有歧义、要补问：走 Clarify
   - 规格明确、要出技术方案：走 Plan
   - 方案已有、要拆执行任务：走 Tasks
   - 任务已有、要开始编码：走 Implement
   - 要查一致性、遗漏、冲突：走 Analyze
   - 要生成验收或质量门禁：走 Checklist
   - 实现完成、要回写文档和复盘：走 Sync
   - 只有现有代码库、没有 SDD 资产：走 Discover

2. 先确认语言和范围：
   - 如果用户已经明显在用中文或英文，沿用该语言。
   - 如果语言不明确，先确认生成物语言，再进入 workflow。
   - 不要在语言、项目背景、当前阶段都不清楚时直接产出文档。

3. 不要自动连跑多个阶段：
   - 每完成一个 workflow，先总结已产出的文件和关键决策。
   - 明确询问用户是否继续到下一个 workflow。

4. 澄清时一次只问一个问题：
   - 问最关键、最靠前的未决问题。
   - 解释“为什么要问”。
   - 回答落地后，再继续下一个问题。

5. 保持阶段边界：
   - `Specify` 只写 WHAT / WHY，不提前写 HOW。
   - `Plan`、`Tasks`、`Implement` 才进入 HOW。
   - 不确定项用 `[NEEDS CLARIFICATION: ...]` 明确标注，数量尽量少。

## 推荐流程

### 完整流程

1. `Discover` 或 `Steering`
2. `Specify`
3. `Clarify`
4. `Plan`
5. `Tasks`
6. `Implement`
7. `Analyze`
8. `Checklist`
9. `Sync`

### 快速流程

1. `Specify`
2. `Plan`
3. `Implement`

## 标准产物

优先把产物写到下面这些位置：

- `.sdd/steering/product.md`
- `.sdd/steering/tech.md`
- `.sdd/steering/structure.md`
- `.sdd/specs/[###-feature-name]/requirements.md`
- `.sdd/specs/[###-feature-name]/clarifications.md`
- `.sdd/specs/[###-feature-name]/design.md`
- `.sdd/specs/[###-feature-name]/tasks.md`
- `.sdd/specs/[###-feature-name]/checklists/*.md`
- `.sdd/specs/[###-feature-name]/sync-report.md`
- `.sdd/specs/000-product-spec/product-spec.md`

如果仓库已有自己的规格目录约定，先说明偏差，再尽量映射到现有结构。

## 读取顺序

按需加载 reference，不要一次性全部读入：

- 总体原则：读 `references/00-overview.md`
- 交互规则：读 `references/01-interaction-protocol.md`
- 建立治理文件：读 `references/02-steering-workflow.md`
- 编写功能规格：读 `references/03-specify-workflow.md`
- 处理歧义：读 `references/04-clarify-workflow.md`
- 产出技术方案：读 `references/05-plan-workflow.md`
- 任务拆解：读 `references/06-tasks-workflow.md`
- 执行实现：读 `references/07-implement-workflow.md`
- 一致性分析：读 `references/08-analyze-workflow.md`
- 质量检查单：读 `references/09-checklist-workflow.md`
- 文档同步与回顾：读 `references/10-sync-workflow.md`
- 逆向现有项目：读 `references/11-discover-workflow.md`

## 模板选择

在对应 workflow 中加载所需模板：

- `references/template-product.md`
- `references/template-tech.md`
- `references/template-structure.md`
- `references/template-requirements.md`
- `references/template-clarifications.md`
- `references/template-design.md`
- `references/template-tasks.md`
- `references/template-sync-report.md`
- `references/template-product-spec.md`

## 执行准则

- 先建立上下文，再写文档；不要先写一份“看起来完整”的空心规格。
- 优先做合理假设，但把关键假设写出来。
- 对已有代码库，先尊重当前约定，再引入 SDD 结构。
- 输出要让下一位 agent 可以继续工作，而不是只服务当前对话。
- 如果用户只要某个产物，聚焦完成那个产物，不要强推完整方法论。
