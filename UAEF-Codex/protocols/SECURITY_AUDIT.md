# Security Audit Protocol — Read-only by default

## Scope
Identify assets, actors, trust boundaries, entry points, sensitive data, roles/permissions and external dependencies. Define what is in and out of scope.

## Review areas
- Authentication, password/reset flows, MFA and session lifecycle.
- Authorization on every server-side operation; object-level access (IDOR/BOLA), role escalation and tenant isolation.
- Injection: SQL/NoSQL/command/template and unsafe query construction.
- XSS, CSRF, SSRF, open redirects, path traversal and unsafe deserialization.
- File upload/download validation, content type, size, storage and access controls.
- Secrets, environment configuration, logs and sensitive-data exposure.
- CORS, security headers, TLS assumptions, cookie flags and token storage.
- Rate limiting, brute-force/abuse controls and resource exhaustion.
- Dependency and supply-chain risks, unsafe defaults and exposed debug/admin endpoints.
- Database policies, row-level security and least privilege where applicable.

## Rules
- Audit is read-only unless the user explicitly authorizes remediation.
- Use safe, non-destructive checks only and only against authorized systems.
- Do not exfiltrate real data or exploit beyond proof needed to establish impact.
- Separate confirmed findings from hypotheses and untested areas.
- A clean scanner result does not prove absence of vulnerabilities.

## Finding format
- ID and title
- Severity (Critical/High/Medium/Low/Informational)
- Affected component
- Evidence and safe reproduction steps
- Preconditions and impact
- Exploitability rationale
- Recommended remediation
- Retest criteria
- Confidence and limitations
