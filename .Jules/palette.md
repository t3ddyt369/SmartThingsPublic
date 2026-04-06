## 2024-05-24 - Accessibility in Embedded Groovy HTML
**Learning:** In SmartThings SmartApps, HTML connection status pages are often generated directly as embedded Groovy strings. These simple pages frequently lack basic accessibility attributes like `<html lang="en">` and `alt` tags on images since they are not built with modern front-end frameworks.
**Action:** When updating Groovy-based webviews, use global search for `<html>` and `<img>` tags in `.groovy` files to proactively ensure they meet base WCAG accessibility standards.
