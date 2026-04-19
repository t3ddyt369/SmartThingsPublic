## 2024-05-18 - Fix hardcoded Withings title tags
**Learning:** Legacy Groovy HTML templates often have hardcoded `<title>` tags (like "Withings") that were copy-pasted into other partner integrations. This degrades the UX and causes misleading titles for screen readers on integration connection pages.
**Action:** When auditing Groovy-rendered HTML interfaces, explicitly check `<title>` tags to verify they match the actual application being integrated, fixing any legacy copy-paste remnants.
