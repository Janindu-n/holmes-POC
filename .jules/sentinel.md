# Sentinel Journal

## 2026-05-24 - Registration Role Hijacking
**Vulnerability:** The registration page accepted a `role` parameter directly from the URL and saved it to the database without validation.
**Learning:** Client-side routing parameters should never be trusted for sensitive data like user roles during account creation.
**Prevention:** Always validate and whitelist allowed roles on the server-side (or in this case, the client-side code that performs the database write) before persisting them.
