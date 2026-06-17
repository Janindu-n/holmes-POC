## 2025-05-15 - URL Role Injection in Registration
**Vulnerability:** User roles were sourced directly from URL query parameters (`?role=...`) in the registration flow and saved to Firestore without validation, allowing users to register with arbitrary roles (e.g., `admin`).
**Learning:** Client-side parameters used for security-sensitive fields must be whitelisted against a known set of valid values.
**Prevention:** Implement strict whitelisting for any user-provided data that determines access levels or roles.
