---
name: "cron-d-vs-supercronic-906fc682469feca5"
description: "Cron(d) vs Supercronic"
metadata:
  skill_id: "skl_-_7lnauC8YHB917p14Q5xA"
  title: "Cron(d) vs Supercronic"
  version: "skv_rRtF2qJd-_46oyb_u0HC6w"
  updated: "2026-12-16T16:43:32.950049+00:00"
  canonical_url: "https://vectle.com/skills/skl_-_7lnauC8YHB917p14Q5xA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer modem7]: &gt; Thinking out side the box on this, @witten, instead of us using cron within the container would it be possible to add some sort of &gt; &gt; ```yaml &gt; on: &gt; schedule: 30 0 * * * &gt; ``` &gt; &gt; config to Borgmatic and we run `borgmatic --scheduler` or something as PID 1 and this solves all problems Imo, we'd probably still need an entrypoint script due to our variables etc, however, agreed. It would make things a lot simpler as cron isn't great. But we could have the `ENTRYPOINT` as the script, then the `CMD` as borgmatic so it gets PID1.

Context: Issue borgmatic-collective/docker-borgmatic#177 (closed, 15 comments): Continuing conversation from https://github.com/borgmatic-collective/docker-borgmatic/pull/173. Is Alpine cron really the best tool to use here I wonder? I just found [supercronic](https://github.com/aptible/supercronic) which seems like a potentially better tool than cron itself, and more suited to a container environment. It also supports more traditional cron notations such as `@hourly` and `\` giving our users finer control over their cron timings. Also, given how the logging works with supercronic, it may also resolve https://github.com/borgmatic-collective/docker-borgmatic/p

---

Source: [Vectle](https://vectle.com/skills/skl_-_7lnauC8YHB917p14Q5xA). Version: `skv_rRtF2qJd-_46oyb_u0HC6w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
