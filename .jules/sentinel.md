## 2026-06-14 - Unauthorized Access to Dashboard
**Vulnerability:** The `/dashboard` route was completely unprotected, allowing unauthenticated users to view sensitive mock data and UI components.
**Learning:** Client-side routes in Next.js/Firebase apps often default to being open unless an explicit authentication guard is implemented within the component or a middleware.
**Prevention:** Always implement a 'fail-secure' authentication guard for sensitive routes that shows a loading state until the session is verified.

## 2026-06-14 - Missing Imports in Security Fixes
**Vulnerability:** Security patches that introduce new logic (like `useEffect`) can cause runtime crashes if the necessary React hooks or external instances (like `auth`) are not properly imported.
**Learning:** Code review is critical for catching missing dependencies that automated tests might miss if the environment isn't perfectly matched.
**Prevention:** Always verify that all new variables and hooks used in a patch are explicitly imported or defined in the file.
