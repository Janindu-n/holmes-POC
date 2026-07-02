## 2025-05-15 - [Hero Scroll Animation Optimization]
**Learning:** High-frequency events like scroll can cause significant performance degradation when coupled with React state updates, leading to excessive re-renders (78 re-renders for a 400px scroll sequence).
**Action:** Use `useRef` and `requestAnimationFrame` for direct DOM manipulation to achieve 60fps animations with 0 React re-renders. Always include `will-change` hints and passive event listeners for optimal performance.
