## 2026-05-31 - Optimized Scroll Animations via Direct DOM Manipulation

**Learning:** Sourcing scroll-linked animations through React state (`useState` + `onScroll`) causes the entire component tree to re-render on every pixel scrolled. This is highly inefficient for high-frequency events. Using `useRef` and `requestAnimationFrame` to update styles directly bypasses the React render cycle entirely.

**Action:** For high-frequency event animations (scroll, mouse move), prioritize direct DOM updates via `useRef` and `requestAnimationFrame`. Always remove conflicting CSS transitions (e.g., `transition-all`) and add `will-change` to enable GPU acceleration for these elements.
