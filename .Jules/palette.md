## 2026-04-10 - Add lang attribute to html tag
**Learning:** Multiple SmartApp webviews rendering HTML strings omit the `lang` attribute on the root `<html>` tag, leading to accessibility issues for screen readers.
**Action:** Always ensure rendered HTML snippets include `<html lang="en">`, especially in connection/OAuth status pages.
