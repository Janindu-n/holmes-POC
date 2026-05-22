
## 2026-05-11 - Dashboard Authorization and Registration Hardening
**Vulnerability:** The dashboard was accessible to unauthenticated users, and the registration process lacked role validation and password strength checks.
**Learning:** Client-side routes in Next.js require explicit authentication guards even if data is mocked, to prevent UI exposure. Registration parameters like 'role' from search params must be whitelisted to prevent unauthorized role assignment.
**Prevention:** Implement `useEffect` based auth guards using `onAuthStateChanged` for protected routes. Always validate and whitelist user-provided registration metadata.
