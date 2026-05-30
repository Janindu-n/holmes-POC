## 2026-05-30 - Scroll Optimization via Bypassing React
**Learning:** Using `useState` to track high-frequency events like `scroll` causes massive reconciliation overhead as React re-renders the entire component tree on every event. Even with simple components, this can lead to jank.
**Action:** Bypassing React's state for visual-only updates using `useRef` and `requestAnimationFrame` is significantly more efficient. Combining this with `will-change` and removing CSS transitions on animated properties ensures maximum smoothness.
