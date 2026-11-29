# TDD and Proportional Testing

Testing should provide evidence appropriate to behavior and risk, not ceremony.

## Prefer test-first when useful
For a reproducible bug or non-trivial behavior with a clear test surface:
1. Write a focused test expressing expected observable behavior.
2. Run it and confirm it fails for the expected reason.
3. Implement the minimum change.
4. Run it again and confirm it passes.
5. Run relevant regression tests.

## When strict TDD is not proportionate
For trivial text/config changes, generated artifacts, exploratory spikes, or behavior that cannot reasonably be expressed in an automated test, use an appropriate alternative check. Explain material limitations.

## Test quality
- Test behavior and contracts, not private implementation details.
- Cover meaningful boundaries, error paths, and regressions according to risk.
- Reuse existing test frameworks and conventions.
- Do not create redundant tests or pursue coverage numbers without user value.
- Do not weaken tests merely to make a migration pass; understand the contract they protect.

Security, data integrity, money, concurrency, persistence, and public contracts deserve deeper verification than cosmetic or local changes.
