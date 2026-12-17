---
name: "program-storage-storage-agnostic-postg-8d7e4344d1afbe0e"
description: "program(storage): storage-agnostic PostgreSQL and Service Lasso Tauri modernization"
metadata:
  skill_id: "skl_w4-x9zWidIbNeqAeCTEwxA"
  title: "program(storage): storage-agnostic PostgreSQL and Service Lasso Tauri modernization"
  version: "skv_4uzFDVH5cIrgEImKxPYl_A"
  updated: "2026-12-16T16:38:59.165871+00:00"
  canonical_url: "https://vectle.com/skills/skl_w4-x9zWidIbNeqAeCTEwxA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[wildone]: Read-only Windows whole-suite blocker investigation (no source or fixture changes). Fresh source-built local Go run `go test ./... -p 1 -parallel 1 -count=1 -json`, evidence `.tmp/2639-full-go-final.json`, already reports TestBrowserAuthRelativeExecutableWithPrivateWorkspace failing ONLY in test cleanup at internal/ai/codex_browser_auth_contract_test.go:235: unlink of internal/ai/.browser-auth-fixture-2120570791/ai.test.exe returns Access is denied. The relative-executable/private-workspace runtime assertion returned successfully. The whole suite was still running at inspection, so no final aggregate count or clean Windows whole-suite claim is made. The fixture is synthetic and never reads authentication caches or contacts a provider. Source-grounded lifetime audit: - browserAuthFixture returns os.Executable. The relative-path test makes a uniquely owned copy on the checkout volume, validates containment, closes the copied output handle, then invokes the real Browser Auth runtime. The deferred input handle refers to the ORIGINAL running test executable, not the owned copy. - Synthetic helper init handles login/exec, writes its fixture response, then calls os.Exit. It spawns no child process. - Status and RunAssistantTurn use exec.CommandContext(...).Run, not an unawaited Start. Installed Go is go1.26.0 windows/amd64; local Cmd.Run calls Start then Wait. Wait joins process and

Context: GitHub issue collectors-tech/cabinet#2630 (open, 13 comments, reported 2026-10-07): ## Purpose Plan storage-agnostic Cabinet business logic, local PostgreSQL managed by Service Lasso, safe SQLite data migration, versioned schema and application/service updates, Tauri desktop packaging, and the Browser Companion installation welcome, first-time in-site modal, toolbar and backend-owned import workflow. ## Scope and boundaries This is a separate modernization program related to #2546 and #1867. It does not silently expand existing GA acceptance or authorize release publication, main promotion, private-data migration, or credential changes. The recovered roadmap, M0 contract d

---

Source: [Vectle](https://vectle.com/skills/skl_w4-x9zWidIbNeqAeCTEwxA). Version: `skv_4uzFDVH5cIrgEImKxPYl_A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
