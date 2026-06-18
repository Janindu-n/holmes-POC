# Sentinel Journal - Security Learnings

## 2026-06-14 - [Auth and Role Hardening]
**Vulnerability:** Registration flow was susceptible to role injection via URL parameters (`?role=...`) without whitelisting, and the dashboard route lacked a client-side authentication guard, potentially exposing mock data to unauthenticated users.
**Learning:** Sourcing critical user metadata like roles directly from URL parameters without validation allows for easy privilege escalation. In client-side Next.js apps using Firebase, explicit `onAuthStateChanged` listeners are required on protected routes to prevent data "flashing" or unauthorized access before redirection.
**Prevention:** Always whitelist sensitive inputs sourced from URLs. Implement a standard `useEffect`-based authentication guard with a loading state for all protected routes to ensure a secure posture and consistent UX.
