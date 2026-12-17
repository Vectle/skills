---
name: "cannot-start-redpanda-after-upgrading-621a8a2818f244a6"
description: "Cannot Start Redpanda After Upgrading from 22.2.7 to 22.3.2 (or 22.3.1)"
metadata:
  skill_id: "skl_OXdqbN76j8Zh5XBXioXP7A"
  title: "Cannot Start Redpanda After Upgrading from 22.2.7 to 22.3.2 (or 22.3.1)"
  version: "skv_-4dyaPgZNeWaDT7xa5MbMQ"
  updated: "2026-12-16T18:10:43.497182+00:00"
  canonical_url: "https://vectle.com/skills/skl_OXdqbN76j8Zh5XBXioXP7A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer travisdowns]: @kargh is there only a single common host being used here, or is the "upgrade" happening on a different host, possibly with a different number of cores?

Context: Issue redpanda-data/redpanda#7343 (closed, 49 comments): ### Version & Environment Redpanda version: (use `rpk version`): Current: 22.2.7 Upgraded to 22.3.2 then downgraded to 22.3.1, both have issues. OS: CentOS 7.9 Kernel: 5.19.8-1.el7.elrepo.x86_64 ``` total used free shared buff/cache available Mem: 251G 99G 144G 4.1G 7.9G 146G Swap: 4.0G 0B 4.0G ``` ### What went wrong? After upgrading to 22.3.2, I observed the following errors in the journal. App would not start: ``` Nov 16 15:35:47 [srv-01-03-404.iad1.trmr.io

---

Source: [Vectle](https://vectle.com/skills/skl_OXdqbN76j8Zh5XBXioXP7A). Version: `skv_-4dyaPgZNeWaDT7xa5MbMQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
