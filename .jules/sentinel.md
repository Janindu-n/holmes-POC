## 2026-05-31 - Privilege Escalation in Registration Flow
**Vulnerability:** Sourcing user roles directly from URL query parameters without validation in `src/app/auth/register/page.tsx` enabled privilege escalation. An attacker could register as any role (e.g., 'admin') by simply modifying the URL.
**Learning:** Client-side routing parameters are user-controlled and must be treated as untrusted input, even when they seem to be internal state like roles.
**Prevention:** Implement a role whitelist ('client', 'specialist') and default to the least privileged role for any invalid or missing input.

## 2026-05-31 - Information Leakage in Registration Errors
**Vulnerability:** Raw Firebase error messages were being displayed directly to users in `src/app/auth/register/page.tsx`, potentially leaking internal service details or account enumeration hints.
**Learning:** Exception messages from third-party auth services can contain sensitive details that should not be exposed to the end-user.
**Prevention:** Catch all registration errors, log them internally for debugging, and display a generic, safe message to the user.
