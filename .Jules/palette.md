## 2026-07-04 - Dynamic Tooltips for State-Toggling Icon Buttons
**Learning:** For state-toggling icon buttons (like password visibility), always use dynamic tooltips that reflect the current state (e.g., 'Show password' / 'Hide password') to ensure proper context for screen readers and hints for mouse users.
**Action:** When adding or modifying state-toggling IconButtons, add a dynamic `tooltip` property based on the toggle state.
