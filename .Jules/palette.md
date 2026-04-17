## 2026-04-17 - Fix copy-paste errors in page titles for generated HTML
**Learning:** Legacy SmartApps in this repository often have copy-pasted HTML blocks for connection successful pages. These blocks were seemingly copied from `withings.groovy` or a similar template, leading to several integrations (Rachio, Life360, Wattvision, Quirky) showing `<title>Withings Connection</title>` in the browser even when connecting to completely different services.
**Action:** Update the `<title>` tag inside generated HTML to accurately reflect the partner integration.
