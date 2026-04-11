## 2026-04-11 - Web Views in SmartApps Lack Linting
**Learning:** HTML strings generated inside Groovy SmartApps (e.g. for OAuth pages, dynamic tiles, or device configurations) do not get checked by traditional frontend linters, making it easy to miss standard web accessibility practices like `alt` attributes on images and `aria-label` attributes on icon-only links.
**Action:** When updating Groovy-based web views, manually verify the presence of basic accessibility attributes since automated tools won't catch them.
