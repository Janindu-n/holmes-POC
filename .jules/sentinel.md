## 2025-06-15 - Authentication Guard and Registration Hardening
**Vulnerability:** The dashboard route was accessible to unauthenticated users, and the registration flow lacked role validation and password strength checks.
**Learning:** Client-side routes in Next.js/Firebase apps must be explicitly protected with auth listeners to prevent data exposure and unauthorized access. Relying on URL parameters for user roles without whitelisting allows for easy privilege escalation.
**Prevention:** Always implement an authentication guard in protected routes. Enforce strict whitelisting for user roles and minimum security requirements for credentials on the frontend, even before reaching the backend.
