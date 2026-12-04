---
description: Core UI is Rierino's built-in design system with atomic components
---

# Core UI

```jsx
import CoreUI from "@rierino-open/core-ui";
const { Grid, Button, TextField, Modal } = CoreUI;
```

Default-import the module and destructure; named imports do not work.

These controls are already styled by the active theme, so using them instead of raw `<input>` / `<button>` is what makes a custom component look native.

{% embed url="https://docs.rierino.com/sdk-core-ui" %}
