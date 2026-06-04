# Sentinel Journal - Critical Security Learnings

## 2026-05-31 - Registration Role Escalation
**Vulnerability:** User roles were sourced directly from URL query parameters (`?role=...`) and saved to Firestore without validation.
**Learning:** Untrusted input from URL parameters can be manipulated by users to gain unauthorized privileges (e.g., setting `role=admin`).
**Prevention:** Always validate and whitelist sensitive data from client-side inputs, especially when it determines user permissions.
