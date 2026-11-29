# Decision Guide: The Simplest Correct Solution

Use this guide when considering additional code, checks, abstractions, dependencies, or process.

## Necessity ladder

Stop at the first option that fully solves the requirement without violating project boundaries:

1. Does the requested behavior need to exist? Do not add unrequested features or speculative flexibility.
2. Does the codebase already provide a suitable helper, component, service, pattern, or capability?
3. Does the project's established platform or standard library already solve it?
4. Can an already-installed dependency solve it appropriately?
5. Otherwise, implement the minimum clear solution that fully works.

This is a decision aid, not a command to always choose a native API or the fewest lines. Existing project conventions and architecture matter.

## Defensive programming: protect real boundaries

Keep checks that protect untrusted input and external boundaries; authorization and security invariants; data integrity, persistence, and irreversible operations; public API contracts and unreliable remote dependencies; concurrency and distributed state; meaningful failure recovery; accessibility and explicit product requirements.

Question checks that duplicate guarantees already enforced by a trusted contract, guard impossible states without evidence or recovery value, silently swallow errors, introduce generic retry/timeout/fallback frameworks without demonstrated failure modes, or obscure ownership and normal control flow.

Before removing a check, establish where its guarantee comes from and whether it is stable. When uncertain, prefer a narrow meaningful safeguard over deleting it blindly.

## Reuse without coupling

- Reuse existing capabilities when their responsibility and lifecycle fit.
- Do not force unrelated behavior into a shared helper just to reduce line count.
- Avoid dependency additions for tiny isolated needs when existing platform or project tools suffice.
- Do not reuse an abstraction whose semantics do not match the new use case.

## Smallest complete change

"Smallest" means smallest complete change, not smallest diff:
- trace relevant callers and affected paths;
- update exports, fixtures, tests, configuration, and documentation when behavior requires it;
- preserve validation and error handling when moving or consolidating code;
- fix the root cause rather than masking a symptom;
- exclude unrelated cleanup.

For known temporary shortcuts, document the limitation and the condition that would justify revisiting it. Do not add speculative upgrade hooks or TODOs.
