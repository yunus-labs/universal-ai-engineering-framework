# Database and Data Integrity Protocol

Before schema or data changes:
- Inspect actual schema, migrations, constraints, indexes, triggers, policies and access patterns.
- Identify affected records, relationships, cardinality, nullability and compatibility.
- Check authorization and tenant isolation at the database/server boundary.
- Define transaction boundaries, idempotency and concurrency behaviour.
- Plan migration ordering, deployment compatibility and rollback/forward recovery.
- Verify a recent, restorable backup before risky/destructive operations.
- Obtain explicit approval before destructive production changes or bulk updates.

After changes:
- Apply migrations only in the authorized environment.
- Verify constraints, row counts, representative reads/writes and application flows.
- Test rollback or recovery strategy where feasible.
- Report what was verified and what was not.

For offline-first/sync systems, also test conflict resolution, duplicate/out-of-order events, retry safety, reconnect recovery and local-data retention according to product requirements.
