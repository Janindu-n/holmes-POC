## 2026-05-31 - Scroll Optimization via Imperative DOM Updates

**Learning:** Using `useState` for high-frequency events (like `scroll`) in React 19/Next.js 16 causes massive reconciliation overhead and unnecessary re-renders. Bypassing React via `useRef` and `requestAnimationFrame` significantly improves performance.

**Action:** Prefer direct DOM manipulation via `useRef` for high-frequency visual updates (scroll, mouse move, animation). Use `{ passive: true }` for scroll listeners and `will-change` CSS for GPU acceleration. Ensure conflicting CSS transitions (e.g., `transition-all`) are removed from targets to prevent stutter.
