## 2026-05-30 - Privilege Escalation in Registration Flow
**Vulnerability:** User role was sourced directly from URL query parameters without validation and saved to the database.
**Learning:** Sourcing authorization data from client-controlled parameters (URL query, body) without server-side or business-logic validation allows users to escalate their own privileges.
**Prevention:** Always validate client-provided roles against a strict whitelist and implement server-side checks for sensitive role assignments.

## 2026-05-30 - Missing Authentication Guard on Protected Routes
**Vulnerability:** The dashboard route was accessible without a valid authentication session.
**Learning:** Client-side routing in Next.js does not automatically protect pages. Each protected route must explicitly verify the authentication state.
**Prevention:** Implement a standard authentication guard pattern using `onAuthStateChanged` and a fail-secure (fail-closed) initial state for all sensitive routes.
