## 2026-05-31 - Scroll Performance Optimization in React 19/Next.js 16
**Learning:** Using `useState` to track scroll position for parallax or fade effects causes a re-render of the entire component tree on every scroll event. In React 19, this reconciliation overhead can be significant (detected ~20 re-renders per scroll sequence).
**Action:** Bypassing React via `useRef` and `requestAnimationFrame` for direct DOM updates is the preferred pattern for high-frequency visual updates. Always include `{ passive: true }` on scroll listeners and use `will-change` to leverage GPU acceleration.
