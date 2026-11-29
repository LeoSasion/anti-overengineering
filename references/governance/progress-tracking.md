# Governance Progress Tracking

For sustained governance, keep durable artifacts in the target repository, not in the Skill installation.

Suggested location: `docs/architecture-governance/`
- `README.md`: scope, status, links, last verified revision.
- `architecture-map.md`: relevant module and responsibility map.
- `dependency-map.md`: dependency directions and cycles.
- `ownership-map.md`: business concepts, authoritative sources, state owners.
- `canonical-implementations.md`: canonical owners, contracts, consumers, exceptions.
- `governance-backlog.md`: prioritized findings and next actions.
- `decisions/`: significant architecture decisions.
- `migrations/`: migration plans and completion evidence.
- `progress.md`: completed batch, current batch, blockers, next safe action.

Create only artifacts justified by task scale. Keep maps scoped and update them when evidence changes. Record the commit/revision they describe. Do not treat stale maps as truth without revalidation.

Each governance batch should end with a reviewable commit where practical, updated progress, tests/verification evidence, and explicit remaining risks.
