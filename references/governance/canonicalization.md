# Canonicalization

Use when Governance confirms multiple implementations or sources represent the same semantic responsibility.

## Establish the canonical owner
- Identify the business concept and authoritative module/service.
- Define its public contract, invariants, errors, side effects, and lifecycle.
- Confirm the owner aligns with domain responsibility and dependency direction.
- Avoid creating a new abstraction if an existing module can safely become canonical.

## Convergence checklist
- [ ] Semantics are equivalent or differences are explicitly resolved.
- [ ] Canonical owner and contract are documented.
- [ ] All known consumers and compatibility obligations are identified.
- [ ] Behavior baseline and focused tests exist where practical.
- [ ] Migration plan is incremental and reversible where possible.
- [ ] Old paths are scheduled for removal or have a documented reason to remain.

Canonicalization is not complete when a new service exists. It is complete when consumers use the agreed authority and obsolete competing implementations are safely retired.
