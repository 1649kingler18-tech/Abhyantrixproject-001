## 2025-12-18 - HTML Accessibility & Focus Feedback
**Learning:** Legacy HTML form templates without explicit `<label>` tags and `:focus-visible` styles hamper accessibility for screen readers and keyboard users. Adding `aria-live="polite"` to dynamic result boxes allows screen readers to announce grammar check results automatically.
**Action:** Always link form controls with explicit labels (`for` & `id`), provide `:focus-visible` focus rings, and apply `aria-live` to dynamic content regions.
