## 2024-05-18 - Tooltips for State-Toggling Icon Buttons
**Learning:** IconButtons used for state toggling (like password visibility) often lack context for screen readers and miss an opportunity to provide a helpful hint for mouse users. The `tooltip` property provides a simple way to serve both purposes.
**Action:** Always add dynamic `tooltip` properties to state-toggling `IconButton`s that change based on the current state (e.g., 'Show password' / 'Hide password').
