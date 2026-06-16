## 2026-06-16 - [Privilege Escalation & Route Protection]
**Vulnerability:** Sourcing user roles directly from URL query parameters without validation enabled privilege escalation in registration; missing authentication guard on dashboard allowed unauthorized access to UI components.
**Learning:** Client-side registration flows that handle sensitive attributes like roles must implement whitelisting to prevent parameter tampering. Additionally, dynamic components in protected routes require explicit `onAuthStateChanged` listeners to prevent "flashing" of sensitive or mock data to unauthenticated users.
**Prevention:** Always validate and whitelist input from `useSearchParams`. Implement a standard authentication guard pattern with a loading state for all protected client-side routes.
