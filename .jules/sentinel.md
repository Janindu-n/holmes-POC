## 2026-05-31 - [Privilege Escalation in Registration]
**Vulnerability:** Sourcing user roles directly from URL query parameters without validation enabled privilege escalation in registration.
**Learning:** Untrusted input from URL parameters was used to define the user's role in Firestore without any whitelisting or server-side verification.
**Prevention:** Implement strict whitelisting for all sensitive inputs sourced from the client, even if they appear to be part of a legitimate flow.
