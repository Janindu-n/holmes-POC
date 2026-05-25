## 2026-05-24 - Role Escalation via URL Parameters in Registration
**Vulnerability:** The registration page (`src/app/auth/register/page.tsx`) allowed setting any user `role` (e.g., 'admin') by modifying the URL search parameter `?role=...`. This role was then persisted directly to Firestore during account creation.
**Learning:** User input from URL parameters was trusted without validation or whitelisting before being used in sensitive database operations.
**Prevention:** Always whitelist and validate sensitive parameters (like roles or permissions) on both client and server sides. Use a strict allowlist and fall back to a safe default (e.g., 'client') for any invalid or unexpected input.
