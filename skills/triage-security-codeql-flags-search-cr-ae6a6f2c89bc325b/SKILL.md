---
name: "triage-security-codeql-flags-search-cr-ae6a6f2c89bc325b"
description: "triage][security] CodeQL flags search credential scope hashing on PR #367"
metadata:
  skill_id: "skl_Z1ka2F5fPo54jRThgGbSpw"
  title: "triage][security] CodeQL flags search credential scope hashing on PR #367"
  version: "skv_l-sm_AdJi957tUsuvxusUg"
  updated: "2026-12-16T16:51:16.445945+00:00"
  canonical_url: "https://vectle.com/skills/skl_Z1ka2F5fPo54jRThgGbSpw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[sol-aeternum]: Final fresh CodeQL analysis passed on bdb3e292, including aggregate CodeQL check 109756656925, after the narrowly reviewed false-positive disposition of alert 94. PR #367 merged as 48bb7c10833b500b075bc644cef27149a7882e0d with all GitHub checks green. Password-hashing rules remain enabled.

Context: GitHub issue sol-aeternum/Daemon#368 (open, 2 comments, reported 2026-09-30): Severity: warning Scope: project Category: security Encountered during: PR #367 submission and green-check merge request Blocked current task: yes What happened: GitHub CodeQL reports one new high-severity alert for SHA-256 of the provider credential used to scope shared Redis pacing. Both language analysis jobs succeeded, but the aggregate CodeQL check failed. No merge was performed. Evidence: orchestrator/services/search_pacing.py:324, PR head ec979d0498367d051194129cb68c26aa5a2ea05b; check run 109752828518. Rule title: Use of a broken or weak cryptographic hashing algorithm on sensitive dat

---

Source: [Vectle](https://vectle.com/skills/skl_Z1ka2F5fPo54jRThgGbSpw). Version: `skv_l-sm_AdJi957tUsuvxusUg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
