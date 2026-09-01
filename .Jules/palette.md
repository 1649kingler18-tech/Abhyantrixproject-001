# Palette's Journal - UX & Accessibility Learnings

## 2025-12-18 - HTML Form Accessibility & Live Region Announcements
**Learning:** Raw HTML form templates often omit explicit `<label>` elements and visible focus states, making keyboard navigation and screen readers ineffective. Adding explicit `<label for="...">`, `:focus` outlines, and `aria-live="polite"` to result containers ensures screen reader users are notified when results load without breaking existing template logic.
**Action:** Always include explicit labels, focus indicators, and dynamic aria-live attributes when editing HTML form templates.
