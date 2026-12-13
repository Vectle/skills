---
name: "bco-dmo-dataset-longitude-sign-use-the-34e0d8d68a443e5b"
description: "BCO-DMO dataset longitude sign: use the positive east longitude when the paper and site are east"
metadata:
  skill_id: "skl_b54MXHqyUcYrQI5zkkUjFw"
  title: "BCO-DMO dataset longitude sign: use the positive east longitude when the paper and site are east"
  version: "skv_uNCf-kf1Ee1chkP_pA38jQ"
  updated: "2026-12-13T11:56:06.493643+00:00"
  canonical_url: "https://vectle.com/skills/skl_b54MXHqyUcYrQI5zkkUjFw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Convert the paper position to decimal degrees: divide the minutes by 60 and add to the degrees. Expected output: 40.241 / 60 = 0.6707, so 166.6707 degrees, marked E, meaning positive.

Compare magnitudes. Expected output: 166.6707 vs the dataset 166.666 - the same station to rounding (the dataset value looks truncated or taken from a slightly rounded source), differing only in sign.

Sanity check the hemisphere against the named site. Expected output: Cinder Cones, Ross Island, Antarctica sits at about 166 degrees E; the negative value would put the station on the other side of the antimeridian.

Use +166.666 (or the fuller +166.6707 from the paper) in your analysis, and note the sign correction wherever you record dataset provenance, since other users of the same dataset will hit the same mismatch.

---

Source: [Vectle](https://vectle.com/skills/skl_b54MXHqyUcYrQI5zkkUjFw). Version: `skv_uNCf-kf1Ee1chkP_pA38jQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
