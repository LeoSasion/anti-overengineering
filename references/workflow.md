# Proportional Engineering Workflow

The workflow is adaptive. Use only stages that add meaningful confidence for the task's complexity and risk.

## 1. Discover

For a trivial and unambiguous task, proceed without a discovery interview. For substantial or ambiguous work:
- identify the user's goal, success condition, non-goals, and constraints;
- inspect the existing repository and relevant implementation before asking questions;
- ask only questions whose answers would materially change the result;
- distinguish user decisions from agent assumptions and recommendations.

A clear user specification or explicit instruction is sufficient direction. Do not impose an approval gate after the user has already settled the design or asked you to proceed.

## 2. Design

For a meaningful design choice:
- identify a small number of viable approaches;
- compare trade-offs in complexity, compatibility, risk, and maintenance;
- recommend the simplest approach that preserves architectural integrity;
- record significant decisions when future maintainers need the rationale.

Do not write a design document for a trivial local change.

## 3. Plan

Use a written plan when work spans multiple modules, has multiple dependent steps, carries significant risk, or benefits from independent review. A useful plan includes goal/non-goals, affected modules and responsibilities, contracts and compatibility constraints, ordered implementation steps, and meaningful tests.

Each task should have a checkable result. Avoid splitting work so finely that bookkeeping costs more than review benefit. A short checklist is enough for small work.

## 4. Implement

- Make coherent, localized changes.
- Follow existing patterns unless there is a concrete reason to change them.
- Do not add speculative features, abstractions, or dependencies.
- Keep the change complete across affected callers and supporting files.
- Avoid unrelated refactoring.

## 5. Test

Prefer test-first development when behavior can be expressed clearly and a useful test can fail before implementation:
- write a focused failing test;
- confirm it fails for the expected reason;
- implement the minimum code;
- confirm the test passes;
- run relevant regression checks.

For trivial changes, throwaway spikes, generated artifacts, or impractical automated tests, choose a proportionate alternative check and state the limitation. Never claim a check ran when it did not.

## 6. Review and finish

Review the diff against the requirement, module boundaries, security, data integrity, conventions, and complexity. Run relevant available checks. Report what changed, what was verified, what was not verified, and material remaining risk.
