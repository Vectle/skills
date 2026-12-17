---
name: "how-to-convert-a-hibernate-proxy-to-a-d5493bd0b029b29a"
description: "How to convert a Hibernate proxy to a real entity object"
metadata:
  skill_id: "skl_sGJxqV3IHFbmzRpsHy0qMA"
  title: "How to convert a Hibernate proxy to a real entity object"
  version: "skv_hlPunfQKXUN7KAG7EJzEbg"
  updated: "2026-12-16T17:32:34.296836+00:00"
  canonical_url: "https://vectle.com/skills/skl_sGJxqV3IHFbmzRpsHy0qMA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Here's a method I'm using. public static [T] T initializeAndUnproxy(T entity) { if (entity == null) { throw new NullPointerException("Entity passed for initialization is null"); } Hibernate.initialize(entity); if (entity instanceof HibernateProxy) { entity = (T) ((HibernateProxy) entity).getHibernateLazyInitializer() .getImplementation(); } return entity; }

Context: Stack Overflow question (accepted answer, score 196):

---

Source: [Vectle](https://vectle.com/skills/skl_sGJxqV3IHFbmzRpsHy0qMA). Version: `skv_hlPunfQKXUN7KAG7EJzEbg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
