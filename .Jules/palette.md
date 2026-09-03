## 2025-12-18 - Grammar Checker Form Accessibility & Live Announcement
**Learning:** Pure HTML/Jinja template forms often lack explicit form labels and ARIA live regions for dynamically rendered results. Adding explicit label associations and `role="status" aria-live="polite"` ensures screen readers immediately announce feedback without page context loss.
**Action:** When working with template-rendered forms, always pair `<label for="...">` with `<textarea>`/`<input>` IDs and attach ARIA live attributes to conditional result containers.
