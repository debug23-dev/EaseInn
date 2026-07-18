
## 2024-05-18 - Dynamic Tooltips for State-Toggling Icon Buttons
**Learning:** Icon-only buttons that toggle state (like password visibility) need dynamic tooltips that reflect the *current* action the button performs (e.g., 'Show password' / 'Hide password'). A static tooltip like 'Toggle visibility' is ambiguous for screen readers and mouse users, failing to provide clear context of what the click will actually do.
**Action:** When implementing state-toggling icon buttons, always use a ternary operator or state variable to provide an accurate, dynamic tooltip property.
