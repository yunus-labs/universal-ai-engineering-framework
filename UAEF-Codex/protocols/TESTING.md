# Testing Protocol

## Test layers
- Unit: isolated functions, business rules, validators, state transitions and component behaviour.
- Integration: real boundaries between modules, APIs, database, queues and external adapters.
- End-to-end: critical user journeys through the application.
- Regression: existing behaviour likely to be affected by the change.
- Non-functional: security, performance, accessibility and reliability tests as appropriate.

## Coverage design
For each changed behaviour consider:
- Happy path and expected outputs.
- Invalid, missing, null, empty and oversized input.
- Boundary values and state transitions.
- Authentication, authorization and tenant boundaries.
- Exceptions, timeouts, network failures and dependency failures.
- Duplicate requests, retries and concurrency where relevant.

## Baseline and execution rules
- Before editing, run relevant existing tests/checks when feasible and record the baseline. This helps distinguish pre-existing failures from regressions.
- Inspect test scripts and project conventions before choosing commands.
- Run focused tests first, then relevant broader suites.
- After implementation, compare results against the recorded baseline. Investigate newly failing tests; do not silently classify them as pre-existing.
- Run lint, type-check and build when configured and relevant.
- Never alter assertions merely to make tests pass.
- Do not mock the core behaviour whose integration is being claimed.
- Do not use production data or credentials for destructive tests.
- Report exact command, environment, pass/fail/skip counts and known limitations.

## Example report
`Unit: PASS (command ..., 42 passed, 0 failed)`
`Integration: BLOCKED (test database unavailable)`
`E2E: NOT RUN (not configured)`
