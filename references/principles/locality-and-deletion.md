# Locality of Change, Incremental Change, and Deletion

## Locality of Change

A change to one business concept should affect the smallest reasonable set of logical locations.

Improve locality through clear ownership, cohesive modules, stable contracts, and authoritative definitions. Do not force unrelated concepts into one module merely to reduce the number of touched files.

When a change unexpectedly spans many modules, determine whether that spread is required by real boundaries or signals duplicated ownership, leaked implementation details, or fragmented business rules.

## Incremental Change

- Prefer small, coherent, independently verifiable migration batches.
- Preserve existing behavior unless the task authorizes a behavior change.
- Keep each batch in a reviewable state.
- Track affected callers, tests, fixtures, exports, schemas, configuration, and documentation.
- Separate unrelated cleanup from the active change.

## Deletion over Accumulation

When a canonical replacement is introduced:
1. Identify and migrate legitimate consumers.
2. Verify behavior and compatibility.
3. Remove the superseded implementation when safe.
4. Remove dead exports, wrappers, configuration, tests, and documentation that only supported the obsolete path.
5. Retain compatibility adapters only for real consumers or explicit contracts, with ownership and removal conditions recorded.

Deletion is not an objective by itself. Do not remove intentional variation, required compatibility, safeguards, or code whose ownership is not understood.
