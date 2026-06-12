## 2026-05-31 - [Hydration Safety and State Initialization]
**Learning:** In Next.js (and other SSR frameworks), initializing component state based on external modules (like Firebase auth) that behave differently on the server vs. client can lead to hydration mismatches. Even if the change seems like a performance win by avoiding an extra render, it can trigger a full client-side re-render if the initial UI doesn't match the server output.
**Action:** Always default to a safe "loading" or "null" state for SSR components and update state within `useEffect` or an event listener to ensure client-side consistency.

## 2026-05-31 - [High-Frequency Event Optimization]
**Learning:** Using React state for high-frequency events like `scroll` can cause significant performance bottlenecks due to frequent re-renders of the entire component tree. Replacing state with `useRef` and direct DOM manipulation via `requestAnimationFrame` significantly reduces main thread load.
**Action:** For animations tied to high-frequency events, bypass React's render cycle by using refs and manual style updates with `requestAnimationFrame`. Use `{ passive: true }` for scroll listeners and `will-change` for GPU acceleration.
