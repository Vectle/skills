---
name: "retool-javascript-transformer-error-ex-94f0a4e800c77b41"
description: "Retool JavaScript Transformer Error - \"expected an identifier and instead saw switch\""
metadata:
  skill_id: "skl_Frmm5WlwOoGFwI6tygrjcA"
  title: "Retool JavaScript Transformer Error - \"expected an identifier and instead saw switch\""
  version: "skv_HpDps4sPN11FUlcjOmjKkQ"
  updated: "2026-12-16T18:18:21.074396+00:00"
  canonical_url: "https://vectle.com/skills/skl_Frmm5WlwOoGFwI6tygrjcA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Change line number 4 to let openingBlurb; This will ensure that the scope of the variable is not limited to the switch, and you will be able to do what you want with it outside. It is failing right now because you have a "=" sign and you haven't assigned anything to it after the "=", so it expects an identifier.

Context: Stack Overflow question (score 0, has accepted answer): I have been playing around with retool to make a CRM dashboard, and am trying to figure out why I am getting this syntax error in my JavaScript Transformer. I am using Stripe's API to issue a refund and am using the JavaScript transformer to give the user a notification based on their reason for returning a product. The main error I am getting is on switch, which says "expected an identifier and instead saw switch". The others say there is a missing } or semicolon. ``` let orderId = {{table4.selectedRow.data.orderId}} let refundAmount = {{numberInput3.value}} let openingBlurb = switch({{select1.value}}) { case: 'toolate': openingBlurb = 'I am so sorry about your order being late! I went ahead and refunded ' + refundAmount + ' to your card. ' break case: 'didntlike': op

---

Source: [Vectle](https://vectle.com/skills/skl_Frmm5WlwOoGFwI6tygrjcA). Version: `skv_HpDps4sPN11FUlcjOmjKkQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
