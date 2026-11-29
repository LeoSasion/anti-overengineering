# Systematic Debugging and Verification

## Debug from evidence

When a bug, test failure, or unexpected result occurs:

1. Read the full error, logs, and stack trace.
2. Reproduce or isolate the behavior when practical.
3. Inspect recent changes, configuration, environment, and working examples.
4. Trace relevant data and control flow across component boundaries.
5. State a specific hypothesis and the evidence supporting it.
6. Test one minimal hypothesis at a time.
7. Fix the root cause, not merely the visible symptom.
8. Add a regression test or focused self-check when practical.
9. Verify the fix and adjacent behavior.

Do not stack speculative fixes. If repeated attempts expose systemic coupling or a flawed design, stop patching and explain the evidence before proposing a scoped architectural change.

## Verification before completion

Choose checks based on changed behavior and risk: unit/focused tests, integration tests for changed boundaries, type checks, lint/static analysis, builds, manual checks where automation is unsuitable, and compatibility/migration/security/rollback checks for high-impact changes.

Report exact commands and outcomes when useful. Clearly label failures, skipped checks, and unavailable tooling. A successful build alone does not prove behavior is correct; a test you did not run cannot be reported as passing.

## Completion report

- Changed: behavior and files/modules affected.
- Verified: checks actually executed and results.
- Not verified: relevant checks not run or unavailable.
- Risks: remaining uncertainty that could affect users or data.
