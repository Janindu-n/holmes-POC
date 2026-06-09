## 2026-05-31 - Scroll Animation Optimization
**Learning:** High-frequency events like 'scroll' that update React state can cause dozens of component re-renders per second, significantly impacting performance and battery life on mobile devices.
**Action:** Use `useRef` for DOM elements and `requestAnimationFrame` for direct style updates to keep the animation logic outside of the React render cycle. Always use `{ passive: true }` in `addEventListener('scroll', ...)` to improve browser scroll performance.
