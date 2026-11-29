# Architecture Guidelines

This is the normative architecture layer for the anti-overengineering skill. The complete bilingual documents are preserved in docs/.

## Core philosophy

**Architecture as constraints, freedom within boundaries.**

Architecture constrains system boundaries; implementation remains free inside those boundaries. Do not mistake architectural discipline for mandatory complexity.

## Six core principles

1. **Single Responsibility:** each module has a cohesive business or technical responsibility. Do not mechanically split tightly related simple logic.
2. **Low Coupling:** minimize unnecessary dependencies, circular references, hidden shared state, and unauthorized access to module internals.
3. **Explicit Contract:** define cross-module inputs, outputs, errors, and behavior. Preserve compatibility unless change is required and authorized.
4. **Minimal Abstraction:** add interfaces, factories, registries, wrappers, inheritance, or layers only for a demonstrated need or concrete benefit.
5. **Consistent Convention:** follow repository architecture, naming, layout, error handling, logging, configuration, and testing conventions.
6. **Incremental Change:** prefer the smallest complete change; avoid unrelated global refactoring and update affected callers and tests.

## Scope

Applies to code an agent creates, modifies, refactors, or maintains: features, bug fixes, tests, configuration, and related artifacts. Existing project architecture and conventions take precedence over imposing a new style. Scale analysis and verification to task impact. PoCs and temporary scripts may be lighter, but production code needs appropriate quality checks. Security-sensitive, data-critical, and high-reliability areas require stronger controls.

## Architecture and implementation

- Keep module boundaries and dependencies explicit.
- Separate business logic from infrastructure where it provides meaningful clarity.
- Use public interfaces, contracts, or suitable events for cross-module collaboration.
- Avoid unnecessary bidirectional and circular dependencies.
- Prefer existing project abstractions and tools.
- Allow local implementation freedom when external behavior and architectural boundaries remain intact.
- Prefer direct implementation when there is one implementation and no real extension requirement.
- Do not introduce a design pattern merely to demonstrate knowledge of it.

## Anti-overengineering

Reject complexity that has no practical value: interfaces or factories for a single implementation without a real seam; splitting simple cohesive logic into many modules; event buses or middleware added only to claim lower coupling; speculative plugin systems, registries, configuration, or compatibility paths; unrelated refactoring of stable code; generic defensive frameworks without a demonstrated risk.

Do not optimize for line count at the expense of clarity. Do not deduplicate code whose responsibilities or reasons to change differ.

## Exceptions and priority

Exceptions are reasonable for performance, framework constraints, legacy migration, simple cohesive logic, security/compliance, or explicitly temporary prototypes. Keep exceptions scoped and explain material risks.

Priority:
1. Security, privacy, compliance, and data integrity.
2. Explicit user requirements and functional correctness.
3. Stability, reliability, and compatibility.
4. Architectural integrity.
5. Simplicity, readability, maintainability, and delivery efficiency.
6. Hypothetical future extensibility.

See the full Chinese guideline and full English guideline in docs/.
