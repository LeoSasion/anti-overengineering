<p align="center">
  <img src="assets/anti-overengineering-cover.svg" alt="anti-overengineering — 约束边界，自由实现：六层工程指导矩阵" width="100%">
</p>

# anti-overengineering

**Pragmatic AI Engineering — shared principles, context-aware workflows.**

让 AI 在清晰的架构边界内自由实现：减少无意义复杂度，不减少必要工程质量。

## 为什么需要它？

AI 编程有几个不同的特点：

- **上下文有限：** AI 不一定能完整理解整个项目。
- **局部优化倾向：** AI 很容易只解决当前问题，而忽略全局架构。
- **修改具有不确定性：** 修改 A 模块时，可能意外影响 B 模块。
- **容易产生重复实现：** 不知道已有能力时，AI 倾向于重新造轮子。

因此，高内聚、低耦合能显著降低 AI 的认知负担和修改风险。anti-overengineering 将这些原则转化为可路由、按需加载的工程工作流。

## 两种核心目标

- **Development — Prevent new complexity:** 日常开发中遵循架构边界、最小必要实现和渐进式修改，不自动启动全库治理。
- **Governance — Remove existing complexity:** 在明确授权后，识别架构熵、统一权威实现、迁移调用方、删除过时实现并建立防回归约束。
- **Architecture Audit — Read only:** 按范围检查架构并提供证据与建议，不修改代码。
- **Debugging — Reusable workflow:** 在开发或治理过程中按需调用，先找根因，再验证修复。

## 共享工程原则

Single Source of Truth · Canonical Implementation · Deep Modules · High Cohesion / Low Coupling · Explicit Contracts · Locality of Change · Minimal Abstraction · Deletion over Accumulation · Enforceable Architecture · Incremental Change.

**模式共享原则，但不共享越权行为。** 日常开发不会自动变成全库扫描；审计只读；治理按批次推进，并在破坏性迁移或产品决策前暂停确认。

## What it does

- Prevents speculative abstractions, unnecessary defensive code, needless dependencies, and oversized workflows.
- Uses requirement discovery, planning, TDD, debugging, review, and verification only when proportionate.
- Supports codebase mapping, semantic duplicate detection, canonicalization, migration/deletion, and lightweight architecture enforcement when Governance is explicitly selected.
- Preserves security, data integrity, accessibility, compatibility contracts, and user requirements.

## Repository layout

The executable Skill and its references are the single source of truth; there is no parallel documentation copy to drift.

- `SKILL.md` — single entry point, intent router, mode permissions, and selective reference index.
- `references/principles/` — shared principles and detailed rationale.
- `references/modes/` — Development, read-only Architecture Audit, and Governance.
- `references/workflows/` — planning, testing, debugging, verification, and optional collaboration.
- `references/governance/` — mapping, duplicate detection, canonicalization, migration, enforcement, and progress tracking.
- `references/templates/` — optional governance artifacts.
- `references/validation/` — routing and permission-boundary test scenarios.

## Design principle

> Minimize unnecessary complexity, not necessary engineering.
>
> The goal is not the fewest lines of code. It is the least complexity that remains correct, complete, secure, and maintainable.

## Installation

This repository is an Agent Skill. For compatible agents, install or copy `SKILL.md` and its referenced `references/` files into the agent's supported skill directory. Follow the installation mechanism documented by your agent platform.

The Skill instructions are written in English for broad agent compatibility. Shared principles and workflows are organized under `references/`.

## Influences

This is an original synthesis informed by workflow concepts in [obra/superpowers](https://github.com/obra/superpowers) and selected minimal-change ideas from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail). It is not affiliated with or endorsed by either project. See [references/influences.md](references/influences.md).
