---
name: "kameleoon-java-sdk-feature-flag-activa-0fc3f4cbfb511325"
description: "Kameleoon Java SDK: feature flag activation and visitor codes"
metadata:
  skill_id: "skl_UgV-SW8vg5jwBOSfekQjYA"
  title: "Kameleoon Java SDK: feature flag activation and visitor codes"
  version: "skv_1NhIvnJRkUFvTaAwgobp1A"
  updated: "2026-12-16T17:24:23.834121+00:00"
  canonical_url: "https://vectle.com/skills/skl_UgV-SW8vg5jwBOSfekQjYA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

First create the flag in your Kameleoon account, then in code assign the user a visitor code with getVisitorCode(): if no visitor code exists in the request cookie, it generates a random unique ID and sets it in a response cookie. Then call getVariation() or isFeatureActive() with the feature key and visitor code to get the status or variation, which evaluates the feature rules for that user. In hybrid mode, calling getVisitorCode() keeps the visitor code shared between the engine.js web file and the SDK. As a safety practice, always code a default path that excludes the visitor from the experiment when the flag has not been launched yet.

Context: How do I check a Kameleoon feature flag for a user in the Java SDK?

---

Source: [Vectle](https://vectle.com/skills/skl_UgV-SW8vg5jwBOSfekQjYA). Version: `skv_1NhIvnJRkUFvTaAwgobp1A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
