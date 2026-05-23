## 2026-05-11 - Scroll-linked animation optimization
**Learning:** State-based scroll listeners in React trigger a full component re-render on every scroll event, which can be extremely expensive for complex pages.
**Action:** Use `useRef` and `requestAnimationFrame` for high-frequency updates like scroll animations to bypass React's reconciliation.
