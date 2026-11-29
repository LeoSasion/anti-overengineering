# anti-overengineering

**Pragmatic AI Engineering — stop overthinking, stop overengineering, build what is needed.**

A reusable Agent Skill for producing the simplest correct, complete, and maintainable solution without sacrificing architecture, security, or reliability.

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
