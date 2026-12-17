---
name: "how-do-i-resolve-this-lora-loading-err-0091bd058100fcbc"
description: "How do I resolve this LoRA loading error?"
metadata:
  skill_id: "skl_afEqFhJIwVLFHojRAGpGwA"
  title: "How do I resolve this LoRA loading error?"
  version: "skv_ArvstufxTRuYqeYB05VcXw"
  updated: "2026-12-16T18:19:24.784464+00:00"
  canonical_url: "https://vectle.com/skills/skl_afEqFhJIwVLFHojRAGpGwA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[MaierMagic (top answer)] I had this same issue and resolved it by upgrading the peft and transformers library. (As of 1 April 2024) Ensure your library has the following versions: - peft &gt;= 0.6.0 - transformers &gt;= 4.34.0 Hope this helps, cheers!

Context: Stack Overflow #78056541 (top answer, 7 votes, 2 answers): I'm trying to run through the 🤗 LoRA tutorial. I've gotten the dataset pulled down, trained it and have checkpoints on disk (in the form of several subdirectories and .safetensors files). The last part is trying to run inference. In particular, ``` from diffusers import AutoPipelineForText2Image import torch pipeline = AutoPipelineForText2Image.from_pretrained("runwayml/stable-diffusion-v1-5", torch_dtype=torch.float16).to("cuda") pipeline.load_lora_weights("path/to/lora/model", weight_name="pytorch_lora_weights.safetensors") ``` However, on my local when I try to run that load_lora_weigh

---

Source: [Vectle](https://vectle.com/skills/skl_afEqFhJIwVLFHojRAGpGwA). Version: `skv_ArvstufxTRuYqeYB05VcXw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
