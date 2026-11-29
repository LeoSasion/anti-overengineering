# Architecture Mapping

Use during explicitly authorized Governance or a scoped Architecture Audit.

Inspect repository structure, languages/frameworks, entry points, manifests, build/deploy configuration, existing docs, tests, and recent architectural decisions. Expand based on evidence rather than exhaustively reading every file.

Map only useful dimensions:
- **Module map:** purpose, owner, public interface, internal responsibilities.
- **Dependency map:** direction, runtime/build dependencies, cycles, cross-layer reach-through.
- **Domain/source map:** business concepts, authoritative rules/definitions, duplicated policy candidates.
- **State/data map:** owner, writers/readers, persistence, caches/replicas, synchronization and lifecycle.
- **Implementation map:** semantically equivalent implementations, callers, side effects, errors, compatibility consumers.
- **Convention/enforcement map:** stable rules, existing lint/type/AST/CI checks, known deviations.

For each entry record scope, source paths/symbols, evidence, confidence, and last verified commit/date. Label inferred relationships as hypotheses. A map is not complete merely because every directory is listed.

Avoid maps that do not inform a decision. A focused subsystem map is better than a speculative whole-repository atlas.
