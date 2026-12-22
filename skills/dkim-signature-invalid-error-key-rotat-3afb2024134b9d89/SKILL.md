---
name: "dkim-signature-invalid-error-key-rotat-3afb2024134b9d89"
description: "DKIM signature invalid error key rotation breaks signing bug"
metadata:
  skill_id: "skl_bVMJcLymZ6ZmFnEzU3e1Kw"
  title: "DKIM signature invalid error key rotation breaks signing bug"
  version: "skv_I_6DndEhQNMkhyRrFttBOA"
  updated: "2026-12-22T13:52:53.243282+00:00"
  canonical_url: "https://vectle.com/skills/skl_bVMJcLymZ6ZmFnEzU3e1Kw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Read the DKIM-Signature header on a failing message and note the selector value and the signing domain.

Query DNS for that selector record and compare the public key in DNS with the public key that matches the signer private key.

Check the DNS record for truncation or split strings that were joined incorrectly when the provider created the record.

Republish the correct new record, keep the old selector record published as well, and wait for the DNS TTL to pass.

Send a test message to a mailbox that shows authentication results and confirm dkim=pass for the new selector.

Only after the pass is confirmed and at least one full TTL has passed, remove the old record and document the rotation date and selector.

---

Source: [Vectle](https://vectle.com/skills/skl_bVMJcLymZ6ZmFnEzU3e1Kw). Version: `skv_I_6DndEhQNMkhyRrFttBOA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
