<p align="center">
  <img src="assets/anti-overengineering-cover.svg" alt="anti-overengineering — 约束边界，自由实现：六层工程指导矩阵" width="100%">
</p>

# anti-overengineering

**Pragmatic AI Engineering — stop overthinking, stop overengineering, build what is needed.**

> 让 AI 在清晰的架构边界内自由实现：减少无意义复杂度，不减少必要工程质量。

## 为什么需要它？

AI 编程有几个不同的特点：

- **上下文有限：** AI 不一定能完整理解整个项目。
- **局部优化倾向：** AI 很容易只解决当前问题，而忽略全局架构。
- **修改具有不确定性：** 修改 A 模块时，可能意外影响 B 模块。
- **容易产生重复实现：** 不知道已有能力时，AI 倾向于重新造轮子。

因此，高内聚、低耦合能显著降低 AI 的认知负担和修改风险。anti-overengineering 进一步把这些架构原则转化为 AI Agent 可执行的工程判断：该约束的地方明确约束，该自由的地方允许 AI 自主选择简单实现。

## 核心原则

- **架构边界强约束：** 系统架构、模块边界和接口契约保持稳定，避免架构漂移与隐式耦合。
- **业务规则明确表达：** 让需求、约束和行为契约清晰，减少语义偏差。
- **内部实现适度自由：** 不机械套用设计模式，让 AI 在边界内寻找最优实现。
- **局部逻辑高度自由：** 简单任务不强制抽象、分层或流程化。
- **安全与正确性优先：** 不因简化而牺牲信任边界校验、安全、数据完整性、可访问性和用户明确要求。

## What it does

- Establishes architecture boundaries: high cohesion, low coupling, explicit contracts, consistent conventions, incremental change.
- Counters overengineering: speculative abstractions, unnecessary layers, duplicate validation, needless dependencies, oversized plans, and gratuitous agent orchestration.
- Uses proportional workflows: requirement discovery, planning, TDD, debugging, review, and verification when their value justifies the cost.
- Preserves essential safeguards: trust-boundary validation, security, data integrity, accessibility, and user requirements.

## Repository layout

- `SKILL.md` — primary Agent Skill entry point.
- `docs/` — finalized Chinese and English architecture guidelines.
- `references/` — architecture, decision, workflow, debugging, collaboration, and influence notes.

## Design principle

> Minimize unnecessary complexity, not necessary engineering.
>
> The goal is not the fewest lines of code. It is the least complexity that remains correct, complete, secure, and maintainable.

## Installation

This repository is an Agent Skill. For compatible agents, install or copy the repository's `SKILL.md` and its referenced `references/` files into the agent's supported skill directory. Follow the installation mechanism documented by your agent platform.

The skill instructions are written in English for broad agent compatibility. The architecture guidelines are available in Chinese and English under `docs/`.

## Influences

This is an original synthesis informed by workflow concepts in [obra/superpowers](https://github.com/obra/superpowers) and selected minimal-change ideas from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail). It is not affiliated with or endorsed by either project. See [references/influences.md](references/influences.md).
