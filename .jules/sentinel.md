## 2025-07-20 - [Registration Flow Security Hardening]
**Vulnerability:** The registration flow allowed arbitrary role assignment via URL parameters and lacked minimum password length requirements, facilitating privilege escalation and weak accounts.
**Learning:** URL parameters should always be whitelisted when they influence sensitive data like user roles. Client-side validation is a first line of defense for password strength.
**Prevention:** Implement strict whitelisting for roles and enforce password complexity requirements at the point of entry.
