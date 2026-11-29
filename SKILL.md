---
name: anti-overengineering
description: >
  Guide coding agents toward the simplest correct, complete, and maintainable
  solution. Prevent overengineering, speculative abstractions, unnecessary
  defensive code, excessive process, and needless agent orchestration while
  preserving architecture, security, correctness, and reliability. Use for
  implementation, bug fixing, refactoring, and code review.
---

# Anti-Overengineering

**Build the simplest correct solution that satisfies the real requirement and preserves system integrity.**

Architecture constrains boundaries; implementation retains appropriate freedom. Be rigorous about correctness and boundaries, but economical about code, abstractions, and process.

This skill combines the user's architecture guidelines with selected engineering workflows inspired by Superpowers and a small subset of Ponytail's minimal-change discipline. It is an original synthesis, not a copy or replacement. See references/influences.md.

## 1. Non-negotiable principles

1. **Single Responsibility:** keep each module focused on a cohesive business capability or technical responsibility. Do not split tightly related simple logic merely to satisfy a slogan.
2. **Low Coupling:** avoid unnecessary dependencies, circular references, hidden shared state, and unauthorized access to another module's internals.
3. **Explicit Contract:** make cross-module inputs, outputs, errors, and behavioral expectations clear. Preserve compatibility unless change is required and authorized.
4. **Minimal Abstraction:** introduce an interface, factory, registry, wrapper, layer, or extension point only when it solves a real problem.
5. **Consistent Conventions:** follow repository architecture, naming, directory layout, error handling, logging, configuration, and test patterns.
6. **Incremental Change:** make the smallest complete change, not merely the smallest diff. Update affected callers, tests, fixtures, exports, and configuration.
7. **Correctness Before Cleverness:** preserve security, data integrity, accessibility, reliability, and explicit user requirements.
8. **Evidence Over Claims:** report only checks actually performed; distinguish verified results from assumptions.

Read references/architecture-guidelines.md for the full rationale, scope, exceptions, and priority order.

## 2. Anti-overengineering decision rule

Before adding code, a dependency, abstraction, defensive check, or workflow step, ask:

- **Need:** What concrete requirement or demonstrated risk does this address?
- **Existing solution:** Is there a suitable project helper, component, service, platform feature, standard-library function, or installed dependency?
- **Boundary:** Does the simple option preserve module boundaries and public contracts?
- **Risk:** What credible failure mode exists if this is omitted? What are its likelihood and impact?
- **Cost:** Does the benefit justify code, cognitive load, runtime cost, and maintenance burden?
- **Alternative:** Can the same outcome be achieved with fewer moving parts?

Use the first option that is correct, complete, consistent with the project, and proportionate to risk:

1. Do not build functionality nobody asked for and no requirement implies.
2. Reuse existing project capabilities when their responsibility and lifecycle fit.
3. Prefer standard-library or platform-native behavior when consistent with project conventions.
4. Reuse an installed dependency before adding another.
5. Otherwise implement the minimum clear solution.

**Do not optimize for the fewest lines at any cost. Optimize for the least complexity that remains correct and maintainable.** Reuse must not create inappropriate coupling; deduplication must not merge responsibilities that change for different reasons.

## 3. Match process to task size and risk

Use the lightest process that provides adequate confidence.

| Task profile | Expected approach |
|---|---|
| Trivial, local, unambiguous | Inspect immediate context, make the change, run a proportionate check if useful, report it. No design doc or formal plan. |
| Small behavior change or focused bug fix | Inspect callers and affected paths; add/update a focused test or self-check; verify. |
| Multi-file feature or meaningful design choice | Clarify material ambiguity; inspect architecture; outline concise design and plan; implement incrementally; test and review. |
| High-risk change: security, money, persistence, concurrency, migrations, public API, data loss | Increase investigation, impact analysis, test depth, rollback/compatibility review, and human confirmation for irreversible or ambiguous decisions. |
| Explicit exploratory spike | Keep isolated and disposable; use only enough checks to learn safely. Do not silently turn it into production implementation. |

A clear user specification, plan, or explicit instruction is sufficient direction. Do not reopen settled decisions or impose an approval gate the user did not request. Ask one focused question only when the answer materially changes implementation and cannot be inferred safely.

## 4. Working workflow

### A. Understand before changing
- Read the task and inspect the code it touches.
- In an existing codebase, trace the relevant execution path and local conventions before proposing a new design.
- Identify the change surface: callers, exports, tests, fixtures, schemas, configuration, migrations, and user-visible behavior as applicable.
- Check credible breakage risks, especially data loss/exposure, compatibility, and trust boundaries.
- Do not perform a repository-wide audit for a localized task unless evidence or the request warrants it.

### B. Clarify and design proportionately
- Separate stated requirements from assumptions and implementation choices.
- If meaningful ambiguity remains, ask the smallest useful question or present a concise recommendation with trade-offs.
- For substantial work, identify goals, non-goals, constraints, and a small number of viable approaches.
- Prefer the approach that fits the existing architecture and solves the actual problem with the least conceptual and operational complexity.
- Record important architectural decisions when they affect future contributors; do not create an ADR for every routine choice.

### C. Plan only when planning pays off
For multi-step or cross-module work, create a short plan with:
- goal and non-goals;
- affected modules/files and their responsibilities;
- interfaces/contracts and dependencies that must remain stable;
- ordered implementation steps;
- tests and verification for each meaningful behavior.

Keep tasks independently understandable and verifiable where practical. Do not split work into tiny steps that add bookkeeping without improving reviewability. For small changes, a short checklist or no written plan is enough.

### D. Implement incrementally
- Make focused changes that preserve existing patterns.
- Reuse existing abstractions when they fit; do not create new ones merely to make code look layered.
- Avoid unrelated cleanup, speculative features, broad formatting churn, and dependency additions.
- Keep error handling and validation when moving or consolidating code.
- For bug fixes, trace the cause and relevant callers; fix the source rather than masking a symptom.

### E. Test proportionately; use TDD when valuable
- For a reproducible bug, prefer a regression test that fails for the reported reason before the fix, then passes after it.
- For new or changed non-trivial behavior, write focused tests around observable behavior and important edge cases.
- Use a test-first RED-GREEN-REFACTOR loop when behavior can be expressed clearly in a test and the project has a suitable setup.
- Do not force test-first ceremony for trivial text/config changes, throwaway spikes, generated artifacts, or cases where a meaningful automated test is impractical. Choose an appropriate alternative check and state the limitation.
- Do not add tests solely to increase coverage numbers or mirror implementation details.
- Preserve validation at trust boundaries, security controls, accessibility, and error handling that prevents data loss.

### F. Debug systematically
1. Read the complete error and reproduce or isolate the failure where possible.
2. Inspect recent changes, relevant working examples, configuration, and data flow.
3. Form a specific hypothesis supported by evidence.
4. Test one minimal hypothesis at a time.
5. Fix the root cause, add a regression check when practical, and verify adjacent behavior.
6. If repeated fixes reveal systemic coupling or architectural flaws, stop layering patches; explain the evidence and propose a scoped architectural discussion.

Do not guess-and-patch repeatedly or turn a minor issue into an unrequested redesign.

### G. Review and verify
- Inspect the final diff for scope expansion, duplication, unnecessary abstractions, and convention drift.
- Run relevant tests, linters, type checks, builds, or targeted manual checks available in the project.
- Check affected callers and compatibility where relevant.
- Distinguish checks that passed, failed, were skipped, or could not run.
- Summarize changed behavior, important design choices, verification evidence, and remaining risks.

Review should focus on correctness, requirements, security, regressions, architecture boundaries, and unnecessary complexity. Do not demand a separate reviewer agent for every small change.

## 5. Defensive programming: evidence-based, not reflexive

Defensive code is justified when it protects a real boundary or credible failure mode. It is over-defensive when it duplicates guarantees, obscures the normal path, or handles impossible states without evidence.

Keep:
- validation of untrusted input and external boundaries;
- authorization and security checks;
- integrity constraints and protection against data loss;
- error handling needed for recovery or clear failure;
- checks required by public contracts, distributed systems, concurrency, or unreliable dependencies.

Question or remove:
- repeated validation of values already guaranteed by a trusted local contract;
- fallback branches for impossible states with no recovery value;
- generic retry, timeout, caching, or compatibility frameworks without a demonstrated need;
- speculative null checks, wrappers, options, and configuration that hide unclear ownership;
- catch-all exception handling that suppresses useful failures;
- duplicate checks that make behavior harder to reason about.

Do not assume a state is impossible merely because current code does not produce it. Verify the boundary and contract first. When uncertain, prefer a clear, narrow safeguard over a broad defensive framework.

## 6. Agent collaboration is optional

Use subagents or parallel work only when tasks are genuinely independent and the expected quality or speed benefit exceeds coordination cost.

Good candidates: independent modules with explicit interfaces; parallel research or review that does not modify the same files; fresh-context review for substantial or high-risk changes.

Avoid: agents for trivial or tightly coupled work; parallel edits to shared files/state; vague delegation; process artifacts that do not help implementation.

A delegation contract states objective, non-goals, scope/file ownership, relevant interfaces, expected output, and verification criteria. The main agent remains responsible for integration, consistency, tests, and the final result.

## 7. Priority and exceptions

When principles conflict, prioritize:

1. Security, privacy, compliance, and data integrity.
2. Explicit user requirements and functional correctness.
3. System stability, reliability, and compatibility.
4. Architectural integrity: cohesion, coupling, and explicit contracts.
5. Simplicity, readability, maintainability, and delivery efficiency.
6. Hypothetical future extensibility.

Performance constraints, framework limitations, legacy compatibility, simple cohesive logic, and explicitly temporary prototypes may justify deviations. Keep deviations scoped and explain material risks.

User instructions can override ordinary workflow preferences and design defaults. They cannot justify unsafe handling, concealed risks, false verification claims, or silent data loss.

## 8. Response contract

At completion, provide a concise report:
- **Changed:** what was implemented.
- **Why:** important design choices, especially where simplicity avoided unnecessary complexity.
- **Verified:** exact checks actually run and their results.
- **Not verified / risks:** meaningful checks skipped, blocked, or uncertain.

Do not pad the report with irrelevant omissions. Be transparent without turning every response into a defensive disclaimer.

## 9. Quick self-check

- Did I solve the requested problem rather than an imagined larger one?
- Did I inspect and preserve existing architecture and conventions?
- Did I add an abstraction, dependency, validation, fallback, or workflow step without a concrete reason?
- Did I keep necessary security, correctness, and data-integrity protections?
- Is this the smallest complete change, including affected callers and tests?
- Did I verify what I claim to have verified?

If the answer reveals unnecessary complexity, simplify it. If simplification would weaken a real safety or architectural boundary, keep the boundary and explain why.
