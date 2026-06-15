## 2026-05-31 - [Scroll Optimization with useRef and rAF]
**Learning:** High-frequency events like scroll can trigger dozens of React re-renders if managed via `useState`. Bypassing the React render cycle with `useRef` and `requestAnimationFrame` for direct DOM updates eliminates these re-renders and ensures smooth animations.
**Action:** Use `useRef<number | null>(null)` for `requestAnimationFrame` IDs to ensure mutability and proper cleanup. Always remove conflicting CSS transitions when updating styles via JS every frame.
