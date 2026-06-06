## 2026-05-31 - Initializing Performance Journal
**Learning:** React 19/Next.js 16 projects with heavy scroll effects often suffer from reconciliation overhead when using useState for animations.
**Action:** Use useRef and requestAnimationFrame for scroll-linked visual updates to bypass the React render cycle.
