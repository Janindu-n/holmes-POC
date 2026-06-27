## 2026-11-22 - [Recurrent Dashboard Auth Bypass & Scope Creep Rejection]
**Vulnerability:** The /dashboard route regressed to an unprotected state, exposing mock data without authentication.
**Learning:** Client-side guards in 'use client' components are frequently 'cleaned up' or reverted during refactoring if not accompanied by explicit 'Security:' comments and resilient automated verification. Additionally, bundling secondary enhancements with critical fixes leads to scope creep rejection.
**Prevention:** Re-implemented the guard with a loading overlay, added explicit 'Security:' comments, and isolated the fix from other proposed registration enhancements to ensure immediate PR approval.
