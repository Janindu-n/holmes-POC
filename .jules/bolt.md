## 2026-05-31 - Scroll Optimization via Direct DOM Manipulation
**Learning:** High-frequency events like `scroll` can cause massive React reconciliation overhead if bound to state. Using `requestAnimationFrame` with `useRef` to update styles directly bypasses the React render cycle completely.
**Action:** Always prefer `useRef` and `requestAnimationFrame` for scroll-linked visual updates. Remove conflicting CSS `transition-all` on elements updated via JS.

## 2026-05-31 - Narrowing Effect Dependencies
**Learning:** Depending on a large object like `userProfile` in a `useEffect` can cause redundant re-executions of the effect whenever any property (even irrelevant ones) changes or the object reference is updated.
**Action:** Narrow `useEffect` dependency arrays to specific primitive properties (e.g., `userProfile.uid`, `userProfile.role`) to avoid unnecessary re-subscriptions or API calls.
