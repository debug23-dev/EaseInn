
## 2024-05-18 - Added Tooltips to Web Data Table Icon Buttons
**Learning:** Flutter's `IconButton` components do not have inherent aria labels in the web build unless explicit `tooltip` properties are provided. Missing tooltips in pagination and filter reset actions reduce accessibility for screen readers and lack visual hints for mouse users.
**Action:** Always provide the `tooltip` property to `IconButton` and similar icon-only widgets in the Flutter frontend to ensure full accessibility compliance and a better mouse-user experience.
