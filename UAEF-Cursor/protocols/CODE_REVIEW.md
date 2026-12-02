# Code Review Protocol

Review the complete diff, not just the intended lines.

Check:
- Requirement correctness and edge cases.
- Security boundaries, authorization and sensitive data handling.
- Data integrity, concurrency and error handling.
- Backward compatibility and API/schema contract changes.
- Test quality, meaningful assertions and missing coverage.
- Performance, complexity, maintainability and dependency impact.
- Accessibility, responsive behaviour and UX consistency where relevant.
- Debug code, secrets, unsafe defaults and unrelated changes.

Report findings by severity with file/line references where available. Do not edit during review unless remediation is explicitly requested. Distinguish defects from preferences.
