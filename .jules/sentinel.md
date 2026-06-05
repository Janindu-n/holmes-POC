## 2026-05-31 - [Role Escalation & Information Leakage in Registration]
**Vulnerability:** User roles were sourced directly from URL query parameters without validation, allowing users to assign themselves arbitrary roles (e.g., 'admin'). Additionally, raw service errors were leaked to the UI.
**Learning:** Trusting client-side parameters for sensitive metadata like roles during registration is a high-risk pattern. Synchronous Firestore writes without service availability checks can crash the flow.
**Prevention:** Always whitelist allowed roles from URL parameters. Implement generic error handling for external services to prevent information leakage.
