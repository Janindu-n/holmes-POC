## 2026-05-27 - Registration Role Injection & Auth Guard Missing
**Vulnerability:** Privilege escalation via URL parameters in registration and unauthorized access to dashboard.
**Learning:** The application trusted client-provided 'role' parameters without validation and lacked client-side route protection for the dashboard.
**Prevention:** Implement role whitelisting at the entry point and enforce 'fail-closed' authentication guards on all protected routes.
