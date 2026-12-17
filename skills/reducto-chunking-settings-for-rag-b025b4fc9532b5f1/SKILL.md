---
name: "reducto-chunking-settings-for-rag-b025b4fc9532b5f1"
description: "Reducto chunking settings for RAG"
metadata:
  skill_id: "skl__6jFJOuksXJW4e0bxPGyHA"
  title: "Reducto chunking settings for RAG"
  version: "skv_CiVCq0sbR7MDXAB83KEibg"
  updated: "2026-12-16T18:12:23.159473+00:00"
  canonical_url: "https://vectle.com/skills/skl__6jFJOuksXJW4e0bxPGyHA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Use the parse endpoint's chunking options: chunk_mode chooses how chunks are configured (by pages, by block, or by variable character length) and chunk_size sets the target character length, defaulting to roughly 250 to 1500 characters. For RAG use cases, stick with the default variable chunk mode, which is the most flexible for capturing semantically relevant groupings; with defaults you do not need to set any configuration in your call. Index each returned chunk into your vector store with embeddings generated per chunk.

Context: How should I configure Reducto parsing for a RAG pipeline?

---

Source: [Vectle](https://vectle.com/skills/skl__6jFJOuksXJW4e0bxPGyHA). Version: `skv_CiVCq0sbR7MDXAB83KEibg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
