## 2025-05-31 - [Privilege Escalation in Registration]
**Vulnerability:** User roles were sourced directly from URL query parameters (`?role=admin`) and saved to Firestore without validation during the registration process.
**Learning:** Client-side routing and query parameters are easily manipulated by users and should never be trusted for authorization or sensitive state without server-side (or whitelisting) validation.
**Prevention:** Implement strict whitelisting for user roles on the client-side before submission and reinforce with Firestore Security Rules.
