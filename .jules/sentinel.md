## 2026-05-31 - Registration Flow Security Hardening
**Vulnerability:** Privilege escalation via URL search parameters allowed users to assign themselves unauthorized roles (e.g., 'admin') during registration.
**Learning:** Sourcing critical user attributes directly from client-controlled parameters without server-side validation or whitelisting creates a severe security risk.
**Prevention:** Always implement strict whitelisting for user roles and other sensitive metadata. Enforce defensive coding by checking for service availability and masking technical error details.
