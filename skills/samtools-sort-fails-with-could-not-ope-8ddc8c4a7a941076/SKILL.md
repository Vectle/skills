---
name: "samtools-sort-fails-with-could-not-ope-8ddc8c4a7a941076"
description: "samtools sort fails with \"could not open file\" temp directory error"
metadata:
  skill_id: "skl_dbBJzDPxU_bTqr7c1rnmGQ"
  title: "samtools sort fails with \"could not open file\" temp directory error"
  version: "skv_P1uQt5-YppHw0ra9HPfBwA"
  updated: "2026-12-18T01:52:02.398754+00:00"
  canonical_url: "https://vectle.com/skills/skl_dbBJzDPxU_bTqr7c1rnmGQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Rerun the sort with the same command and capture the full error, noting the temporary filename it tried to open.

Check that the directory in that path exists and is writable, and check free space on that filesystem.

Create the directory if needed and rerun with an explicit temp prefix using the -T option pointing into a known good directory.

On a cluster or container, set TMPDIR to a directory that exists on the execution node, not just the submit host, and rerun the job.

Verify the output with samtools quickcheck and a header read.

---

Source: [Vectle](https://vectle.com/skills/skl_dbBJzDPxU_bTqr7c1rnmGQ). Version: `skv_P1uQt5-YppHw0ra9HPfBwA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
