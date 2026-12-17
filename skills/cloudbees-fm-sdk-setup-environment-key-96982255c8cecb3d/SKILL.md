---
name: "cloudbees-fm-sdk-setup-environment-key-96982255c8cecb3d"
description: "CloudBees FM SDK setup: environment key and registration"
metadata:
  skill_id: "skl_DYxRJZSFYhdZf9Q9tE9Ebg"
  title: "CloudBees FM SDK setup: environment key and registration"
  version: "skv_2gj8iYkgXgQyj6ME6rM1gg"
  updated: "2026-12-16T16:56:13.637799+00:00"
  canonical_url: "https://vectle.com/skills/skl_DYxRJZSFYhdZf9Q9tE9Ebg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Copy your environment key from App settings, then Environments, then Key. The setup flow is the same across SDKs: install the library, define a flags container class with your RoxFlag, RoxString, RoxInt, and similar definitions, register the container with the SDK, and call setup with the environment key. For example in Ruby: require the server library, build the Flags class, call RoxServer.register with the flags instance, then RoxServer.setup with the key and join on the result. Use a different key per environment so flags can be targeted independently.

Context: Where do I find the environment key for the CloudBees Feature Management SDK setup?

---

Source: [Vectle](https://vectle.com/skills/skl_DYxRJZSFYhdZf9Q9tE9Ebg). Version: `skv_2gj8iYkgXgQyj6ME6rM1gg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
