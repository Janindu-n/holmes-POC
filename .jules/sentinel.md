## 2026-05-24 - Role Privilege Escalation in Registration
**Vulnerability:** User roles were being assigned directly from URL search parameters without validation and persisted to Firestore.
**Learning:** Client-side parameters should never be trusted for sensitive data like user roles.
**Prevention:** Always whitelist and validate roles on the server or in the registration logic before persistence.
