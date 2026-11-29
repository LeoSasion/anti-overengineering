# Duplicate Detection

Find duplicated semantics and competing ownership, not merely similar text.

## Candidate signals
- the same business rule is independently implemented in multiple locations;
- multiple sources can independently change the same configuration or definition;
- parallel state owners or writers exist for one conceptual state;
- multiple services/functions claim the same responsibility;
- repeated transformations or validation have divergent behavior;
- wrappers and compatibility paths no longer have real consumers.

## Required analysis
For each candidate:
1. Compare domain meaning, inputs, outputs, invariants, side effects, errors, and lifecycle.
2. Find direct/indirect callers, external consumers, tests, jobs, scripts, and data flows.
3. Determine whether differences are intentional (domain-specific policy, bounded context, security boundary, independent lifecycle) or accidental.
4. Estimate drift risk, change propagation, maintenance cost, migration effort, and confidence.
5. Recommend consolidate, keep separate, or investigate further—with evidence.

Text similarity, matching names, or duplicated syntax alone is not enough to merge responsibilities.
