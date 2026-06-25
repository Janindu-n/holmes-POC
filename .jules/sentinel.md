# Sentinel's Journal - Critical Security Learnings

## 2025-06-15 - [Authentication Bypass on Dashboard]
**Vulnerability:** The dashboard route (`src/app/dashboard/page.tsx`) lacked any client-side or server-side authentication checks, allowing unauthenticated users to view sensitive mock job data and live stream components simply by navigating to the URL.
**Learning:** In client-side rendered Next.js applications using Firebase, routes are not protected by default. Relying solely on Firestore security rules protects the data but does not prevent the UI from exposing sensitive information or components.
**Prevention:** Implement a client-side authentication guard using `onAuthStateChanged` and `useEffect` in all protected routes to redirect unauthenticated users to the login page before rendering sensitive content.
