# Pre-Implementation Threat-Modelling Protocol

Use this before implementation when a feature touches authentication, authorization, sensitive data, uploads/downloads, payments, external integrations, user-generated input, admin actions, multi-tenancy or privileged operations. For low-risk UI-only changes, record that a full threat model is not proportionate and briefly state why.

## 1. Define scope
- Feature, components, APIs, data stores and external services in scope.
- User roles, service identities and other actors.
- Sensitive assets: credentials, personal/business data, payment data, tokens, files and privileged actions.
- Explicitly identify out-of-scope systems.

## 2. Map trust boundaries and data flows
- Identify browser/client, server, database, queues, storage and third-party boundaries.
- Trace untrusted input and sensitive data across those boundaries.
- Identify where authentication and authorization decisions are enforced.
- Identify tenant or ownership boundaries where applicable.

## 3. Identify abuse cases
Consider relevant cases such as unauthorized access, privilege escalation, cross-tenant access, injection, malicious uploads, replay/duplicate requests, resource exhaustion, data leakage, forged callbacks/webhooks and compromised dependencies.

## 4. Define controls before coding
For each material threat, record:
- Threat and affected asset.
- Preconditions and likely impact.
- Preventive control and where it is enforced.
- Detection/monitoring signal where appropriate.
- Test that will verify the control.

## 5. Feed results into implementation and testing
- Add security acceptance criteria.
- Add unit/integration/E2E tests for applicable controls.
- Carry unresolved risks into the security audit and release report.
- Revisit the threat model if implementation changes trust boundaries, data flows or privileges.

A threat model is a structured risk analysis, not proof that a system is secure. Keep it proportionate to the feature's risk and document assumptions.
