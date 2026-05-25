## 2026-05-24 - Optimizing Scroll Animations
**Learning:** Using React state (`useState`) for high-frequency events like scrolling causes excessive re-renders of the entire component tree, leading to CPU overhead and potential jank. Moving animation logic to direct DOM manipulation via `useRef` combined with `requestAnimationFrame` eliminates these re-renders entirely.
**Action:** Always prefer `useRef` and throttled `requestAnimationFrame` loops for high-frequency visual updates to keep the main thread responsive and the component's render cycle clean.
