## 2024-05-18 - Tooltips for basic actions
**Learning:** Found multiple common functional icon buttons (pagination, dialog close, search clear) without tooltips across the web app. Flutter uses `tooltip` parameter instead of `aria-label` for cross-platform accessibility.
**Action:** Always add semantic tooltips to `IconButton` widgets during implementation, not as an afterthought.
