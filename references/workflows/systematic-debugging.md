# Systematic Debugging

Use for bugs, failed tests/builds, unexpected behavior, performance regressions, or integration problems. This workflow can run inside Development or Governance, or stand alone for diagnosis.

1. **Read evidence:** inspect complete errors, stack traces, logs, and relevant metrics.
2. **Reproduce:** reproduce consistently where practical; otherwise isolate and document uncertainty.
3. **Trace:** inspect recent changes, configuration, environment, data flow, callers, and component boundaries.
4. **Compare:** locate a working example or known-good behavior and identify meaningful differences.
5. **Hypothesize:** state one specific root-cause hypothesis and supporting evidence.
6. **Test minimally:** change or instrument one variable at a time; avoid stacking guesses.
7. **Fix the cause:** address the source rather than masking symptoms.
8. **Regress:** add a focused regression test or self-check when practical.
9. **Verify:** run relevant tests and inspect adjacent behavior.

If repeated fixes expose systemic coupling or flawed architecture, stop adding patches. Present evidence and recommend a scoped Audit or Governance decision. Do not automatically switch modes or expand write permissions.

Report confirmed causes, hypotheses, experiments, verified fixes, and remaining uncertainty separately.
