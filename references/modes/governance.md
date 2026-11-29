# Mode: Codebase Governance

## Trigger

Use only when the user explicitly requests system-wide or cross-module architecture governance, such as consolidating implementations, eliminating duplicated business rules, reducing architecture entropy, cleaning legacy paths, enforcing architecture constraints, or executing a broad migration.

A vague request to "improve", "optimize", or "refactor" is not sufficient by itself.

## Objective

Reduce total system complexity while preserving product behavior, data integrity, real compatibility contracts, security, and operational reliability.

## Authorization boundary

Within the user's stated scope, continue independent and safe governance tasks without asking after every batch. Pause for:
- product semantics or business-policy decisions;
- breaking public API or externally relied-on contract changes;
- destructive/irreversible data or schema migration;
- deletion where real consumers or compatibility obligations remain unclear;
- changes without a credible rollback or safe verification path.

Record pending decisions and continue unrelated safe work where possible. Never interpret "continue" as permission for silent data loss or unapproved product changes.

## Lifecycle

### 1. Discovery
Understand repository boundaries, languages/frameworks, entry points, deployment/runtime constraints, tests, production requirements, and existing decisions. Inspect before asking questions already answered by the codebase.

### 2. Mapping
Build maps incrementally and only as needed:
- module and responsibility map;
- dependency direction and cycle map;
- business concept and source-of-truth ownership map;
- state/data ownership and flow map;
- duplicate/canonical implementation candidates;
- conventions and enforceable constraints.

Do not create maps for their own sake. Record scope, evidence, date/commit, and confidence.

### 3. Prioritization
Create a governance backlog. Rank findings by user/business impact, correctness/security risk, blast radius, complexity removed, migration cost, confidence, and reversibility. Prefer high-value, bounded improvements. Do not treat every duplication or inconsistency as a defect.

### 4. Design
For each selected item:
- establish semantics and current callers;
- identify invariants and behavior baseline;
- compare viable migration options;
- choose the lowest total system complexity, not merely fewest lines;
- define compatibility and rollback strategy;
- identify required tests and automated enforcement.

### 5. Canonicalization and migration
- Establish the canonical owner and contract.
- Add/adjust behavior tests before changing consumers when practical.
- Migrate callers in coherent batches.
- Verify each batch and keep the repository in a recoverable state.
- Preserve intentional domain differences and genuine compatibility adapters.
- Delete obsolete implementations only after confirming there are no required consumers or contracts.
- Do not create a new abstraction and stop before migration/deletion closure.

### 6. Enforcement
Convert stable, high-value rules into the lightest useful automated checks: types, lint rules, AST checks, dependency boundary checks, contract tests, or CI. Avoid building a governance framework for rules that are unstable, subjective, or low impact.

### 7. Independent review and verification
Review the resulting architecture and migration evidence. Run relevant tests, type/lint/build checks, contract checks, migration validation, and security/data-integrity checks according to risk. Record unverified areas honestly.

### 8. Progress and next batch
Update governance records and commits after each meaningful batch. Continue with the next independent high-value item until the user's scope/budget is reached, decisions block progress, or remaining work no longer justifies its cost and risk.

## Completion / stop conditions

Stop when:
- high-value items in the authorized scope are resolved;
- remaining items have lower expected value than cost/risk;
- required product/architecture decisions are pending;
- safe verification or rollback cannot be established;
- the user-defined budget or scope is reached.

Report completed work, remaining backlog, decisions needed, verification, and risks. Governance should converge; it must not become endless refactoring.
