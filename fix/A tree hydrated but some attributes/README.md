# How to Fix It
  - Check for Browser Extensions First

    Open your app in an Incognito / Private window with extensions disabled. If the error disappears, a browser extension is modifying the DOM and your code is fine.

  - Add `suppressHydrationWarning` for Themes or Dates

    If the mismatch comes from a dark mode script modifying the root tag or a timestamp attribute, add `suppressHydrationWarning` directly to that specific element:

```
// In your root layout (e.g., app/layout.tsx)
<html lang="en" suppressHydrationWarning>
  <body>{children}</body>
</html>
```
