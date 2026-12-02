# Development Protocol

## Before coding
- Translate the request into observable acceptance criteria.
- Inspect current implementation, conventions, dependencies, API contracts, database schema and tests.
- Inspect repository status and run relevant baseline tests/checks when feasible; record existing failures before making changes.
- For security-relevant features, complete a proportionate threat model using `THREAT_MODELING.md` before finalizing the implementation plan.
- Identify affected modules, trust boundaries, user roles, data flows and compatibility concerns.
- List assumptions and unresolved questions.
- Propose a scoped implementation plan and verification strategy.

## Implementation
- Prefer small, cohesive changes and established patterns.
- Keep business logic separate from presentation and infrastructure where the architecture supports it.
- Validate at trusted boundaries and return safe, actionable errors.
- Avoid duplicated logic, unnecessary dependencies and speculative abstractions.
- Maintain accessibility, responsive behaviour and localization conventions where applicable.
- Update documentation and types/contracts when behaviour changes.

## TDD
For testable behaviour:
1. Write a test describing expected behaviour.
2. Run it and confirm a meaningful failure.
3. Implement the minimum change.
4. Run the test and relevant suite.
5. Refactor while preserving passing behaviour.
If test-first is unsuitable, document why and identify the substitute verification.

## Before completion
Review diff, run verification, inspect for debug code/secrets, and produce the completion report.
