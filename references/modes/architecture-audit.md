# Mode: Architecture Audit (Read-Only)

## Trigger

Use when the user asks to inspect, assess, map, review, or report on architecture, technical debt, duplication, dependencies, state ownership, or architectural compliance without asking for implementation.

## Objective

Produce an evidence-backed view of the requested scope and prioritized recommendations without changing the repository.

## Read-only boundary

Do not edit, create, delete, migrate, reformat, install dependencies, alter configuration, run mutating generators, or commit changes. Read-only commands and non-mutating tests/analysis are allowed when safe. If a requested inspection tool may modify files, do not run it without permission.

## Workflow

1. Confirm the requested audit scope; do not assume the entire repository if a subsystem is specified.
2. Inspect repository structure, entry points, dependency manifests, module boundaries, relevant tests, and existing architecture documentation.
3. Expand inspection based on evidence. Build only maps that help answer the audit question.
4. Identify findings with concrete file/symbol references and explain why each matters.
5. Distinguish confirmed defects from risks, hypotheses, and intentional trade-offs.
6. Prioritize by impact, likelihood, blast radius, remediation cost, and confidence.
7. Recommend safe next steps, but do not execute them.

## Deliverables

Use the smallest useful set:
- scope and inspection limits;
- relevant architecture/dependency/ownership maps;
- findings with evidence and confidence;
- duplicate/canonicalization candidates, including semantic differences and callers;
- prioritized recommendations and estimated risk;
- decisions requiring product or owner input.

Do not manufacture a complete architecture atlas when the requested audit is narrow. Do not label textual similarity as duplicate business semantics.

## Transition

If the user subsequently authorizes remediation, switch explicitly to Governance for cross-module/systemic work or Development for bounded local fixes. Preserve the audit findings as input; do not repeat discovery unnecessarily.
