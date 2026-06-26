## 2025-05-15 - [Scroll performance optimization]
**Learning:** Using `useState` to track scroll position for animations causes massive re-renders (one per pixel scrolled), leading to stuttering. Direct DOM manipulation within `requestAnimationFrame` bypasses React's reconciliation, ensuring 60fps.
**Action:** Always prefer `useRef` + `requestAnimationFrame` + direct DOM style updates for high-frequency events like scroll. Ensure the scroll handler is also called once on mount to synchronize initial state.

## 2025-05-15 - [Memoization in Dashboards]
**Learning:** Dashboards often perform array operations (filter, map) in the render body. While small, these add up as the user interacts with the page or when parent components re-render.
**Action:** Wrap data transformation logic in `useMemo` when derived from props or state arrays like `jobs` or `users`.
