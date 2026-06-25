## 2025-05-15 - Scroll-triggered re-renders in Hero
**Learning:** Using `useState` to track scroll position for animations causes high-frequency re-renders (dozens per scroll sequence), which is extremely inefficient in React.
**Action:** Replace `useState` with `useRef` and `requestAnimationFrame` for direct DOM manipulation. Remove conflicting CSS transitions and use `will-change` to hint GPU acceleration.
