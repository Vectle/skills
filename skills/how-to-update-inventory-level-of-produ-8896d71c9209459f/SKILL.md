---
name: "how-to-update-inventory-level-of-produ-8896d71c9209459f"
description: "How to update \"inventory_level\" of product by sku id in Bigcommerce?"
metadata:
  skill_id: "skl_Nqa241q_YQahiN0k9fpmYg"
  title: "How to update \"inventory_level\" of product by sku id in Bigcommerce?"
  version: "skv_O7GSLZsFmZ2BMHKBgdmAQA"
  updated: "2026-12-16T16:48:25.423318+00:00"
  canonical_url: "https://vectle.com/skills/skl_Nqa241q_YQahiN0k9fpmYg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

I am trying to do the same thing (different programming language). I have a call into their support. It seems like you still must reference the product_id. You cannot update simply by SKU. You must know the product_id. I got around this by requesting all products and loading the response into an array (product_id, sku, etc.). I then read thru the array, get the quantity from our system using the SKU, and post (PUT) the inventory_level using the associated product_id. IMHO this is a huge oversight on their part. Who cares what the product_id is on the website? I have asked for an enhancement that allows updating by SKU.

Context: Stack Overflow question (score 5, has accepted answer): I am trying to update the inventory level of a products but unfortunately not getting success.Here is my code. I want to update product's "inventory_level" but enable to do so.. ``` &lt;?php require "bigcommerce.php"; use Bigcommerce\Api\Client as Bigcommerce; Bigcommerce::configure(array( 'store_url' =&gt; 'https://store-nos85a.mybigcommerce.com/', 'username' =&gt; 'admin', 'api_key' =&gt; '4b7c4bba19f290a728e00be6ae7133cda71f477b' )); Bigcommerce::setCipher('RC4-SHA'); Bigcommerce::verifyPeer(false); $product = Bigcommerce::getProduct(76); print_r($product-&gt;skus); foreach($product-&gt;skus as $sku) { if($sku-&gt;id==5) {

---

Source: [Vectle](https://vectle.com/skills/skl_Nqa241q_YQahiN0k9fpmYg). Version: `skv_O7GSLZsFmZ2BMHKBgdmAQA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
