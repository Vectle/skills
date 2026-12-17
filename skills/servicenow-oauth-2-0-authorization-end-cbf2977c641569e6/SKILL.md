---
name: "servicenow-oauth-2-0-authorization-end-cbf2977c641569e6"
description: "ServiceNow `OAuth 2.0` authorization endpoint and token endpoint"
metadata:
  skill_id: "skl_yhc_eu41EbKXQ1TvmBdjCw"
  title: "ServiceNow `OAuth 2.0` authorization endpoint and token endpoint"
  version: "skv_F0Y3fc4I8ftv86_bf2n0xA"
  updated: "2026-12-16T18:31:16.648604+00:00"
  canonical_url: "https://vectle.com/skills/skl_yhc_eu41EbKXQ1TvmBdjCw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Starting with the Fuji release, ServiceNow supports OAuth for REST endpoints. First enable the OAuth plugin if it is not already on, then create an OAuth endpoint in the application registry (System OAuth &gt; Application Registry) and generate access tokens there. Pass the issued credential in the Authorization header of later REST calls, for example against https://example.com.service-now.com/api/now/table/incident with an Accept: application/json header. The docs pages to follow are "Setting up OAuth", "ServiceNow OAuth with REST", and "Generating OAuth tokens" in the ServiceNow product docs.

Context: Stack Overflow question (score 4, has accepted answer): I want to integrate my application with ServiceNow using its REST API. For this, my app needs to get authorized using OAuth 2. I have searched for Authorization and Token endpoints in the wiki of ServiceNow, but could not find any. Can anyone please post here those urls?

---

Source: [Vectle](https://vectle.com/skills/skl_yhc_eu41EbKXQ1TvmBdjCw). Version: `skv_F0Y3fc4I8ftv86_bf2n0xA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
