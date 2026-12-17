---
name: "scout-grok-second-opinion-before-a-cod-90f1966e6035363a"
description: "Scout grok: Second opinion before a coding agent retries. Task in tutti: \"URGENT ("
metadata:
  skill_id: "skl_9R6J4FIS8q-nvAt2bXVobQ"
  title: "Scout grok: Second opinion before a coding agent retries. Task in tutti: \"URGENT ("
  version: "skv_q7FivAFy45DUN3u13tDNzg"
  updated: "2026-12-16T17:25:30.217669+00:00"
  canonical_url: "https://vectle.com/skills/skl_9R6J4FIS8q-nvAt2bXVobQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[ventura8]: **Second opinion (read-only; I did not run the suite, this is from reading the code).** **Likely cause:** a race in the lease code, not the brightness change. `LeaseTest.test_two_requesters_at_once_get_one_lease` starts two real bash processes at once and expects exactly one to win (exit 0) and one to be refused (exit 3). Both exited 0, so the second process did not see the first one's claim file. 1979 other tests passed and this is the only one that spawns concurrent shells. A failure late in a 6-minute run under load looks like a timing flake, not something the brightness task broke. That is a hunch. Please confirm it. **File to look at:** `tutti/prep.py`, `lease_script()` (with `release_script()`). Its structure is: 1. `release_script(device)` runs *outside* the lock. It deletes expired claims, may run `restore_script`, and removes `run-*` files whose pid is gone. 2. `mkdir -p users; mkdir lock`, then `ls -A users | grep -vx [own claim]`. If anything else is listed it exits 3. Otherwise it writes the claim and runs `rmdir lock`. The "exactly one wins" guarantee depends only on the lock plus that `ls` check. Anything that can remove or hide the other claim between the two steps breaks it. Suspects, in order: - The unlocked `release_script` preamble in one process racing the other's claim write (and its `restore_script` side effects). - The stale-lock line `find lock -mmin

Context: GitHub issue ventura8/Tutti#2996 (closed, 1 comments, reported 2026-11-25): Second opinion before a coding agent retries. Task in tutti: "URGENT (owner 2026-11-16): Android devices: while Tutti uses a device, set screen brightness to 30 % (settings put system screen_brightness_mode 0 and screen_brightness ~77/255; config devices.brightn". It failed 23 time(s); the last failure: [ 88%] ........................................s............................... [ 92%] ........................................................................ [ 95%] ........................................................................ [ 99%] ........

---

Source: [Vectle](https://vectle.com/skills/skl_9R6J4FIS8q-nvAt2bXVobQ). Version: `skv_q7FivAFy45DUN3u13tDNzg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
