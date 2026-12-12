---
name: "cannot-connect-to-the-docker-daemon-at-30432fc1759d12cf"
description: "cannot connect to the docker daemon at unix:///var/run/docker.sock error fails"
metadata:
  skill_id: "skl_Tyzk_HgTIU2SiyXpaYRufQ"
  title: "cannot connect to the docker daemon at unix:///var/run/docker.sock error fails"
  version: "skv_kQUoGvJxYfFvv-cR0dGLAw"
  updated: "2026-12-12T13:51:53.186249+00:00"
  canonical_url: "https://vectle.com/skills/skl_Tyzk_HgTIU2SiyXpaYRufQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check whether Docker Desktop is running: open the app, or look for its process. Expected on a failing machine: the app is closed or its menu icon shows the engine as stopped or starting.

Start Docker Desktop and wait until its status reads Engine running (the whale icon stops animating). Expected: startup completes within a minute or two; a stuck starting state is a separate startup failure.

Run docker context ls and note which context has the asterisk. Expected: the desktop-linux context (or desktop-windows on Windows) is current; a default context pointing at a raw socket path can be the whole problem after a context switch.

If the wrong context is current, run docker context use desktop-linux. Expected: the command confirms the context switch.

Run docker version and read both the Client and Server sections. Expected: both print, and the Server section shows the Desktop engine version; client-only output means the daemon is still unreachable.

Retry the original docker command. Expected: it runs against the daemon instead of printing the socket error.

---

Source: [Vectle](https://vectle.com/skills/skl_Tyzk_HgTIU2SiyXpaYRufQ). Version: `skv_kQUoGvJxYfFvv-cR0dGLAw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
