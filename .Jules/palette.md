## 2023-10-24 - HTML Lang Accessibility in Groovy String Interpolations
**Learning:** SmartApps and DTHs generating static HTML directly in Groovy code (using """ triple strings) are easily overlooked by standard tools but are vital for screen reader usability. The lack of standard HTML templates in this repo leads to widespread copy-pasted layout issues, such as missing `<html lang="en">`.
**Action:** When working in Groovy repositories rendering HTML manually, broadly search for `<html>` strings and update them uniformly to `<html lang="...">` for accessibility consistency.

## 2023-10-24 - Misleading Page Titles from Legacy Templates
**Learning:** App titles rendered in Groovy generated OAuth web-views often suffer from copy-paste inheritance bugs, causing users to see misleading titles like 'Withings Connection' during unrelated app authorizations (e.g., Rachio, Life360).
**Action:** Always cross-reference rendered page `<title>` tags against the target App Name when reviewing UX/A11y, as they are essential screen-reader signposts.
