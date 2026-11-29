# Design Influences and Attribution

This skill is an original synthesis shaped by the user's finalized architecture guidelines and informed by selected public engineering practices. It does not require installing or copying the referenced projects.

## User-defined architecture guidelines

The foundation is the user's finalized set of principles: Single Responsibility, Low Coupling, Explicit Contract, Minimal Abstraction, Consistent Convention, Incremental Change, anti-overengineering judgment, explicit exceptions, and priority rules. The canonical principles are maintained in `references/principles/` and routed through `SKILL.md`.

## Superpowers

Project: https://github.com/obra/superpowers

Concepts adapted at the methodology level:
- requirement discovery and design clarification;
- right-sized implementation plans;
- test-first loops where they materially improve confidence;
- systematic, evidence-based debugging;
- verification before completion;
- independent review and subagent collaboration when justified.

This skill intentionally does not adopt blanket hard gates such as mandatory brainstorming for every task, mandatory written design approval before all implementation, unconditional TDD for every edit, or mandatory subagents/reviewers for every task. Those practices are scaled to task complexity, risk, user direction, and available tooling.

## Ponytail

Project: https://github.com/DietrichGebert/ponytail

Selected concepts adapted at a high level:
- inspect the change surface before editing;
- prefer existing project capabilities and installed dependencies;
- choose the smallest complete implementation;
- retain tests and essential checks for non-trivial behavior;
- never cut trust-boundary validation, security, data integrity, accessibility, or explicit user requirements.

This skill intentionally does not adopt a "fewest lines at any cost" objective or blanket "no defensive code" behavior. Simplicity must preserve correctness and architectural integrity.

## Independence

The wording and workflow here are independently authored for this repository. The links identify conceptual influences, not endorsement, affiliation, or shared maintainership.
