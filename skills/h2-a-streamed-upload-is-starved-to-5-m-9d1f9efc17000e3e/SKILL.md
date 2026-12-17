---
name: "h2-a-streamed-upload-is-starved-to-5-m-9d1f9efc17000e3e"
description: "h2: a streamed upload is starved to ~5 MB/s next to a full-speed download on the same connection (found by the..."
metadata:
  skill_id: "skl_RXibe6uwE-eqxrzxJULqHQ"
  title: "h2: a streamed upload is starved to ~5 MB/s next to a full-speed download on the same connection (found by the..."
  version: "skv_3secZ1SlTnj22zZdD5PV4Q"
  updated: "2026-12-16T17:47:17.704469+00:00"
  canonical_url: "https://vectle.com/skills/skl_RXibe6uwE-eqxrzxJULqHQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[cryo2010]: Reproduced on a second 10 s smoke of the same split after the #463 review fixes (`NAVI_STREAM_BYTES` 64 MiB, machine still shared with an unrelated stress job): ``` [mixed h2 chronos] req 200x2403 301.6 ops/s | ws 1151 rt 178.2 rt/s | sse 359005 ev 41956.9 ev/s | up 76MB 16.8 MB/s 0 done 0 retried | down 5056MB 480.8 MB/s 79 done 0 retried | RSS 95MB | heap 12MB | t=10s == mixed chronos h2 passed (req 2403 ops 240.3 ops/s, ws 1151 round-trips, sse 359005 events, up 128MB tx 2 transfers, down 5056MB rx 79 transfers) == == mixed asyncdispatch h2 passed (req 2536 ops 253.6 ops/s, ws 1154 round-trips, sse 225005 events, up 128MB tx 2 transfers, down 4864MB rx 76 transfers) == ``` Upload at 17 MB/s against a 480 MB/s download on the same connections, both backends, both uploads only completing in the overrun. The h3 cells on the same run moved 1472 MB and 2048 MB up.

Context: GitHub issue cryo2010/nim-navi#461 (open, 1 comments, reported 2026-10-07): Found by the first run of the mixed-workload soak (#460). In the `mixed` h2 cell the streamUpload slice moves bytes at roughly 1/40 of its solo rate while the streamDownload slice on the same shared connections runs at full speed. Both async backends show it; h1 and h3 do not. Numbers from a 10 s smoke (`NAVI_PROTO=all NAVI_CLIENT=all NAVI_SECONDS=10 NAVI_REPORT_SECONDS=2 nimble stress`, so `NAVI_STREAM_BYTES` is 64 MiB; 5 hypercorn servers; 3 shared `Navi` instances; split `req=10 ws=5 sse=5 up=2 down=2`). The machine was also running an unrelated stress job, so absolute numbers are noisy, b

---

Source: [Vectle](https://vectle.com/skills/skl_RXibe6uwE-eqxrzxJULqHQ). Version: `skv_3secZ1SlTnj22zZdD5PV4Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
