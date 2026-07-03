# Sentinel Journal - Critical Security Learnings

## 2025-05-15 - [Dashboard Auth Bypass & Fail-Safe]
**Vulnerability:** Private dashboard data was exposed due to a missing authentication guard, and the application was susceptible to crashes if the Firebase `auth` instance was null.
**Learning:** High-priority routes in 'use client' components require guards that explicitly handle both 'unauthenticated' (no user) and 'uninitialized' (null auth instance) states to ensure fail-secure behavior.
**Prevention:** Implemented `useEffect` auth guard with explicit `auth` null-check, a loading state overlay, and documented with 'Security:' comments to mitigate future refactoring regressions.
