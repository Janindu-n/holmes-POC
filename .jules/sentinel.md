# Sentinel Security Journal

## 2025-05-15 - [Privilege Escalation & Authentication Bypass Regressions]
**Vulnerability:** Registration role injection via URL parameters and unprotected dashboard routes.
**Learning:** Security controls implemented in previous sessions were lost, likely due to overwrites or reverts during UI refactors.
**Prevention:** Use automated security tests (Playwright) to verify auth guards and role whitelisting in every PR. Implement server-side validation for roles if possible, but at minimum, strictly whitelist roles on the client before Firestore writes.
