## 2026-05-11 - Protected Dashboard Route with Authentication Guard
**Vulnerability:** The `/dashboard` route was completely accessible to unauthenticated users, as it lacked any session validation or authentication checks.
**Learning:** In a client-side rendered Next.js application using Firebase, routes that display user-specific or sensitive data must explicitly implement an authentication listener (like `onAuthStateChanged`) to prevent unauthorized access.
**Prevention:** Always implement an authentication guard in a `useEffect` hook for sensitive routes. Ensure a loading state is used to prevent protected content from flashing before the authentication status is verified.
