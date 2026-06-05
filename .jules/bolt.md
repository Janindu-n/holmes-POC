## 2026-05-31 - Scroll Performance Optimization
**Learning:** Using `useState` to track scroll position in a high-traffic component like the Landing Page (`src/app/page.tsx`) causes React to re-render the entire component tree on every scroll event (approx 20+ times per scroll sequence), causing UI stutter.
**Action:** Bypassing React's state for visual-only updates by using `useRef` and `requestAnimationFrame` to update the DOM directly eliminates these re-renders and ensures 60fps animations. Always add `{ passive: true }` to scroll listeners and `will-change` to the animated elements.
