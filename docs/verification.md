# Verification and handoff · 16 estimated hours

1. **Correctness suite (6 h).** Turn each acceptance criterion into an automated assertion with fixtures for normal operation, the required disruption and boundary conditions. Exercise repeatability across different seeds and prove the baseline can detect a deliberate invariant violation.
2. **Integration and regression (6 h).** Test import → run → save → resume → export with real persistence. Inject interrupted writes and invalid data. Run a fresh-environment check and verify that identical inputs yield the expected comparable reports.
3. **Delivery (4 h).** Document verified setup, run and testing commands, operator examples, benchmark environment and remaining limits. Record pass/fail evidence against mass and lift accounting, structural constraints and control stability. Add CI for build and the reproducible integration scenario.

Total planned effort: 48 AI-assisted engineering hours across core implementation (16 h), workflow (16 h) and verification (16 h). Time spent and completed work should be recorded during execution.
