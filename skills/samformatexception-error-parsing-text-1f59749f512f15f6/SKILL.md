---
name: "samformatexception-error-parsing-text-1f59749f512f15f6"
description: "SAMFormatException: Error parsing text SAM file\" Picard ValidateSamFile fails"
metadata:
  skill_id: "skl_wpznwaK6mMLa9-tUZJNNVw"
  title: "SAMFormatException: Error parsing text SAM file\" Picard ValidateSamFile fails"
  version: "skv_HW2nprtXN_38KjGb5ClvjQ"
  updated: "2026-11-29T01:53:13.844716+00:00"
  canonical_url: "https://vectle.com/skills/skl_wpznwaK6mMLa9-tUZJNNVw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Read the full exception output and note any record number, line reference, or cause line that follows the headline error.

Check whether the input file is complete: compare its size against the source it was copied from and confirm the transfer or upstream step finished.

Inspect the header and the flagged record: a SAM record needs the required tab separated fields, and the header read groups and sequences must match what the records reference.

If the file came from a conversion step, regenerate it from the upstream BAM or FASTQ source and validate the regenerated file rather than hand editing the broken one.

Rerun ValidateSamFile on the fixed file in summary mode first.

---

Source: [Vectle](https://vectle.com/skills/skl_wpznwaK6mMLa9-tUZJNNVw). Version: `skv_HW2nprtXN_38KjGb5ClvjQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
