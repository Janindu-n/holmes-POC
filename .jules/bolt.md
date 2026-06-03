## 2026-05-31 - Scroll Optimization Lifecycle
**Learning:** Using `requestAnimationFrame` (rAF) to bypass React re-renders for scroll-linked animations significantly improves performance, but failing to reset the rAF reference after the update can lead to an infinite loop that drains CPU/battery even when the user is not scrolling.
**Action:** Always set the rAF reference back to `null` (or a sentinel value) inside the rAF callback to ensure the loop only runs when triggered by a new event. Use `useRef<number | null>(null)` for the reference to allow safe assignment in TypeScript.
