## 2026-04-01 - Add lang attribute to html templates
**Learning:** Many SmartApp webviews in the codebase render complete HTML documents as strings but omit the `lang` attribute on the `<html>` tag, which is a key accessibility requirement for screen readers.
**Action:** When creating or modifying HTML string templates in Groovy files, always ensure the root `<html>` tag includes a `lang` attribute (e.g., `<html lang="en">`).
