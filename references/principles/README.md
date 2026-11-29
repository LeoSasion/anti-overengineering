# Shared Principles Index

All modes inherit these principles. This index routes to details; it does not require loading every file for every task.

## Principles

| Principle | Meaning | Detailed reference |
|---|---|---|
| Single Source of Truth | One authoritative owner for each business rule, definition, configuration, and state concept | [SSOT and Canonicalization](ssot-and-canonicalization.md) |
| Canonical Implementation | One standard implementation per equivalent responsibility; migrate callers before removing obsolete paths | [SSOT and Canonicalization](ssot-and-canonicalization.md) |
| Deep Modules | Encapsulate meaningful complexity behind small, stable, expressive interfaces | [Deep Modules](deep-modules.md) |
| High Cohesion, Low Coupling | Clear responsibilities, ownership, dependency direction, and explicit contracts | [Deep Modules](deep-modules.md) |
| Locality of Change | A change to one concept should touch the smallest reasonable set of logical locations | [Locality and Deletion](locality-and-deletion.md) |
| Minimal Abstraction | Add layers only when they remove more complexity than they introduce | [Deep Modules](deep-modules.md) |
| Deletion over Accumulation | Complete migration and safely remove superseded implementations | [Locality and Deletion](locality-and-deletion.md) |
| Enforceable Architecture | Encode stable, valuable rules in lightweight automated checks | [Enforceable Architecture](../governance/enforcement.md) |
| Incremental Change | Keep changes scoped, complete, testable, and reversible where possible | [Locality and Deletion](locality-and-deletion.md) |
| Evidence-based Defense | Protect real trust boundaries and failure modes; avoid speculative defensive frameworks | [Defensive Programming](defensive-programming.md) |

## Universal priority

1. Security, privacy, compliance, and data integrity.
2. Explicit user requirements and functional correctness.
3. Stability, reliability, and real compatibility contracts.
4. Architectural integrity and clear ownership.
5. Simplicity, readability, maintainability, and delivery efficiency.
6. Hypothetical future extensibility.

Similarity in names or syntax does not prove semantic duplication. Reuse and canonicalization must preserve domain meaning and ownership.
