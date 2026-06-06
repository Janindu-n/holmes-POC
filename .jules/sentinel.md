## 2026-05-31 - Registration Flow Security & Information Leakage
**Vulnerability:** Privilege escalation via URL query parameters and potential information leakage through verbose error messages in `src/app/auth/register/page.tsx`.
**Learning:** Sourcing user roles directly from unsanitized search parameters enabled unauthorized role assignment (e.g., `?role=admin`). Furthermore, failing to sanitize error messages from external services like Firebase can expose internal architectural details.
**Prevention:** Enforce role whitelisting for all parameters that influence user permissions. Implement generic error messages for end-users while maintaining detailed logs for developers to balance security with debuggability.
