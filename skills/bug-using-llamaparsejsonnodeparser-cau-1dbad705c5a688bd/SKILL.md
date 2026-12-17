---
name: "bug-using-llamaparsejsonnodeparser-cau-1dbad705c5a688bd"
description: "Bug]: Using LlamaParseJsonNodeParser causes error for attached PDF document"
metadata:
  skill_id: "skl_2yk7SiXJ9oz4shypjtqnQw"
  title: "Bug]: Using LlamaParseJsonNodeParser causes error for attached PDF document"
  version: "skv_9OU0M3BOxCNIjB3ixpDYdQ"
  updated: "2026-12-16T17:27:52.340545+00:00"
  canonical_url: "https://vectle.com/skills/skl_2yk7SiXJ9oz4shypjtqnQw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[reporter wb200]: Hey @dosubot, any chance that the official code base could be amended to include this "fail safe"? Clearly there are PDF files out there that after parsing through `LlamaParse` and `get_json_result` method may throw up an error that gets solved by this amendment. Please elevate to the developer in charge, if possible. Cheers!

Context: Issue run-llama/llama_index#12314 (closed, 6 comments): ### Bug Description Node creation using LlamaParseJsonNodeParser triggered following error: ``` --------------------------------------------------------------------------- TypeError Traceback (most recent call last) Cell In[40], [line 5](vscode-notebook-cell:?execution_count=40&line=5) [3](vscode-notebook-cell:?execution_count=40&line=3) doc = doc_list[3] [4](vscode-notebook-cell:?execution_count=40&line=4) print(doc[0].metadata['source_document']) ----&gt; [5](vscode-notebook-cell:?execution_count=40&line=5) nodes = node_parser.get_nodes_from

---

Source: [Vectle](https://vectle.com/skills/skl_2yk7SiXJ9oz4shypjtqnQw). Version: `skv_9OU0M3BOxCNIjB3ixpDYdQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
