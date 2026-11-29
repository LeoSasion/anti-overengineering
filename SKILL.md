---
name: anti-overengineering
description: >
  Context-aware engineering skill for coding agents. Prevent unnecessary
  complexity during development and govern existing architectural entropy
  when explicitly requested. Routes between Development, read-only Architecture
  Audit, active Governance, and reusable Debugging workflows. Use for coding,
  architecture assessment, system-wide refactoring, or codebase cleanup.
  Chinese triggers include: 反过度设计、避免过度工程、少写不必要的代码、
  架构治理、全库重构、统一实现、消除重复逻辑、架构审计、依赖分析、
  模块边界、代码收敛、清理技术债。
---

# anti-overengineering

**Shared engineering principles. Context-aware workflows. Explicit routing. Selective loading.**

Build the simplest correct solution that preserves system integrity. During ordinary development, prevent new complexity. During explicit governance, identify and safely remove existing complexity.

## 1. Routing comes first

Classify the user's intent before loading a workflow. Use the most specific explicit request. Do not infer repository-wide authority from a local symptom or vague word such as "improve".

| User intent / trigger | Mode | Required reference |
|---|---|---|
| Implement a feature, change behavior, fix a local issue, or refactor a bounded area; "新增功能", "修复 Bug", "局部重构", "优化这个模块" | **Development** (default) | `references/modes/development.md` |
| Inspect, assess, map, or report architecture without changing code; "架构审计", "分析模块依赖", "只检查不修改", "找出技术债" | **Architecture Audit** | `references/modes/architecture-audit.md` |
| Explicitly clean up, consolidate, migrate, or govern architecture across the codebase or multiple modules; "全面治理", "统一业务实现", "消除重复实现", "架构收敛", "清理历史遗留" | **Governance** | `references/modes/governance.md` |
| Diagnose a bug, failed test, build, performance regression, or unexpected behavior; "排查问题", "定位根因", "测试失败" | **Debugging workflow** (embedded in current mode or standalone) | `references/workflows/systematic-debugging.md` |

### Routing priority

1. Follow an explicit user-selected mode and its stated read/write boundary.
2. Explicit system-wide governance intent selects Governance.
3. Explicit read-only architecture assessment selects Architecture Audit.
4. A failure or unexpected behavior invokes Debugging within the active mode.
5. All other coding tasks use Development.

If a request combines audit and implementation, respect the requested sequence. Audit first and wait if the user asked for findings before changes; otherwise proceed within the explicit authorization. Ask one focused question only if the scope or permission boundary materially changes the action.

### Trigger safeguards

- Finding duplication during Development does **not** automatically trigger Governance.
- Finding architectural debt during Development does **not** authorize unrelated cleanup.
- "Optimize", "improve", or "refactor" alone does not mean whole-repository governance.
- Audit is read-only: do not edit, migrate, delete, or enforce.
- Governance permits scoped system-wide work, not unlimited or irreversible change.
- A clear specification or explicit user instruction is sufficient; do not impose redundant approval gates.

## 2. Mode isolation

Modes share principles but not permissions or default behaviors.

| Behavior | Development | Audit | Governance |
|---|---|---|---|
| Inspect relevant code | Required | Required | Required |
| Whole-repo scan | Only if warranted | Allowed / scoped to audit | Expected, phased |
| Modify code | Within task scope | **Forbidden** | Authorized governance scope |
| Create architecture maps | Only if useful | Core deliverable | Core working artifact |
| Migrate callers | Local task only | Report only | Required when replacing implementation |
| Delete obsolete implementations | Only if task requires and safe | **Forbidden** | After migration and verification |
| Add CI / architecture enforcement | Only if directly needed | Recommend only | When rule is stable and valuable |
| Continue across governance batches | No | No | Yes, within authorized scope |

Do not let Governance's scanning, migration, deletion, or continuous-loop behavior leak into Development. Do not let Audit mutate the repository.

## 3. Shared principles

中文用户可直接使用「防止过度设计」「减少不必要代码」「架构治理」「全库审计」「统一实现」「清理重复逻辑」等自然语言描述任务，无需记住英文模式名称。按实际意图路由，不做关键词机械匹配：例如「优化这个函数」仍是 Development；「全面统一项目里的订单计算逻辑」才是 Governance；「检查订单计算逻辑是否重复，不要修改」是 Architecture Audit。

All modes follow the same principles. Load `references/principles/README.md` for the index and only the detailed principle files relevant to the task.

- Single Responsibility; High Cohesion, Low Coupling; Explicit Contracts.
- Single Source of Truth (SSOT) and Canonical Implementation.
- Deep Modules and Locality of Change.
- Minimal Abstraction and Consistent Conventions.
- Incremental Change and Deletion over Accumulation.
- Enforceable Architecture where stable rules justify automation.
- Evidence-based defensive programming.
- Security, correctness, data integrity, compatibility, and user intent take precedence over cosmetic simplicity.

## 4. Workflow index

Load the selected mode first. Then load only the supporting references that mode points to.

| Need | Reference |
|---|---|
| Architecture principles and exceptions | `references/principles/README.md` |
| SSOT, ownership, canonical implementations | `references/principles/ssot-and-canonicalization.md` |
| Deep modules, contracts, cohesion and coupling | `references/principles/deep-modules.md` |
| Locality, deletion, minimal abstraction | `references/principles/locality-and-deletion.md` |
| Defensive programming and risk boundaries | `references/principles/defensive-programming.md` |
| Requirement discovery and right-sized plans | `references/workflows/requirement-discovery-and-planning.md` |
| TDD and proportional tests | `references/workflows/tdd-and-testing.md` |
| Debugging and root-cause analysis | `references/workflows/systematic-debugging.md` |
| Verification and review | `references/workflows/verification-and-review.md` |
| Optional subagent collaboration | `references/workflows/agent-collaboration.md` |
| Governance maps, canonicalization, migration, enforcement | `references/governance/README.md` |

## 5. Process proportionality

Use the lightest process that provides adequate confidence.

- Trivial local work: inspect, change, proportionate check, report. No formal plan.
- Small behavior change: inspect callers, test the changed behavior, verify.
- Multi-module or consequential work: clarify material ambiguity, plan, implement in increments, test and review.
- High-risk work: deepen impact, security, compatibility, rollback, and data-integrity analysis.
- Explicit governance: use the Governance lifecycle and persistent progress artifacts.

Do not force brainstorming, design approval, written plans, TDD ceremony, independent reviewers, or subagents on every task. User direction and task risk determine the appropriate process.

## 6. Governance safety boundaries

Governance may continue through independent, safe tasks without asking after every batch. Stop and request a decision before:
- changing product semantics or business policy;
- breaking public APIs or externally relied-on contracts;
- destructive or irreversible data/schema migrations;
- removing a compatibility path with a real consumer or unclear support obligation;
- changes whose risk, ownership, or rollback cannot be established.

Record unresolved decisions and continue unrelated safe work when possible. Stop when high-value work is exhausted, remaining benefit does not justify cost/risk, required decisions are pending, or the user's budget/scope is reached.

## 7. Completion contract

Report:
- mode selected and scope;
- changes or findings;
- important design decisions and why complexity was added or removed;
- checks actually executed and their results;
- unverified areas, risks, and pending decisions.

Never claim unrun checks passed. Keep the report concise and evidence-based.

## 8. Detailed references

The mode and principle files are authoritative for their respective procedures. Do not load every reference by default. If a referenced file is unavailable, state that limitation and follow the closest applicable rules in this file rather than inventing missing instructions.
