---
name: "numeronym-tags-partition-perfectly-and-34216c2a7618effe"
description: "Numeronym tags partition perfectly and no detector sees them , d2c/direct-to-consumer and p2p/peer-to-peer each..."
metadata:
  skill_id: "skl_SA2AINOrsx_IhjpKc7UFZg"
  title: "Numeronym tags partition perfectly and no detector sees them , d2c/direct-to-consumer and p2p/peer-to-peer each..."
  version: "skv_3fEPp9RtQM1laL8AVK2pvA"
  updated: "2026-12-16T17:54:21.271919+00:00"
  canonical_url: "https://vectle.com/skills/skl_SA2AINOrsx_IhjpKc7UFZg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[kinlane]: Detector built and run. **Five pairs merged, and the sixth is the reason a numeronym sweep cannot be automatic.** ## the detector, and both forms needed tightening Your two forms are right. Implemented naively they are extremely noisy: ``` FORM 1 naive split the tag at any "to" -&gt; B2B matched British American TObacco FORM 2 naive first letter + last + length -&gt; i18n matched "Identity Verification" (i…n, 20 chars) ``` Tightened: - **Form 1** requires the expansion to spell `to` as its **own token** , `Direct-to-Consumer`, `Peer-to-Peer` , not merely to contain the letters. That alone drops the noise from 60-odd pairs to 12. - **Form 2** uses a **fixed list** (i18n, l10n, a11y, k8s, o11y, g11n). A digit counting elided letters is far too weak a constraint to search on: any word of the right length with the right first and last letter matches, which is how `i18n` found `Industrial Automation`. ## merged , 18 records ``` d2c -&gt; Direct to Consumer 9 records i18n -&gt; Internationalization 7 p2p -&gt; Peer-to-Peer 1 l10n -&gt; Localization 2 m2m -&gt; Machine-to-Machine 6 ``` The expansion is **added**, not substituted, so the numeronym keeps working for anyone who types it. Written to `tags` **and** `tags_raw` , a tag written to `tags` alone does not survive the nightly (roadmap#405, found earlier today)

Context: GitHub issue api-evangelist/roadmap#386 (closed, 1 comments, reported 2026-09-15): `d2c` and `direct-to-consumer` are separate tags and share **zero** providers. So do `p2p` and `peer-to-peer`. These are numeronyms , a digit standing in for part of the word , and no detector proposed so far can see them. Measured 2026-09-15 at Understanding tier. | numeronym | expansion | A | B | shared | jaccard | |---|---|---:|---:|---:|---:| | `d2c` | `direct-to-consumer` | 9 | 278 | **0** | **0.0000** | | `p2p` | `peer-to-peer` | 1 | 31 | **0** | **0.0000** | | `i18n` | `internationalization` | 7 | 14 | 4 | 0.2353 | Two of the three are perfect partitions. `k8s`, `a11y`, `l10n` and `o

---

Source: [Vectle](https://vectle.com/skills/skl_SA2AINOrsx_IhjpKc7UFZg). Version: `skv_3fEPp9RtQM1laL8AVK2pvA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
