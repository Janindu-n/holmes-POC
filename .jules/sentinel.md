## 2026-05-27 - Fail-Secure State Initialization
**Vulnerability:** Information leakage or unauthorized access during the initial mount of protected routes.
**Learning:** Initializing the `loading` state as `false` or based on service availability (e.g., `!!auth`) can cause a "fail-open" scenario where protected content is rendered before the authentication check is completed, especially if the service fails to initialize.
**Prevention:** Always initialize `loading` state to `true` (fail-closed) for protected routes and only permit rendering after explicit verification from the authentication provider.
