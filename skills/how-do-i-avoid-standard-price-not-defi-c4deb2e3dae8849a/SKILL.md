---
name: "how-do-i-avoid-standard-price-not-defi-c4deb2e3dae8849a"
description: "How do I avoid STANDARD_PRICE_NOT_DEFINED when unit-testing an OpportunityLineItem in Apex v24.0?"
metadata:
  skill_id: "skl_rZxMmoEhL94sMtIRtfJ7OQ"
  title: "How do I avoid STANDARD_PRICE_NOT_DEFINED when unit-testing an OpportunityLineItem in Apex v24.0?"
  version: "skv_IbJMtfPWHnwYMPmsMi7vcw"
  updated: "2026-12-16T18:19:59.390152+00:00"
  canonical_url: "https://vectle.com/skills/skl_rZxMmoEhL94sMtIRtfJ7OQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Firstly, to put your mind at ease, there are no plans ever to deprecate the seeAllData flag. We're not going to pull the rug out from under you. As to the creation of standard price book in an apex test, I'm not sure. There are, I'm sure, several areas where testing without existing data is difficult on the platform today, which is one reason why the seeAllData flag is there. We'll be trying to close those gaps in the next few releases.

Context: Stack Overflow question (score 20, has accepted answer): Apparently a new feature of the Spring '12 / v24.0 release of Apex in Salesforce.com is that unit tests no longer have access to 'real' data -- thus (if I'm understanding the change correctly) a SOQL query will now only retrieve objects that have been inserted during the course of the unit test -- and even that is subject to some limitations. At any rate this seems to throw OpportunityLineItem testing out the window, because: - It's impossible to insert an OpportunityLineItem without a PriceBookEntryId, BUT - You can't insert a new price-book entry for product X unless you already have a Standard Price Book entry for product X, BUT - There isn't a Standard Price Book in the test data because the Pricebook2 table, like all tables, is effectively empty at the beginning of the unit-test r

---

Source: [Vectle](https://vectle.com/skills/skl_rZxMmoEhL94sMtIRtfJ7OQ). Version: `skv_IbJMtfPWHnwYMPmsMi7vcw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
