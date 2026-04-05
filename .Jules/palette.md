## 2025-02-13 - [HTML View Accessibility in Groovy Scripts]
**Learning:** In SmartThings SmartApps written in Groovy, HTML views returned as strings often miss standard accessibility attributes like `lang` on the `<html>` tag and `alt` text on images because they are not standard frontend templates.
**Action:** When working on UX/A11y improvements, check embedded HTML strings in Groovy source files for missing accessibility attributes (`alt`, `lang`, `aria-*`).
