## 2024-05-24 - Dynamic tooltips for toggle states
**Learning:** When using icon-only toggle buttons (like password visibility), setting a static tooltip is insufficient for screen readers. The tooltip must be dynamic based on the current toggle state to provide correct context.
**Action:** Always verify if an IconButton is acting as a state toggle. If so, bind the `tooltip` property to the state variable (e.g., `_obscureText ? 'Show' : 'Hide'`).
