# Sentinel Security Journal

This journal contains critical security learnings for the Holmes Engineering project.

## 2025-05-15 - [Dashboard Authentication Bypass]
**Vulnerability:** The `/dashboard` route was accessible without authentication, exposing mock job data and Mux playback IDs.
**Learning:** High-priority routes in 'use client' components require guards that explicitly handle both 'unauthenticated' (no user) and 'uninitialized' (null auth instance) states to ensure fail-secure behavior.
**Prevention:** Implemented a client-side authentication guard in `useEffect` with a loading overlay and explicit `auth` null-check, documented with 'Security:' comments to prevent future regressions.
