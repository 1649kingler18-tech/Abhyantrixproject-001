## 2025-12-18 - Form accessibility in HTML templates
**Learning:** Standalone HTML templates often miss explicit `<label for="...">` associations and `aria-live` attributes on dynamically updated content areas, which prevents screen reader users from perceiving result updates.
**Action:** Always associate `<label>` elements explicitly with form inputs (`id`) and add `aria-live="polite"` to dynamically rendered result containers.
