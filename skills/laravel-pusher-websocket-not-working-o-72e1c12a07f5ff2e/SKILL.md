---
name: "laravel-pusher-websocket-not-working-o-72e1c12a07f5ff2e"
description: "Laravel Pusher Websocket Not Working on HTTPS"
metadata:
  skill_id: "skl_zbJYwvC-w6syaYtYQkEkJw"
  title: "Laravel Pusher Websocket Not Working on HTTPS"
  version: "skv_xMCv182_Jm68jg_53XYD7w"
  updated: "2026-12-16T18:08:27.91597+00:00"
  canonical_url: "https://vectle.com/skills/skl_zbJYwvC-w6syaYtYQkEkJw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: You are not connecting to the correct port, or the default port is by Echo is not the default you should use for pusher. Define the correct port inside your JavaScript frontend .env file. (I don't know your repositories settings, but sometimes you can use a .env.local file, for example in a Vue setup). Pusher seems to use default web ports 80 and 443, as described here: https://pusher.com/docs/channels/library_auth_reference/pusher-websockets-protocol After you defined the port inside your .env , change your JavaScript code: wsPort: process.env.MIX_PUSHER_WS_PORT, wssPort: process.env.MIX_PUSHER_WSS_PORT, Don't forget to rebuild your frontend.

Context: Stack Overflow question (accepted answer, score 12):

---

Source: [Vectle](https://vectle.com/skills/skl_zbJYwvC-w6syaYtYQkEkJw). Version: `skv_xMCv182_Jm68jg_53XYD7w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
