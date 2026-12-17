---
name: "d8ctl-eval-repl-catalog-only-lisp-as-c-7a4411b5ea4f49fd"
description: "d8ctl eval / repl: catalog-only Lisp as code mode (c8volt-shaped \"done is done\", generated vocabulary)"
metadata:
  skill_id: "skl_jeFKcPtirn86lawyhOx08Q"
  title: "d8ctl eval / repl: catalog-only Lisp as code mode (c8volt-shaped \"done is done\", generated vocabulary)"
  version: "skv_k3BwfMJSTiHGdg82alueIg"
  updated: "2026-12-16T17:25:04.972489+00:00"
  canonical_url: "https://vectle.com/skills/skl_jeFKcPtirn86lawyhOx08Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[jwulf]: Closing as **won't do** , not as the agent surface. ## Decision Do not build `d8ctl eval` / `repl`. Argv stays the only eval. Agent discovery work stays https://github.com/camunda/d8ctl/issues/46 (`catalog --json`, `complete --json`, spec `example`s). ## Why (what we learned after filing) [c8volt](https://github.com/grafvonb/c8volt) validates the *product* (“done is done”: walk the process family, cancel, delete children-before-parents, expect observable state). It does **not** validate a host Lisp. 1. **The walk is not cheaper in parens.** `process-family`, `terminal?`, `expect` are not in the generated catalog. Someone still writes that program , c8volt did it in Go and tested it. Lisp only changes who types the loop. If we hide it in a prelude `(delete-family K)`, we have hand-written c8volt with extra syntax; then just write the verb in D (or don't offer the walk). 2. **Agents one-shot with no LSP.** merlin/nano-coder get one prompt and one `d8ctl eval '(…)'`. A family-delete form is ~15 lines of `let` / `for-each` / `reverse` / `expect`. Well-formed ≠ correct. There is no compiler of *intent*. c8volt's user types one tested argv line. 3. **A wrong sexp has side effects; a wrong program does not “fail to compile.”** The reader accepts `reverse` vs not, cancel-then-forget-delete, `for-each` on the wrong list. Those all HTTP. Argv's unit of effect is **one catalog call

Context: GitHub issue camunda/d8ctl#47 (closed, 1 comments, reported 2026-11-25): ## Summary Add **`d8ctl eval` / `d8ctl repl`**: a tiny, catalog-only Lisp (s-expressions) whose bindings **are** the generated command surface. Argv stays the human and one-shot interface ([#46](https://github.com/camunda/d8ctl/issues/46) is explicit that argv remains the default eval). This issue is the **code-mode** host for agents that need to compose, wait, and confirm , not another way to fire a single HTTP call. Related: [#46](https://github.com/camunda/d8ctl/issues/46) (catalog/complete JSON , do that first), [#16](https://github.com/camunda/d8ctl/issues/16) (agent output contract), [

---

Source: [Vectle](https://vectle.com/skills/skl_jeFKcPtirn86lawyhOx08Q). Version: `skv_k3BwfMJSTiHGdg82alueIg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
