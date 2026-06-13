# Sentinel Journal - Holmes Engineering

## 2025-05-22 - Initial Security Audit
**Vulnerability:** Registration role escalation.
**Learning:** Roles were being accepted from URL query parameters without validation, allowing users to claim any role.
**Prevention:** Whitelist allowed roles in the registration component and enforce them on the server/database rules.

**Vulnerability:** Missing authentication guard on Dashboard.
**Learning:** The dashboard page was accessible to unauthenticated users, exposing mock data and potential future real data.
**Prevention:** Implement a standard authentication check for all protected routes.
