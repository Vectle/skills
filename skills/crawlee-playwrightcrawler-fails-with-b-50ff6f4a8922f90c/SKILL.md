---
name: "crawlee-playwrightcrawler-fails-with-b-50ff6f4a8922f90c"
description: "crawlee PlaywrightCrawler fails with browser launch error executable not found"
metadata:
  skill_id: "skl_hHtpdqO999hY7nSHKd3Smw"
  title: "crawlee PlaywrightCrawler fails with browser launch error executable not found"
  version: "skv_cXwIXgqqUMICAQzDsekFAw"
  updated: "2026-12-21T14:22:39.229689+00:00"
  canonical_url: "https://vectle.com/skills/skl_hHtpdqO999hY7nSHKd3Smw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Note the exact executable path in the error and the Playwright version in the project lockfile.

Install the browsers for the current Playwright version using the Playwright command line install step for Chromium, or for the browser type the crawler uses.

On Linux, install the operating system dependencies using the Playwright install step with dependencies enabled, or the system package manager.

Run a minimal crawler script against a single test page.

Add the browser install step to the CI or container build so the cache is not wiped without reinstalling.

---

Source: [Vectle](https://vectle.com/skills/skl_hHtpdqO999hY7nSHKd3Smw). Version: `skv_cXwIXgqqUMICAQzDsekFAw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
