# Single Source of Truth and Canonical Implementation

## Single Source of Truth

Each business rule, authoritative definition, configuration item, state concept, and design convention should have one clearly identified authority and owner.

- Make ownership explicit: which module or service defines and changes the concept?
- Consumers should use the authority through an appropriate contract rather than maintain independent copies of the rule.
- Derived data, caches, replicas, projections, and read models are valid when their derivation, freshness, and synchronization rules are explicit.
- Do not confuse one authoritative source with one physical copy of every datum.
- Avoid multiple independently editable configuration values or duplicated business policies that can drift.

## Canonical Implementation

Equivalent responsibilities should converge on one standard implementation when their semantics are genuinely the same.

Before consolidating:
1. Identify candidate implementations and compare behavior, edge cases, side effects, error semantics, and domain meaning.
2. Find real callers, indirect references, external consumers, tests, fixtures, jobs, scripts, and compatibility contracts.
3. Determine whether differences are accidental duplication or intentional domain variation.
4. Define the canonical owner and its public contract.
5. Establish a behavior baseline and focused tests.
6. Migrate callers in coherent batches.
7. Verify compatibility and behavior after each batch.
8. Remove superseded implementations only when no valid consumer or contract depends on them.
9. Record intentional exceptions and the reason they remain.

Never consolidate based only on similar names or textual similarity. Never leave a new implementation and its obsolete predecessor indefinitely in parallel without a documented reason.
