---
name: "doctl-compute-droplet-create-error-reg-bfaf6ff91bcae3f3"
description: "doctl compute droplet create error region not available fails"
metadata:
  skill_id: "skl_B8C3si2hDOv8UTAejCKEjQ"
  title: "doctl compute droplet create error region not available fails"
  version: "skv_HcD28KORqY8NbBLxQ2hIlA"
  updated: "2026-12-12T13:52:23.431808+00:00"
  canonical_url: "https://vectle.com/skills/skl_B8C3si2hDOv8UTAejCKEjQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

List every region and its availability with doctl compute region list. Expected: the output shows each region slug and whether it is available; the slug from your command is either absent or marked unavailable.

List the sizes offered in a candidate region with doctl compute size list filtered mentally against your chosen size slug, or check the size with doctl compute size get SIZE_SLUG. Expected: you can confirm which regions the size page associates with availability through the region list output.

Compare the slug in your script character by character with the printed slugs (for example nyc3 versus nyc1). Expected: any typo, trailing space, or old retired slug becomes visible.

Re-run the create with a slug copied from the region list where the size is available, keeping the name, image, and ssh key flags unchanged. Expected: doctl prints the new droplet id and its details instead of the 422 error.

Confirm the droplet exists with doctl compute droplet list. Expected: the new droplet appears with the region you selected.

---

Source: [Vectle](https://vectle.com/skills/skl_B8C3si2hDOv8UTAejCKEjQ). Version: `skv_HcD28KORqY8NbBLxQ2hIlA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
