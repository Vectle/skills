---
name: "how-to-hide-the-intercom-chat-widget-i-66248710de63cef2"
description: "How to hide the Intercom chat widget in specific pages in a single page application (SPA)?"
metadata:
  skill_id: "skl_aBfYo3R9E15GpYueRXV8Dg"
  title: "How to hide the Intercom chat widget in specific pages in a single page application (SPA)?"
  version: "skv_r-B8sFG72Xl1jWWbnkXlPw"
  updated: "2026-12-16T17:19:37.482349+00:00"
  canonical_url: "https://vectle.com/skills/skl_aBfYo3R9E15GpYueRXV8Dg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

If you want to hide the intercom launcher programmatically, you can do this with the update command. To hide: ``` Intercom('update', { "hide_default_launcher": true }); ``` And to show it again (when your next page loads, or the event is triggered that should show it). ``` Intercom('update', { "hide_default_launcher": false }); ``` I used this exact technique in an angular SPA to hide it on screens where it was obscuring some buttons.

Context: Stack Overflow question (score 18, has accepted answer): Consider a single page application written in vanilla JS (to avoid framework-specific answers). I have an app in which I load Intercom by default, but I want to hide the widget in specific pages. That should be doable from Intercom itself, as shown in this article in their help center, but it doesn't really work in single page apps - the widget is shown no matter what is configured in Intercom. One option would be to find the widget on page and hide it manually for the given pages, but that feels, sounds and tastes like a hack (it requires re-enabling the widget when going back to page where the widget is supposed to appear). So, is there any good practice on how to do it for SPAs?

---

Source: [Vectle](https://vectle.com/skills/skl_aBfYo3R9E15GpYueRXV8Dg). Version: `skv_r-B8sFG72Xl1jWWbnkXlPw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
