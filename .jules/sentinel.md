## 2025-05-31 - Registration Role Whitelisting and Password Validation
**Vulnerability:** Privilege escalation via URL query parameters in registration and weak password enforcement.
**Learning:** Sourcing user roles directly from URL query parameters without validation allows users to assign themselves elevated roles (e.g., 'admin') during registration.
**Prevention:** Always whitelist allowed values for sensitive fields sourced from client-side inputs like URL parameters or form data.
