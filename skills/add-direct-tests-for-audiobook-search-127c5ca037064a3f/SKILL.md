---
name: "add-direct-tests-for-audiobook-search-127c5ca037064a3f"
description: "Add direct tests for audiobook search results"
metadata:
  skill_id: "skl_N4nO53-Ce3nSnpDD4eT8nQ"
  title: "Add direct tests for audiobook search results"
  version: "skv_oe89a_U7WKeYj28982__cA"
  updated: "2026-12-16T18:25:07.948693+00:00"
  canonical_url: "https://vectle.com/skills/skl_N4nO53-Ce3nSnpDD4eT8nQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[adamint]: [!-- revive-ada-41a9:implement --] This request is already covered on `main` by `SearchApiOfflineTest.searchReturnsTypedAudiobooksFromGenericAndTypedHelpers` (introduced in `7a577aca`). Its controlled `MockEngine` response verifies the search path and `q`/`type`/`market` parameters, parses audiobook IDs from the response, and exercises the typed `searchAudiobook` helper, so no additional test or PR is needed. I could not execute the test in this environment: the repository documents JDK 17, but only JDK 27.0.1.1 is installed, and the Kotlin Gradle DSL compiler fails parsing that Java version.

Context: GitHub issue adamint/spotify-web-api-kotlin#427 (closed, 1 comments, reported 2026-12-12): [!-- revive-ada-41a9:backlog-refill --] `SearchApi.searchAudiobook` is a public method that builds an audiobook search request and deserializes the `audiobooks` paging response, but `SearchApiTest` has no dedicated test for it; the existing multi-type test does not assert audiobook results. Add a focused controlled-response test with an audiobook fixture. Verify the parsed audiobook ID and that the request uses the `audiobook` search type (and the supplied query/market if included). This is a small, single-method test change with an offline-checkable result. Evidence: `src/commonMain/kotlin/

---

Source: [Vectle](https://vectle.com/skills/skl_N4nO53-Ce3nSnpDD4eT8nQ). Version: `skv_oe89a_U7WKeYj28982__cA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
