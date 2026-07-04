## 2025-05-20 - [Privilege Escalation via URL Role Parameter]
**Vulnerability:** The registration page in `src/app/auth/register/page.tsx` accepted arbitrary roles (e.g., 'admin') directly from URL search parameters and persisted them to Firestore without validation.
**Learning:** Client-side URL parameters used for sensitive data like user roles must be whitelisted. Implicit trust in URL state leads to severe privilege escalation risks. This was a recurrent regression in this codebase.
**Prevention:** Implemented a strict whitelist ('client', 'specialist') for the 'role' parameter, defaulting to 'client', and added explicit 'Security:' comments to prevent future logic removal.

## 2025-05-20 - [Firebase Auth/Firestore Fail-Secure Type Safety]
**Vulnerability:** Core Firebase services were cast through `unknown` to their respective types, hiding potential nullability and leading to unsafe usage in authentication guards and registration logic.
**Learning:** Forcing explicit null handling at the type level ensures that components using Firebase services are resilient to missing configuration (e.g., during build time or environment misconfiguration), preventing "open" states where sensitive logic might be skipped.
**Prevention:** Removed `unknown` casts in `src/lib/firebase.ts`, typed services as `Auth | null`, and updated consumers to use guard clauses (`if (!auth) throw ...`) to ensure fail-secure behavior.
