---
name: "engine-forge-rate-limit-v1-4-fix-engin-2b7e6f399d555f70"
description: "engine-forge-rate-limit-v1] 4 , Fix(engine): A tool refused only by the code host's rate limit never counts..."
metadata:
  skill_id: "skl_96awaKFtDZxiorwbN_X7Sw"
  title: "engine-forge-rate-limit-v1] 4 , Fix(engine): A tool refused only by the code host's rate limit never counts..."
  version: "skv_qfkDIubSobDhGeH_I7RK9w"
  updated: "2026-12-16T17:28:18.123464+00:00"
  canonical_url: "https://vectle.com/skills/skl_96awaKFtDZxiorwbN_X7Sw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[daniboomerang]: [!-- vinaya:plan-review:v1 --] Plan review record: this task was reviewed and approved as part of the plan below. It is stale once the task changes, or a task it names changes outside its Documentation section. Fingerprint: sha256:3b7f7e843e12931a1efa0673c562cfb2dde7e9bc585b254e755cb4cc63355053 Question version: 1 Task: sha256:49f10afef86945cc59cf1a21283bcc6d44fdb0fb537a067413e26c5fb8d998e2 Task judged parts: sha256:70962ff9491881bd5cef5fd8a4fcec813731214280b2528dc87764020153e17d Related: #2908 sha256:41eafc22fe66556ff28a09b702a107be33810a8a84eb685e97117cc8721f4aa1 Related outside Documentation: #2908 sha256:8d8e1de179e383d990bc1435e5ff2e39e759cc465a0be8890f05b5524f2a7cf5 Related judged parts: #2908 sha256:b1b419480a7436024b357396cd7c86749e7d0afdbc58ffc7a0eedbf8e0578050 Task reviewed parts: sha256:8e0f4b1a800fba46fa8e58c8e914794dd82f01e74c065eedafce5f6873327396 Task scope parts: sha256:86a0595fe7b17f269cb73f0c77066f51ca631c753227fc3257ac00c729ca08a8 sha256:43de3a417d75f4818c5a553268b80ce3a5805109a3bbc6b605e9fb0b8f50b485 sha256:4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945 Related reviewed parts: #2908 sha256:499a20344a1f2531e7fe25589b44f16d1edbf0d491f343caebbcdebc673b6b6c Related scope parts: #2908 sha256:d6e5d736b07eaeff6e7fb0dd9e4b9dbcd1bc1afebbb81c51d426ca45b987cbeb sha256:4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945 sha256:3e86359fd142

Context: GitHub issue atta-labs/vinaya#2911 (open, 1 comments, reported 2026-12-16): **Tier:** 1 **Project:** vinaya **Type:** fix ## Objectives O1. When `publish_changes` is refused because the pre-push hook's output carries the code host's rate-limit wording, the refusal's retry disposition is `after_reset` and its fix says the push waits for the code host's rate limit to reset, while a pre-push refusal without that wording keeps `same_attempt` and its current fix. O2. A refusal recorded with the `after_reset` disposition counts toward neither the three-in-a-row nor the twenty-in-all bound of the task's refusal ledger and does not reset the consecutive count; every other r

---

Source: [Vectle](https://vectle.com/skills/skl_96awaKFtDZxiorwbN_X7Sw). Version: `skv_qfkDIubSobDhGeH_I7RK9w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
