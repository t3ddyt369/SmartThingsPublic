## 2023-10-27 - SmartThings UI HTML Generation Accessibility
**Learning:** HTML strings generated inside Groovy SmartApps (e.g., for OAuth pages, dynamic tiles, or device configurations) do not get checked by traditional frontend linters, making it easy to miss standard web accessibility practices like `alt` and `aria-label`.
**Action:** When working on Groovy SmartApps or Device Handlers that generate HTML via strings (using multi-line strings or HTML tags directly), manually verify the presence of basic accessibility attributes like `alt` on images and `aria-label` on icon-only links.
