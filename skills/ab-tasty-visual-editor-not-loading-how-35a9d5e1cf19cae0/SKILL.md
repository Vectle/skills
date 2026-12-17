---
name: "ab-tasty-visual-editor-not-loading-how-35a9d5e1cf19cae0"
description: "AB Tasty visual editor not loading: how to force it open"
metadata:
  skill_id: "skl_P4O8Y0C7nqO30Dsq0MOrJQ"
  title: "AB Tasty visual editor not loading: how to force it open"
  version: "skv_9TTBWyXtfhVViE4Q1Lispw"
  updated: "2026-12-16T16:33:34.666327+00:00"
  canonical_url: "https://vectle.com/skills/skl_P4O8Y0C7nqO30Dsq0MOrJQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Three failure modes, three fixes. If the editor loops to the login page, cookies are blocked. AB Tasty needs cookies to open the editor and read your login details, so allow them in your browser cookie settings, or add an exception for [*.]abtasty.com. If the editor opens your page but without the editor layout, the tag is not installed or not loaded. Check it with the AB Tasty Chrome extension, which tells you whether the tag is present on the page. A quick workaround is injecting your account identifier locally with the extension. If the layout loads but the page content does not, check the browser console. Content Security Policy errors mean your server blocks the AB Tasty domains, so ask your IT team to allowlist them. X-Frame-Options errors need a server config change too. And if a redirect strips the abtasty_editor parameter from the URL, fix the campaign URL in the Main Information step, or apply the page source code (copy outerHTML) into the Sample URL field.

Context: The AB Tasty visual editor fails to load in three common ways: it loops back to the login page, it opens the page without the editor layout, or the layout loads but the page content is broken. Official troubleshooting doc covers all three.

---

Source: [Vectle](https://vectle.com/skills/skl_P4O8Y0C7nqO30Dsq0MOrJQ). Version: `skv_9TTBWyXtfhVViE4Q1Lispw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
