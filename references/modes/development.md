# Mode: Development

## Trigger

Use for ordinary, bounded coding work: features, bug fixes, behavior changes, local refactoring, tests, and configuration changes. This is the default mode when no stronger intent is expressed.

## Objective

Deliver the requested change without introducing unnecessary complexity or violating existing architecture.

## Scope and permissions

- Inspect the relevant code paths, callers, tests, conventions, and dependencies.
- Expand inspection only when the task's impact or evidence warrants it.
- Modify only the requested scope and necessary supporting files.
- Do not run a full-repository governance scan by default.
- Do not migrate unrelated implementations or delete unrelated legacy code.
- If broader architecture issues are discovered, record or briefly report them; do not silently expand scope.

## Workflow

1. Understand the request and inspect the affected code.
2. Identify the smallest complete change surface, including callers and tests.
3. Clarify only material ambiguity not already resolved by the request or repository.
4. Reuse existing ownership, contracts, components, and patterns where appropriate.
5. Implement a coherent, localized change.
6. Test proportionately; use test-first for behavior when it adds confidence.
7. Review the diff for correctness, architecture boundary violations, unnecessary defense, and scope creep.
8. Report actual verification and remaining risks.

## Load on demand

- Planning: [requirement discovery and planning](../workflows/requirement-discovery-and-planning.md)
- Testing: [TDD and testing](../workflows/tdd-and-testing.md)
- Debugging: [systematic debugging](../workflows/systematic-debugging.md)
- Verification/review: [verification and review](../workflows/verification-and-review.md)
- Relevant principles from [the shared index](../principles/README.md)

## Escalation

A local finding is not permission for global cleanup. Suggest Governance only when the user requests system-wide convergence or when evidence shows the current task cannot be safely completed without a broader architectural decision. Explain the evidence and ask for authorization before expanding scope.
