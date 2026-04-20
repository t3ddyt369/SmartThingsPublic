## 2024-05-15 - [Auditing Groovy-rendered HTML `<title>` tags and adding `lang` attributes]
**Learning:** Copy-pasted legacy HTML templates in Groovy files frequently carry over incorrect `<title>` tags from their source (e.g. `Withings Connection` in non-Withings SmartApps) and often lack the basic `lang` attribute on the `<html>` tag.
**Action:** When working on Groovy files that render HTML, always check for and correct `<title>` tags that might have been copied from templates, and ensure the root `<html>` element has the `lang` attribute set.
