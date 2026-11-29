# Agent Collaboration and Review

Agent collaboration is an optional optimization, not a default ceremony.

## When parallelism helps

Use subagents or parallel work when tasks are independent and have clear interfaces; research and implementation can proceed separately; a fresh-context review adds value for substantial or high-risk changes; and the expected benefit exceeds integration cost.

Avoid agents for trivial or tightly coupled work, parallel edits to shared files/state, unsettled interfaces, vague delegation, or process artifacts that do not help implementation.

## Delegation contract

A delegated task should state:
- objective and non-goals;
- exact scope and file/module ownership;
- relevant interfaces and constraints;
- expected deliverable;
- required checks and reporting format.

Do not delegate vague work or let multiple agents silently own the same change surface.

## Review

For substantial or high-risk changes, request independent review when the environment supports it. Review requirement/contract compliance, correctness, edge cases, security, data integrity, regressions, compatibility, architecture boundary violations, and unnecessary complexity.

For small changes, a careful self-review of the final diff and proportionate tests is sufficient. The primary agent remains accountable for integration and final verification.
