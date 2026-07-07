# Sentinel Journal 🛡️

## 2027-02-14 - [Recurrent Dashboard Auth Bypass Regression]
**Vulnerability:** The /dashboard route regressed to an unprotected state, exposing sensitive mock job data (including addresses and Mux IDs) to unauthenticated users.
**Learning:** Security guards in client-side Next.js components are fragile and frequently removed during refactoring. Resilient protection requires combining the guard with explicit 'Security:' documentation and automated verification scripts.
**Prevention:** Re-implemented the `useEffect` auth guard with a loading overlay and explicit null `auth` handling. Added 'Security:' comments to the component to prevent future removal.
