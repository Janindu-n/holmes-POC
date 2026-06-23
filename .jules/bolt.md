## 2025-05-15 - Optimize scroll performance via direct DOM manipulation
**Learning:** Using `useState` to drive scroll-linked animations in React causes a re-render of the entire component tree on every scroll event (up to 60+ times per second). This leads to high CPU usage and potential "jank" if the component is complex.
**Action:** Replace state-based scroll tracking with `useRef` and `requestAnimationFrame` for direct style updates. Always remove conflicting CSS transitions and use `will-change` to ensure smooth hardware-accelerated animations.
