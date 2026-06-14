## 2026-05-31 - Optimize hero scroll performance
**Learning:** Using React state for high-frequency events like scroll causes excessive re-renders (e.g., 96 re-renders for a 400px scroll). Direct DOM manipulation via `useRef` and `requestAnimationFrame` eliminates these re-renders entirely.
**Action:** Always prefer direct DOM updates with `requestAnimationFrame` for scroll-linked animations. Remove conflicting CSS transitions (`transition-all`) and use `will-change` to ensure smooth compositor-level rendering.
