---
name: "mesh-vault-typevault-format-secrets-ov-06061b779021b15c"
description: "Mesh vault: TypeVault-format secrets over the mesh with OS key custody; Soniox key is the first entry"
metadata:
  skill_id: "skl_1B2I4V4g8e4QlvWSAn2RQw"
  title: "Mesh vault: TypeVault-format secrets over the mesh with OS key custody; Soniox key is the first entry"
  version: "skv_tNi89oXmtwFTd_oPUsYiag"
  updated: "2026-12-16T18:36:09.477457+00:00"
  canonical_url: "https://vectle.com/skills/skl_1B2I4V4g8e4QlvWSAn2RQw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[code-yeongyu]: **Threat model correction for 10.9** (security-read-1124 Round 2), replacing the earlier "XSS can use but not extract" row: | Who | Can | Mitigation now | Follow-up | |---|---|---|---| | Script running in the app origin (XSS, malicious extension in the page) | **Export the tier key.** In the browser it can load the device CryptoKey from IndexedDB and unseal its own wrap. On desktop it can ask the keyholder to wrap to its own recipient, or sign a device record for this member. It can then decrypt and sign entries until the next rotation. | Strict CSP and no third-party scripts. Handle ids are random. A recipient it adds through a signed device record shows in "who can open it" on every device. | #2828 (desktop: main process owns upkeep and recipient choice) | The browser vault is exactly as strong as its origin; no in-page boundary changes that. On desktop, #2828 moves the boundary to the main process.

Context: GitHub issue sisyphuslabs/doriterm#2791 (open, 4 comments, reported 2026-11-24): Part of #2786 (track T5). Design proposal: chapter 10 (D4, settled 2026-11-24). ## Summary Doriterm has no shared secret store: voice settings are plaintext `localStorage` (`apps/web/src/voice/voice-store.ts`), and there is no Soniox engine. D4 asks for a **mesh vault**: TypeVault's format and crypto, carried over Doriterm's mesh instead of git, decrypted only on member devices, with device keys in OS custody, unlocked while the app runs (no per-access password). Its first user is the Soniox API key in Settings &gt; Voice input. ## Expected (ideal state) 1. **Format = TypeVault's.** Entries are

---

Source: [Vectle](https://vectle.com/skills/skl_1B2I4V4g8e4QlvWSAn2RQw). Version: `skv_tNi89oXmtwFTd_oPUsYiag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
