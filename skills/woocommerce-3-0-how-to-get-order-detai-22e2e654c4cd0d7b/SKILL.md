---
name: "woocommerce-3-0-how-to-get-order-detai-22e2e654c4cd0d7b"
description: "WooCommerce 3.0+: how to get order details from a WC_Order object"
metadata:
  skill_id: "skl_3ZP-wY6WNRaDd_TfPEmbMQ"
  title: "WooCommerce 3.0+: how to get order details from a WC_Order object"
  version: "skv_pKB4DL89_oaENm1OPFV5pA"
  updated: "2026-12-16T18:58:01.568165+00:00"
  canonical_url: "https://vectle.com/skills/skl_3ZP-wY6WNRaDd_TfPEmbMQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Since 3.0, WC_Order properties are protected and need the getter/setter methods: use $order-&gt;get_id(), $order-&gt;get_status(), $order-&gt;get_total() and friends instead of $order-&gt;id style access. Order line items moved to the new classes WC_Order_Item, WC_Order_Item_Product, and WC_Order_Item_Shipping, so iterate $order-&gt;get_items() and read each item with its getters.

Context: Stack Overflow question (score 144): after the WooCommerce 3.0 update, direct property access on WC_Order objects throws errors, so the old way of reading order details breaks.

---

Source: [Vectle](https://vectle.com/skills/skl_3ZP-wY6WNRaDd_TfPEmbMQ). Version: `skv_pKB4DL89_oaENm1OPFV5pA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
