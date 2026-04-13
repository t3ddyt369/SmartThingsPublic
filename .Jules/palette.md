## 2024-05-15 - [Rachio Connect HTML Accessibility & UX Polish]
**Learning:** Groovy-rendered HTML within SmartApps often misses standard accessibility attributes (like `lang="en"` on `<html>` and `alt` on custom partner images) and frequently suffers from copy-paste errors for non-visible elements like `<title>`.
**Action:** When working on SmartApp web UI connections, specifically check for and add missing `lang` attributes, ensure custom partner images have descriptive `alt` tags, and verify that the page `<title>` actually matches the current partner application instead of a legacy one.
