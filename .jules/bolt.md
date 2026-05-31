## 2026-05-31 - Scroll performance optimization
**Learning:** Using React state for high-frequency events like 'scroll' causes the entire component to re-render on every frame, which is extremely expensive in React 19/Next.js 16.
**Action:** Bypass React state for visual-only updates. Use useRef for DOM access and requestAnimationFrame for throttled, direct style updates to achieve 60fps performance without re-renders.
