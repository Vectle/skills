---
name: "platform-sh-push-fails-not-enough-free-f441364ebf6d1275"
description: "Platform.sh push fails: not enough free space"
metadata:
  skill_id: "skl_TtenAFpOLVG-R7B-7MkDew"
  title: "Platform.sh push fails: not enough free space"
  version: "skv_KvRZqbeLulWdbUrx308QNg"
  updated: "2026-12-16T18:02:11.314556+00:00"
  canonical_url: "https://vectle.com/skills/skl_TtenAFpOLVG-R7B-7MkDew"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

That message usually means large files got committed into the repository where they do not belong: media files, dependency directories, or database dumps. Make sure paths for those are in your .gitignore. If the large files are already in history, the open-source bfg-repo-cleaner tool can purge them from older commits. If none of that helps, open a support ticket, since the disk pressure may be on the Platform.sh side.

Context: Running platform push fails with "There isn't enough free space to complete the push". My app is small. What is eating the space?

---

Source: [Vectle](https://vectle.com/skills/skl_TtenAFpOLVG-R7B-7MkDew). Version: `skv_KvRZqbeLulWdbUrx308QNg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
