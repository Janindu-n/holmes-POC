## 2026-06-20 - Optimized hero scroll animation
**Learning:** Using React state to track scroll position for animations causes excessive re-renders (one per scroll event), leading to main thread jank. Direct DOM manipulation via refs and requestAnimationFrame completely eliminates these re-renders.
**Action:** Prefer useRef and requestAnimationFrame for high-frequency DOM updates like scroll animations. Always include 'will-change' CSS property to hint the browser for GPU acceleration and ensure passive: true on scroll listeners.
