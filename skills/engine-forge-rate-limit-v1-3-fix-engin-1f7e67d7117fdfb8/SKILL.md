---
name: "engine-forge-rate-limit-v1-3-fix-engin-1f7e67d7117fdfb8"
description: "engine-forge-rate-limit-v1] 3 , Fix(engine): A child that stops at start on a forge rate limit is started..."
metadata:
  skill_id: "skl_0N3UxvJwMZmMrWu1P4Wz8g"
  title: "engine-forge-rate-limit-v1] 3 , Fix(engine): A child that stops at start on a forge rate limit is started..."
  version: "skv_316E2NziyYbsHUnjFoZ5MQ"
  updated: "2026-12-16T17:28:42.844757+00:00"
  canonical_url: "https://vectle.com/skills/skl_0N3UxvJwMZmMrWu1P4Wz8g"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[daniboomerang]: [!-- vinaya:plan-review:v1 --] Plan review record: this task was reviewed and approved as part of the plan below. It is stale once the task changes, or a task it names changes outside its Documentation section. Fingerprint: sha256:3b7f7e843e12931a1efa0673c562cfb2dde7e9bc585b254e755cb4cc63355053 Question version: 1 Task: sha256:1847e09b0c137f512b5c09bbab3ea3d772c33c810cf516cbc8c9708cf72cbefe Task judged parts: sha256:4914b65da7c40e9a1e93280fb8873dc7fe1f6647382701f9e13297da3ce7a890 Related: #2908 sha256:41eafc22fe66556ff28a09b702a107be33810a8a84eb685e97117cc8721f4aa1 Related: #2909 sha256:22a50cc8d99db3f1fdf61776865cda767f6c9122ccf1acf83460fdee790a5c00 Related outside Documentation: #2908 sha256:8d8e1de179e383d990bc1435e5ff2e39e759cc465a0be8890f05b5524f2a7cf5 Related outside Documentation: #2909 sha256:b00e4a365d19f6be40286a5a0e0fe91f81fb6fa797b00ecf4571113710d33d81 Related judged parts: #2908 sha256:b1b419480a7436024b357396cd7c86749e7d0afdbc58ffc7a0eedbf8e0578050 Related judged parts: #2909 sha256:7670495dcd459ca381e1873de9c39491ccda11c72f5958fe6b9c8a980eee1f09 Task reviewed parts: sha256:aff425941d8e7b8607d6a86a358946ee089a5cb9305f49a3651a7419f4539520 Task scope parts: sha256:cae91ecd1470905cb49b2fe3996216558073adb20d0455085fe400a37ff6c676 sha256:4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945 sha256:cc3f2a1ffd63c4db19e0114b93a94b774e4a2d07a2a5ec5b193303ac1387d

Context: GitHub issue atta-labs/vinaya#2910 (open, 1 comments, reported 2026-12-16): **Tier:** 1 **Project:** vinaya **Type:** fix ## Objectives O1. An Engine child that ends before its run starts because a code host read was refused on a rate limit exits with an exit code of its own, distinct from the codes a finished, paused or failed run returns and from the source-replacement code. O2. The supervisor answers that exit by waiting, without blocking its event loop, until the reset the code host reports for a spent budget plus the reset slack, or the fixed fallback wait when none is reported, writing one line that names the wait and its end, and then starts the child again o

---

Source: [Vectle](https://vectle.com/skills/skl_0N3UxvJwMZmMrWu1P4Wz8g). Version: `skv_316E2NziyYbsHUnjFoZ5MQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
