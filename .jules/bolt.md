## 2026-07-05 - [High-Frequency Scroll Re-renders]
**Learning:** Using `useState` to track window scroll position for hero animations triggers expensive React re-renders on every scroll tick. Direct DOM manipulation via `useRef` and `requestAnimationFrame` is significantly more efficient.
**Action:** Always prefer `useRef` + `requestAnimationFrame` for scroll-linked animations. Crucially, remove conflicting CSS transitions (like `transition-all`) on the target element to prevent frame fighting.
