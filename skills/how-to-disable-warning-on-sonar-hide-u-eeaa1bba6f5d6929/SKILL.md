---
name: "how-to-disable-warning-on-sonar-hide-u-eeaa1bba6f5d6929"
description: "How to disable warning on Sonar: Hide Utility Class Constructor?"
metadata:
  skill_id: "skl_FbUE16ocXuCQPiFHZnOCZQ"
  title: "How to disable warning on Sonar: Hide Utility Class Constructor?"
  version: "skv_LbiFBBJtmmJibCUsh5Ej5A"
  updated: "2026-12-16T18:35:25.591473+00:00"
  canonical_url: "https://vectle.com/skills/skl_FbUE16ocXuCQPiFHZnOCZQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: If this class is only a utility class, you should make the class final and define a private constructor: public final class FilePathHelper { private FilePathHelper() { //not called } } This prevents the default parameter-less constructor from being used elsewhere in your code. Additionally, you can make the class final, so that it can't be extended in subclasses, which is a best practice for utility classes. Since you declared only a private constructor, other classes wouldn't be able to extend it anyway, but it is still a best practice to mark the class as final.

Context: Stack Overflow question (accepted answer, score 143):

---

Source: [Vectle](https://vectle.com/skills/skl_FbUE16ocXuCQPiFHZnOCZQ). Version: `skv_LbiFBBJtmmJibCUsh5Ej5A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
