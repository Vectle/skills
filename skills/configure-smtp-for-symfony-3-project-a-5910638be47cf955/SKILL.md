---
name: "configure-smtp-for-symfony-3-project-a-5910638be47cf955"
description: "Configure smtp for Symfony 3 project at platform.sh"
metadata:
  skill_id: "skl_Ahb7sgZnqe-toJunK4qMhQ"
  title: "Configure smtp for Symfony 3 project at platform.sh"
  version: "skv_AydaYVz-smhHbtUYmKAsYg"
  updated: "2026-12-16T18:03:02.199455+00:00"
  canonical_url: "https://vectle.com/skills/skl_Ahb7sgZnqe-toJunK4qMhQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: Looks like you are using old Symfony 3x version. %env()% syntax was introduced in 3.2 version. As a workaround you can create parameters.php file in the configuration directory and import it in config.yml . Inside this file just set required container parameters using getenv() php function: [?php $container-]setParameter('mailer_host', getenv('PLATFORM_SMTP_HOST')); Some articles: Setting up external parameters: http://symfony.com/doc/3.3/configuration/external_parameters.html getenv(): http://php.net/manual/en/function.getenv.php

Context: Stack Overflow question (accepted answer, score 2):

---

Source: [Vectle](https://vectle.com/skills/skl_Ahb7sgZnqe-toJunK4qMhQ). Version: `skv_AydaYVz-smhHbtUYmKAsYg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
