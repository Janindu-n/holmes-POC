## 2026-05-29 - Missing Authentication Guard on Dashboard
**Vulnerability:** The `/dashboard` route was accessible to unauthenticated users, potentially exposing sensitive mock data and UI elements.
**Learning:** Client-side protected routes in Next.js must explicitly check for authentication state, especially when using Firebase which initializes asynchronously.
**Prevention:** Always implement a "fail-secure" loading state and a redirect guard using `onAuthStateChanged` (or similar session monitoring) for any route intended for authenticated users only.
