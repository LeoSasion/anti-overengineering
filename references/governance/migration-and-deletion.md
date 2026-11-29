# Migration and Deletion

## Before migration
Establish current behavior, data invariants, callers, external contracts, deployment order, rollback options, and test coverage. For schema/data migrations, plan backup, compatibility windows, idempotency, and recovery before execution.

## Migration sequence
1. Define canonical contract and behavior baseline.
2. Add/adapt tests for required behavior.
3. Introduce the canonical path without silently changing semantics.
4. Migrate callers in coherent batches.
5. Verify each batch and inspect remaining references.
6. Handle compatibility adapters only for real consumers; document owner and removal condition.
7. Remove obsolete implementations, dead exports, stale configuration, and tests/docs that only supported retired paths.
8. Run relevant regression and compatibility checks.
9. Record what was removed, retained, and why.

## Safety gates
Pause for user/owner confirmation before destructive or irreversible data changes, breaking externally relied-on contracts, changing product semantics, or deleting code with unclear consumers. A broad search result alone does not prove no dynamic or external consumer exists.

Do not leave old and new implementations in indefinite parallel operation without a concrete compatibility reason and explicit retirement condition.
