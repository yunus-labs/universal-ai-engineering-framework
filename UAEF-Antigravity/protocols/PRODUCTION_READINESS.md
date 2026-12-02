# Production Readiness Protocol

Evaluate each category as PASS / FAIL / BLOCKED / NOT VERIFIED:
1. Acceptance criteria and critical user journeys.
2. Unit, integration, end-to-end and regression tests.
3. Security review and unresolved findings.
4. Database migrations, integrity, backup and restore.
5. Performance, capacity and resource limits.
6. Monitoring, logs, metrics and alerting.
7. Secrets, environment variables, CORS, headers and deployment configuration.
8. Accessibility, responsiveness and browser/device support.
9. Operational ownership, incident response and support.
10. Rollback or forward-recovery plan.

## Release blockers
- Any unresolved Critical or High security finding.
- Failed critical-path tests or known data corruption.
- Exposed credentials or unsafe production configuration.
- Risky migration without verified recovery path.
- Missing authorization for production-impacting actions.

Medium/Low findings require documented owner, mitigation, target date and explicit risk acceptance by an authorized decision-maker. Do not deploy unless explicitly authorized.
