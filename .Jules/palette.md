## 2024-05-15 - State-Toggling Icon Button Accessibility
**Learning:** State-toggling icon buttons (like password visibility) require dynamic tooltips that reflect the current state (e.g., "Show password" vs "Hide password"). Otherwise, screen readers fail to provide proper context, and mouse users get confusing static hints.
**Action:** Always implement dynamic `tooltip` properties on `IconButton` widgets when they toggle a boolean state.
