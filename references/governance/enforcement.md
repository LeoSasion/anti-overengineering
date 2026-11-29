# Enforceable Architecture

Turn stable, valuable architectural decisions into automated regression protection.

## Candidate tools
- type systems and explicit module interfaces;
- lint rules and import restrictions;
- dependency graph and cycle checks;
- AST rules for prohibited patterns or cross-layer access;
- contract and architecture tests;
- CI checks for ownership, schema, generated artifacts, or dependency boundaries.

## Selection rules
1. The rule must be clear, stable, and agreed—not a subjective preference.
2. The check must detect a meaningful regression.
3. Prefer existing toolchain capabilities over a new framework.
4. Keep false positives and maintenance burden proportionate.
5. Provide actionable failure messages and a documented exception process.
6. Start with a narrow rule; expand only after it proves useful.

Do not automate every convention. Avoid brittle AST checks, custom governance frameworks, or CI gates whose cost exceeds the risk they prevent.
