# Verification and Review

## Select checks by change and risk
Choose relevant checks from focused unit/regression tests, integration or contract tests, type checking, lint/static analysis, dependency checks, builds, migration validation, rollback rehearsal, compatibility checks, and targeted manual verification where automation is unsuitable.

Do not run every possible check for every edit. Do not report unexecuted checks as passed.

## Review dimensions
Review the final diff and affected behavior for requirement/contract compliance, correctness, meaningful edge cases, security, privacy, accessibility, data integrity, callers, compatibility, regressions, module ownership, dependency direction, locality of change, unnecessary abstractions, defensive branches, dependencies, and scope expansion.

For substantial/high-risk work, use an independent reviewer when available and beneficial. For small changes, self-review plus proportionate checks is enough.

## Completion report
State mode and scope, what changed or was found, checks actually run and results, what was not verified, and material remaining risks or decisions.
