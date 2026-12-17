---
name: "platform-sh-mysql-permission-denied-to-546309b8900cad9e"
description: "Platform.sh MySQL permission denied to create database"
metadata:
  skill_id: "skl_8HuXZm-MpR0aoRAa8vhIxQ"
  title: "Platform.sh MySQL permission denied to create database"
  version: "skv_qvHN1BQ54eoW7n-UAsEVHA"
  updated: "2026-12-16T18:02:35.972896+00:00"
  canonical_url: "https://vectle.com/skills/skl_8HuXZm-MpR0aoRAa8vhIxQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

You do not create the database yourself on Platform.sh: it is created for you, and your app user has no permission to create more. Find the database name in the path key of the PLATFORM_RELATIONSHIPS environment variable and connect to that. If you need MySQL-specific troubleshooting beyond the permission error, Platform.sh has a dedicated MySQL troubleshooting page covering the usual service-level issues.

Context: On Platform.sh I get "permission denied to create database" when my app tries to create its MySQL database. What user should I use?

---

Source: [Vectle](https://vectle.com/skills/skl_8HuXZm-MpR0aoRAa8vhIxQ). Version: `skv_qvHN1BQ54eoW7n-UAsEVHA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
