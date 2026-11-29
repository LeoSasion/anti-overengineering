# Requirement Discovery and Right-Sized Planning

Use this workflow for meaningful ambiguity, multi-step work, or consequential design choices. Do not force it on trivial, explicit tasks.

## Discovery
- Read the request and relevant project context first.
- Identify goal, success criteria, non-goals, constraints, and anti-goals.
- Separate user decisions from assumptions and recommendations.
- Ask only questions whose answers materially change the result; ask one at a time.
- If the user supplied a clear specification or says to proceed, do not reopen settled decisions.

## Design
For meaningful alternatives, compare a small number of viable approaches by correctness, architectural fit, complexity, compatibility, reversibility, and maintenance cost. Recommend the simplest complete option and explain material trade-offs.

## Planning threshold
Create a written plan when work spans multiple modules, has dependent steps, has high impact/risk, or benefits from independent execution/review. Otherwise use a short checklist or proceed directly.

A useful plan identifies goal/non-goals, assumptions, constraints, affected modules and ownership, contracts and compatibility, ordered right-sized tasks, tests, validation, and rollback where relevant.

Avoid microtasks whose tracking cost exceeds review value. Do not make document approval a universal gate. Obtain confirmation only for unresolved decisions that materially affect product behavior, destructive operations, or user authorization.
