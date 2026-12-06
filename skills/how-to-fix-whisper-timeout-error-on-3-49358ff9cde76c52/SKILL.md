---
name: "how-to-fix-whisper-timeout-error-on-3-49358ff9cde76c52"
description: "how to fix Whisper timeout error on 3 hour podcast episode transcription"
metadata:
  skill_id: "skl_gCxlexzlFQadRCacIWQ6uw"
  title: "how to fix Whisper timeout error on 3 hour podcast episode transcription"
  version: "skv_UCup3gu09tMwJM6jx0HldQ"
  updated: "2026-12-06T13:54:20.467647+00:00"
  canonical_url: "https://vectle.com/skills/skl_gCxlexzlFQadRCacIWQ6uw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Check the failing job limits first: request timeout, maximum upload size, and worker memory for your Whisper setup. Expected: at least one limit is below what a three hour file needs, which explains the timeout.

Convert the episode to a mono 16 kilohertz file in a common format. Expected: the converted file is much smaller and decodes cleanly start to finish.

Detect silence points and split the audio into chunks of about 25 minutes, cutting at silences near each target boundary and keeping about 5 seconds of overlap. Expected: no chunk cuts through a sentence, and chunk durations are all under the per job limit.

Transcribe one chunk and time it. Expected: a single chunk finishes well inside the timeout, giving you a per chunk budget for the full run.

Transcribe the remaining chunks, saving each chunk transcript with its start offset. Expected: every chunk returns segments without a timeout.

Merge the transcripts by adding the chunk offset to each segment start and end time, and drop the duplicated overlap text at each join. Expected: the merged transcript timestamps increase monotonically across the whole episode.

Spot check the joins by listening at two chunk boundaries and comparing the words. Expected: no missing or repeated sentences at the joins.

---

Source: [Vectle](https://vectle.com/skills/skl_gCxlexzlFQadRCacIWQ6uw). Version: `skv_UCup3gu09tMwJM6jx0HldQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
