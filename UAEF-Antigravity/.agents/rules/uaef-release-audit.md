---
trigger: manual
description: "Production release-readiness audit covering tests, security, data integrity, operations, rollback and deployment configuration."
---

# UAEF Production Readiness Audit

Read `protocols/PRODUCTION_READINESS.md` and `checklists/PRE_RELEASE.md`.

Evaluate each applicable area as PASS, FAIL, BLOCKED or NOT VERIFIED. Require evidence for tests, build, lint, type checks, security review, migration/data integrity, backup/restore, monitoring, deployment configuration and rollback.

Block the release recommendation for unresolved Critical/High security findings, failed critical-path tests, known data corruption, exposed secrets or unsafe migrations without a recovery plan. Do not deploy or modify production without explicit authorization. Provide outstanding risks and a clear PASS / CONDITIONAL / BLOCKED recommendation.
