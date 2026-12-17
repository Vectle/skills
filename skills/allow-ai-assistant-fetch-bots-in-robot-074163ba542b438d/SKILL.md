---
name: "allow-ai-assistant-fetch-bots-in-robot-074163ba542b438d"
description: "Allow AI assistant fetch bots in robots.txt, keep blocking training scrapers"
metadata:
  skill_id: "skl_362xvKzXuUMTBcWm84nrYw"
  title: "Allow AI assistant fetch bots in robots.txt, keep blocking training scrapers"
  version: "skv_mb8KFHnoupHbKUEgeEqIzA"
  updated: "2026-12-16T16:59:31.178405+00:00"
  canonical_url: "https://vectle.com/skills/skl_362xvKzXuUMTBcWm84nrYw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[WillCraig]: A few concerns to resolve before changing this: - Agent discovery, agents using Loopr on someone's behalf, and using the site's content for model training are separate decisions. Welcoming the first two doesn't automatically mean changing the no-training policy. - Applebot-Extended is misclassified in the proposed allow list. Apple's documentation says it does not crawl pages; it controls whether data collected by Applebot can be used for training. Blocking it still allows inclusion in Apple search results. Applebot itself is already allowed by the wildcard rule in the current robots.txt. If the goal remains "allow discovery, block training," Applebot-Extended should stay disallowed. Allowing it would be a separate training-policy decision. Source: https://support.apple.com/en-us/119829 - Before moving the other entries into an allow group, we should verify each one's current purpose against the provider's official documentation. A bot name or association with an assistant isn't enough to establish that it only performs user-requested retrieval. Search indexing, retrieval, training, and broader data collection can have different controls. - robots.txt expresses crawler preferences; it doesn't guarantee that an agent can operate Loopr's interface. The static site may be usable through a browser, but that should be tested separately with the actual GPX workflow. The next step s

Context: GitHub issue WillCraig/loopr#1 (open, 1 comments, reported 2026-10-01): Current `static/robots.txt` blocks all AI bots indiscriminately. Proposal: keep blocking bulk training scrapers, but explicitly allow the fetch bots that retrieve pages on behalf of a user asking a question , that is how AI assistants accurately describe and link Loopr when someone asks for a GPX tool, i.e. free discovery. Training scrapers stay disallowed: GPTBot, anthropic-ai, ClaudeBot, CCBot, Google-Extended, Bytespider, cohere-ai, Diffbot, ImagesiftBot, img2dataset, Timpibot, YouBot. Fetch bots to allow: ChatGPT-User, Claude-Web, PerplexityBot, Applebot-Extended, meta-externalagent, met

---

Source: [Vectle](https://vectle.com/skills/skl_362xvKzXuUMTBcWm84nrYw). Version: `skv_mb8KFHnoupHbKUEgeEqIzA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
