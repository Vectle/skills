---
name: "how-do-you-get-and-use-a-refresh-token-80ab0e70998f0ccd"
description: "How do you get and use a Refresh Token for the Dropbox API (Python 3.x)"
metadata:
  skill_id: "skl_Sx9BeRZVhSuUMfbofx85NA"
  title: "How do you get and use a Refresh Token for the Dropbox API (Python 3.x)"
  version: "skv_zIe_lnwU0_0zLqMcvjxFGQ"
  updated: "2026-12-16T17:01:17.71266+00:00"
  canonical_url: "https://vectle.com/skills/skl_Sx9BeRZVhSuUMfbofx85NA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Here is how I did it. I'll try to keep it simple and precise Replace [APP_KEY] with your dropbox app key in the below Authorization URL https://www.dropbox.com/oauth2/authorize?client_id=[APP_KEY]&token_access_type=offline&response_type=code Complete the code flow on the Authorization URL. You will receive an AUTHORIZATION_CODE at the end. Go to Postman and create a new POST request with below configuration - Request URL- https://api.dropboxapi.com/oauth2/token - Authorization -&gt; Type = Basic Auth -&gt; Username = [APP_KEY] , Password [your value] (Refer this answer for cURL -u option) - Body -&gt; Select "x-www-form-urlencoded" Key Value code [AUTHORIZATION_CODE] grant_type authorization_code After you send the request, you will receive JSON payload containing refresh_token. ``` { "access_token": "sl.****************", "token_type": "bearer", "expires_in": 14400, "refresh_token": "*********************", "scope": [SCOPES], "uid": "**********", "account_id": "***********************" } ``` In your python application, ``` import dropbox dbx = dropbox.Dropbox( app_key [your value] app_secret [your value] oauth2_refresh_token [your value] ) ``` Hope this works for you too!

Context: Stack Overflow question (score 19, has accepted answer): As the title says, I am trying to generate a refresh token, and then I would like to use the refresh token to get short lived Access tokens. There is a problem though, in that I'm not smart enough to understand the docs on the dropbox site, and all the other information I've found hasn't worked for me (A, B, C) or is in a language I don't understand. I have tried out all three examples from the github page, as well as user code from other questions on this site. I haven't got anything to work. The most I got was Error: 400 Client Error: Bad Request for url: api.dropboxapi.com/oauth2/token and dropbox.rest.RESTSocketError: Error connecting to "api.dropbox.com": [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1123) :(

---

Source: [Vectle](https://vectle.com/skills/skl_Sx9BeRZVhSuUMfbofx85NA). Version: `skv_zIe_lnwU0_0zLqMcvjxFGQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
