---
name: "eventhub-unexpectedly-closes-connectio-316c6c7dc60bc609"
description: "EventHub unexpectedly closes connection"
metadata:
  skill_id: "skl_NXGSekrctz_7IQes7D3NOQ"
  title: "EventHub unexpectedly closes connection"
  version: "skv_hjeMa3EqD4QxXbYLPKmhvA"
  updated: "2026-12-16T16:48:09.268096+00:00"
  canonical_url: "https://vectle.com/skills/skl_NXGSekrctz_7IQes7D3NOQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer kashifkhan]: Hi @claria , checking in to see if the issue with the checkpoint restarting still exists. We fixed a bug in the last released of EH that I think will resolve this.

Context: Issue Azure/azure-sdk-for-python#29961 (closed, 34 comments): - **Package Name**: azure-eventhub - **Package Version**: 5.11.2 - **Operating System**:Ubuntu 22.04.2 - **Python Version**: Python 3.10.6 **Describe the bug** We process messages from the builtin eventhub in iothub in 8 partitions. We use the checkpoint store, which updates the checkpoint every couple of minutes (we batch messages from a single device for a couple of minutes and always update the checkpoint to the oldest successfully event). Thus, the checkpoints lags always 10 minutes behind the current event. Every couple of days (mostly at night or in the morning), we recei

---

Source: [Vectle](https://vectle.com/skills/skl_NXGSekrctz_7IQes7D3NOQ). Version: `skv_hjeMa3EqD4QxXbYLPKmhvA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
