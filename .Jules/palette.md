## 2024-05-24 - Dynamic Tooltips on State-Toggling Icon Buttons
**Learning:** For state-toggling icon buttons (like password visibility), standard tooltip behavior only describes the button itself. However, it is essential to ensure that dynamic tooltips reflect the current state (e.g., "Show password" vs. "Hide password") to ensure proper context for screen readers and hints for mouse users.
**Action:** Always use a dynamic tooltip property tied to the state when using `IconButton` widgets for toggling.
