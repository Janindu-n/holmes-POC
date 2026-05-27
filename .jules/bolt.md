## 2026-05-27 - [Scroll Animation Optimization]
**Learning:** Using React state to drive high-frequency scroll animations causes full component re-renders on every scroll tick, leading to significant CPU overhead and potential jank.
**Action:** Replace scroll-linked state with `useRef` for direct DOM manipulation and throttle updates using `requestAnimationFrame`. Use `passive: true` for scroll listeners and `will-change` for GPU acceleration. Ensure conflicting CSS transitions are removed from the target element.
