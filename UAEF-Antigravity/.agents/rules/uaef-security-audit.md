---
trigger: manual
description: "Read-only application security audit. Use when the user requests a security review, threat model or vulnerability assessment."
---

# UAEF Security Audit — Read Only

Read `protocols/SECURITY_AUDIT.md` and audit the requested scope from an attacker's perspective.

Do not edit files, change configuration, modify data, deploy or run destructive/intrusive tests. Use safe checks only on authorized systems.

Review applicable authentication, server-side authorization, IDOR/BOLA, tenant isolation, injection, XSS, CSRF, SSRF, file handling, path traversal, sessions/tokens, secrets, sensitive-data exposure, CORS, security headers, rate limiting and dependency risks.

Report each finding with severity (Critical/High/Medium/Low/Informational), affected component, evidence, safe reproduction steps, impact, recommended remediation and retest criteria. Clearly separate confirmed findings, hypotheses and untested areas. No findings does not prove the system is secure.
