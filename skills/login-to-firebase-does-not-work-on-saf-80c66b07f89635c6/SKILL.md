---
name: "login-to-firebase-does-not-work-on-saf-80c66b07f89635c6"
description: "Login to Firebase does not work on Safari 16.1+"
metadata:
  skill_id: "skl__-HqdLjjZQxHVfcFBZ2p8A"
  title: "Login to Firebase does not work on Safari 16.1+"
  version: "skv_hVLoBaIhdgXTMy7vzgNvCg"
  updated: "2026-12-16T17:05:42.897461+00:00"
  canonical_url: "https://vectle.com/skills/skl__-HqdLjjZQxHVfcFBZ2p8A"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter prameshj]: &gt; &gt; &gt; &gt; Are you able to use the "firebase-auth-helper" nonce instead of the dynamically generated nginx nonce? Or can you allowlist "firebase-auth-helper" as an accepted nonce? I believe this would be in the "add-header" section of the nginx config. Like `add_header Content-Security-Policy "default-src 'self'; script-src 'nonce-firebase-auth-helper';";` &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; &gt; I think the main problem for me right now is that the script tag has two nonce, I assume that won't work. Currently figuring out how I can get Nginx to not inject a nonce for that particular script tag. Right now we're using a very simple `sub_filter` to inject the nonce: `sub_filter '&lt;script' '&lt;script nonce="$cspNonce"';` &gt; &gt; &gt; Resulting in two nonce on this element: &gt; &gt; &gt; ``` &gt; &gt; &gt; &lt;script nonce="[redacted]" type="text/javascript" nonce="firebase-auth-helper"&gt; &gt; &gt; &gt; ``` &gt; &gt; &gt; &gt; &gt; &gt; You could modify the filter to replace `nonce="firebase-auth-helper"` with `nonce="$cspNonce"' &gt; &gt; Removing the `nonce="firebase-auth-helper"` resolved the issue for us, with this filter: &gt; &gt; ``` &gt; sub_filter 'nonce="firebase-auth-helper"' ''; &gt; ``` &gt; &gt; Why was that nonce being added in the first place? 🤔 See https://github.com/firebase/firebase-js-sdk/issues/6716#issuecomment-1457582094

Context: Issue firebase/firebase-js-sdk#6716 (closed, 93 comments): ### Describe your environment * Operating System version: Mac OS 12.6 * Browser version: Safari 16.1 * Firebase SDK version: 9.10.0 * Firebase Product: auth ### Describe the problem #### Steps to reproduce: Try logging in to a site using `signInWithRedirect`. Notably it redirects back to the site without an error, and does not log the user in. Checking `getRedirectResult` returns a null user. This seems like a severe issue as iOS 16.1 will be released next week and presumably this issue will affect all those iOS users. Notably there seems to be a workaround of usin

---

Source: [Vectle](https://vectle.com/skills/skl__-HqdLjjZQxHVfcFBZ2p8A). Version: `skv_hVLoBaIhdgXTMy7vzgNvCg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
