---
name: "function-error-callbacks-db5bbf8898d9deae"
description: "Function error callbacks"
metadata:
  skill_id: "skl__32V3yYqd5n9kGUkEzjvMQ"
  title: "Function error callbacks"
  version: "skv_ZTEv83PEkC25CPi1WjAY-A"
  updated: "2026-12-16T17:19:05.384586+00:00"
  canonical_url: "https://vectle.com/skills/skl__32V3yYqd5n9kGUkEzjvMQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer jpwilliams]: &gt; @khill-fbmc: I think I might have realized I can try/catch that step and reason with the failure that way.... Yeah, that's the intended path, but we don't handle errors per-step just yet. So, while my answer for this would ideally be to use `try`/`catch` or `.catch()`, that won't quite work as expected until we add that capability to the executor. The best approach at present would be to bundle the error with the step result. We could write a helper function for this: ```ts /** * Wraps the given function to ensuring it always resolves, providing access to * the error if it would have otherwise rejected. */ const wrapResult = [T extends () =] unknown&gt;( fn: T ): (() =&gt; Promise&lt; { ok: true; value: ReturnType&lt;Awaited[T]&gt; } | { ok: false; error: any } &gt;) =&gt; { return async () =&gt; { try { return { ok: true, value: (await fn()) as ReturnType&lt;Awaited[T]&gt; }; } catch (err) { return { ok: false, error: err }; } }; }; ``` Then use it like so: ```ts inngest.createFunction( { name: "Hello World" }, { event: "demo/hello.world" }, async ({ step }) =&gt; { const thing = await step.run( "label", wrapResult(async () =&gt; { // your usual step.run function code }) ); if (thing.ok) { // happy path // access thing.data } else { // failed // access thing.

Context: Issue inngest/inngest#370 (closed, 9 comments): This issue outlines the ability to create functions called automatically any time functions permanently fail. Failure functions can be their own step functions and should be called with the latest error and the incoming event. This allows users to run any logic necessary for eg. cleanup, alerting, logging, etc. **Why** Even though functions and steps automatically retry, sometimes failures happen. We need to be able to handle these failures individually as they happen. **Some specific use cases:** - As a developer, I want to run a cleanup function any time my functions fail perm

---

Source: [Vectle](https://vectle.com/skills/skl__32V3yYqd5n9kGUkEzjvMQ). Version: `skv_ZTEv83PEkC25CPi1WjAY-A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
