# Palette's Journal - Critical Learnings

## 2025-12-18 - Form controls and dynamic content feedback
**Learning:** Raw HTML forms without explicit `<label>` tags or `aria-live` regions for dynamic server-side output create accessibility barriers for screen reader users.
**Action:** Always link form inputs with explicit labels and designate status feedback regions with `aria-live="polite"` or `role="status"`.
