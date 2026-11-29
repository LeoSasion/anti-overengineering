# Evidence-Based Defensive Programming

Defensive programming should protect a real trust boundary, contract, or credible failure mode—not the agent's generalized fear of hypothetical states.

## Preserve

- validation of untrusted input and external boundaries;
- authorization, authentication, and security invariants;
- data integrity and protection against loss or corruption;
- public contract validation and unreliable external dependencies;
- concurrency and distributed-system invariants;
- recovery behavior that is required by the product;
- accessibility and explicit user requirements.

## Challenge

- repeated validation of values already guaranteed by a trusted contract;
- catch-all exception handling that hides failures;
- speculative fallback, retry, timeout, cache, or compatibility frameworks;
- null checks for states proven impossible at the relevant boundary;
- defensive branches with no meaningful recovery or diagnostic value.

Before removing a check, identify who guarantees the invariant and whether that guarantee is stable. If the guarantee is not real, strengthen the boundary rather than deleting validation. Prefer narrow, meaningful checks over broad generic frameworks.
