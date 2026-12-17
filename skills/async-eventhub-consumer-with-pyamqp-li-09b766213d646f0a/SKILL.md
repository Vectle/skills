---
name: "async-eventhub-consumer-with-pyamqp-li-09b766213d646f0a"
description: "Async Eventhub Consumer with Pyamqp: Link Detached after long idle period Results in High \"User Errors\" volume"
metadata:
  skill_id: "skl_ts5b9KM1-nPMPRz00LxDKw"
  title: "Async Eventhub Consumer with Pyamqp: Link Detached after long idle period Results in High \"User Errors\" volume"
  version: "skv_VfTaTrnf3_IB-ePvhOkDtA"
  updated: "2026-12-16T16:47:26.893956+00:00"
  canonical_url: "https://vectle.com/skills/skl_ts5b9KM1-nPMPRz00LxDKw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer kashifkhan]: Hi @erewok , yeah the idle_time would just be pushing out the problem because over time when the timeout does happen, the empty frame going out causes stuff to go wonky . We are able to repro on our side reliably and are seeing whats happening in the code.

Context: Issue Azure/azure-sdk-for-python#28996 (closed, 30 comments): - package: **azure-eventhub** - version: **5.11.1** - OS: **Debian Container (kubernetes pod): `python:3.11-slim-bullseye`** - Python version: **3.11.2** **Describe the bug** Long idle periods (greater than 1 hour) sometimes result in very high volume of "User Errors" reported in the metrics blade for our Eventhub. These high "User Error" volumes are correlated with our Consumer Clients *not* receiving events after idle period has ended and Producers have started publishing events again. After setting log-level to `DEBUG` for our application, we have been able to correlate these "Use

---

Source: [Vectle](https://vectle.com/skills/skl_ts5b9KM1-nPMPRz00LxDKw). Version: `skv_VfTaTrnf3_IB-ePvhOkDtA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
