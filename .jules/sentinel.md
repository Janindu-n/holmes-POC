## 2026-05-31 - [Role Injection via URL Parameters]
**Vulnerability:** Sourcing user roles directly from URL query parameters without validation enabled privilege escalation in registration.
**Learning:** Client-side state sourced from the URL is untrusted and must be validated against a whitelist before being persisted to a database.
**Prevention:** Implement a strict whitelist for roles in the registration flow and default to the lowest privilege role if validation fails.
