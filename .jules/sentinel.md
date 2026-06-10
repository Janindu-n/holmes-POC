## 2026-05-31 - Registration Role Spoofing
**Vulnerability:** User roles were sourced directly from URL query parameters without validation during registration, allowing for privilege escalation or role spoofing.
**Learning:** Query parameters are user-controlled and must never be trusted for sensitive data like authorization roles without server-side (or in this case, registration-time) validation.
**Prevention:** Implement a whitelist of allowed roles and validate any role-related input before persisting it to the database.
