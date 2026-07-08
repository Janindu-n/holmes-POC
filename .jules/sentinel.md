# Sentinel Journal - Holmes Engineering

## 2025-05-22 - [Dashboard Auth Bypass & Missing Auth Guard]
**Vulnerability:** The `/dashboard` route is a client-side component that renders sensitive mock data (Mux IDs, location) without any authentication check. Any user can access private dashboard data by navigating directly to the URL.
**Learning:** In Next.js client components using Firebase, developers often forget to implement `onAuthStateChanged` guards, assuming middleware or other high-level protections are in place. Client-side routes rendering data based on `auth` state must explicitly handle the 'unauthenticated' and 'loading' states.
**Prevention:** Implement a standard `useEffect` guard with `onAuthStateChanged` in all protected client-side pages. Use a loading state to prevent flickering of sensitive content before auth is verified.
