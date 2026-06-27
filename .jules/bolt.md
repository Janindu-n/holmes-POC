
## 2025-05-20 - [Perpetual Hero Scroll Regression]
**Learning:** The `src/app/page.tsx` hero animation consistently regresses to React state-based tracking, causing ~20-90 unnecessary re-renders. This occurs despite repeated optimizations.
**Action:** Re-applied direct DOM manipulation via `useRef` and `requestAnimationFrame`. Added 'BOLT PERFORMANCE OPTIMIZATION' comments and removed conflicting `transition-all` classes. Verified 0 re-renders and smooth visuals using custom Playwright scripts.
