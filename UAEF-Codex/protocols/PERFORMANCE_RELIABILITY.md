# Performance and Reliability Protocol

## Measure
Record environment, workload, sample size and baseline. Prefer reproducible measurements over impressions.

## Inspect
- Frontend bundle size, rendering, hydration, images/fonts and Core Web Vitals where applicable.
- API latency, throughput, payload size, pagination and caching.
- Database query plans, indexes, N+1 patterns, locks and connection pools.
- Memory, CPU, file/network resources and long-lived subscriptions.
- Timeouts, retries, backoff, circuit breakers and rate limits.
- Race conditions, duplicate submissions, idempotency and partial failure.
- Graceful degradation, observability, logs, metrics and alerting.

## Guardrails
Do not weaken authentication, authorization, consistency or durability to improve benchmark results. Avoid premature optimization. Explain trade-offs and remeasure after changes.
