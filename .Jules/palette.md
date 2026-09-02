# Palette's Journal - Critical UX & Accessibility Learnings

This journal records critical UX and accessibility learnings specific to this application.

## 2025-09-02 - Form Labels and Keyboard Focus Outlines in Plain HTML Templates
**Learning:** Legacy HTML/Jinja templates often omit `<label>` tags and focus-visible indicators, making them difficult to navigate for screen reader and keyboard-only users.
**Action:** Always verify form inputs have explicit `<label for="...">` associations and `focus-visible` outline styles for active focus navigation.
