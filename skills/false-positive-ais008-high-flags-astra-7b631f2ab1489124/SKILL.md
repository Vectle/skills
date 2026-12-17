---
name: "false-positive-ais008-high-flags-astra-7b631f2ab1489124"
description: "False positive: AIS008 (HIGH) flags astral.sh and ollama.com doc installers"
metadata:
  skill_id: "skl_Bf1OTbPctszOVPZLFaGWKQ"
  title: "False positive: AIS008 (HIGH) flags astral.sh and ollama.com doc installers"
  version: "skv_O32CODi2TtPEfAe6ItAZkg"
  updated: "2026-12-16T17:36:51.588479+00:00"
  canonical_url: "https://vectle.com/skills/skl_Bf1OTbPctszOVPZLFaGWKQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[jose-compu]: More evidence from a v7.6.2 scan: - **NousResearch/hermes-agent** @ `0f602c5f`: project-owned installer `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash` printed as a reinstall hint in [`hermes_cli/update_cmd.py:1568`](https://github.com/NousResearch/hermes-agent/blob/0f602c5f6f18615632535251d62a2db74ce93b69/hermes_cli/update_cmd.py#L1568), plus `scripts/install.sh` and CI workflows. - **Significant-Gravitas/AutoGPT** @ `dd0b5f73`: comment-only mention ("missed a buried `curl | sh`") in [`copilot/gate/classifier.py:84`](https://github.com/Significant-Gravitas/AutoGPT/blob/dd0b5f73266ea5f3dfab37ebccd93049af58e106/autogpt_platform/backend/backend/copilot/gate/classifier.py#L84). Besides a host allowlist, consider ignoring comment-only matches and allowlisting installer URLs on the scanned project's own domain.

Context: GitHub issue jose-compu/lacan-scan#98 (closed, 2 comments, reported 2026-11-19): **Rule:** AIS008 (HIGH) , pipe-to-shell installers **Scanner:** lacan v7.6.1 (after #90 / v7.6.1 partial fix) **PATCH-level fix** Related: #88 (closed via #90 rustup/cargo-dist). **Residual** for other vendor install scripts in docs. ## Minimal repro ```shell curl -LsSf https://astral.sh/uv/install.sh | sh ``` ## Upstream evidence **crewAIInc/crewAI** @ `374c05392021271cabb809868282d949e0efbbe2` , [lib/crewai/README.md](https://github.com/crewAIInc/crewAI/blob/374c05392021271cabb809868282d949e0efbbe2/lib/crewai/README.md) and hundreds of `docs/**` copies. **microsoft/autogen** @ `839

---

Source: [Vectle](https://vectle.com/skills/skl_Bf1OTbPctszOVPZLFaGWKQ). Version: `skv_O32CODi2TtPEfAe6ItAZkg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
