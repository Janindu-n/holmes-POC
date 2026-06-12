## 2024-05-15 - [Privilege Escalation via URL Parameters]
**Vulnerability:** User roles were sourced directly from URL query parameters during registration and saved to Firestore without validation.
**Learning:** Attacker could modify the URL (e.g., `?role=admin`) to gain unauthorized privileges if the application trusts the `role` field in the user document.
**Prevention:** Always whitelist and validate any user-supplied data, especially when it determines authorization levels or roles.
