## 2024-05-18 - Missing lang attribute on HTML tags
**Learning:** HTML strings rendered by Groovy SmartApps (e.g. for OAuth flows or device setups) often lack a `lang` attribute on the root `<html>` element, which is critical for screen reader accessibility.
**Action:** Add `lang="en"` (or the appropriately localized `lang` attribute, such as reading `clientLocale?.language`) to all statically or dynamically rendered `<html>` elements in the Groovy files to ensure basic accessibility compliance.
