## 2026-05-30 - Privilege Escalation via URL Role Parameter
**Vulnerability:** The registration page (`src/app/auth/register/page.tsx`) accepted a `role` query parameter from the URL and saved it directly to the user's Firestore profile without validation.
**Learning:** This allowed any user to assign themselves an arbitrary role (e.g., `admin`) during registration by simply appending `?role=admin` to the URL.
**Prevention:** Implement a whitelist of allowed roles on the client-side registration form and validate all incoming query parameters. For critical roles, additional server-side (Firestore Rules or Cloud Functions) validation is mandatory.

## 2026-05-30 - Information Leakage in Firebase Auth Errors
**Vulnerability:** Registration error messages were directly using `err.message` from Firebase Auth, which can sometimes reveal internal system state or specific account existence details.
**Learning:** While Firebase Auth errors are relatively safe, mapping them to predefined, generic user-friendly messages provides a more professional UI and ensures no unexpected details are leaked.
**Prevention:** Always catch and map third-party library errors to application-specific error messages before displaying them to the user.
