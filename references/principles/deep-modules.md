# Deep Modules, Contracts, Cohesion, and Coupling

## Deep Modules

Prefer modules that encapsulate meaningful complexity behind small, stable, expressive interfaces.

Evaluate a module by:
- the useful capability it provides;
- the complexity it hides from callers;
- the stability and clarity of its contract;
- whether internal changes remain local.

Avoid shallow modules that merely forward calls, rename parameters, or expose internal implementation without reducing caller complexity. Do not remove a layer merely because it exists: determine whether it hides complexity, enforces a boundary, or isolates change.

## High Cohesion, Low Coupling

- Keep responsibilities and ownership explicit.
- Keep closely related behavior together when it shares domain meaning and reasons to change.
- Keep unrelated responsibilities separate.
- Make dependency direction visible and intentional.
- Avoid circular dependencies, cross-layer reach-through, hidden shared mutable state, and accidental bidirectional collaboration.
- Use contracts for module collaboration; use events only when their asynchronous or decoupled semantics are genuinely needed.

## Explicit Contracts

Contracts include inputs, outputs, errors, invariants, side effects, lifecycle, and compatibility expectations. Document only what callers need to rely on. Keep internal details private.

## Minimal Abstraction

An abstraction is valuable when the complexity it hides exceeds the conceptual and operational cost it introduces. Do not create interfaces, factories, managers, registries, adapters, wrappers, or inheritance solely for symmetry or hypothetical future variation.
