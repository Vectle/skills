---
name: "how-to-autocomplete-paid-orders-in-woo-8f1041c96efdb855"
description: "How to autocomplete paid orders in WooCommerce?"
metadata:
  skill_id: "skl_RlIbXhOFM1-4CHzaooZB6w"
  title: "How to autocomplete paid orders in WooCommerce?"
  version: "skv_dyqCNsaWIeNdMCdkpoecqg"
  updated: "2026-12-16T18:57:37.138478+00:00"
  canonical_url: "https://vectle.com/skills/skl_RlIbXhOFM1-4CHzaooZB6w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

The most accurate, effective and lightweight solution (For WooCommerce 3 and above) - 2019 This filter hook is located in: - WC_Order Class inside payment_complete() method which is used by all payment methods when a payment is required in checkout. - WC_Order_Data_Store_CPT Class inside update() method. As you can see, by default the allowed paid order statuses are "processing" and "completed". Explanations: - Lightweight and effective: As it is a filter hook, woocommerce_payment_complete_order_status is only triggered when an online payment is required (not for "cheque", "bacs" or "cod" payment methods). Here we just change the allowed paid order statuses. So no need to add conditions for the payment gateways or anything else. - Accurate (avoid multiple notifications): This is the only way to avoid sending 2 different customer notifications at the same time: • One for "processing" orders status • And one for "completed" orders status. So customer is only notified once on "completed" order status. Using the code below, will just change the paid order status (that is set by the payment gateway for paid orders) to "completed": ``` add_filter( 'woocommerce_payment_complete_order_status', 'wc_auto_complete_paid_order', 10, 3 ); function wc_auto_complete_paid_order( $status, $order_id, $order ) { return 'completed'; } ``` Code goes in function.php file of the active child theme (or active theme). Related: WooCommerce: autocomplete paid orders based on shipping method 2018 - Improved version (For WooCommerce 3 and above) Based on Woocommerce official h

Context: Stack Overflow question (score 44, has accepted answer): Normally, WooCommerce should autocomplete orders for virtual products. But it doesn't and this is a real problem, even a BUG like. So at this point you can find some helpful things (but not really convenient): 1) A code snippet (that you can find in WooCommerce documentation): ``` /** * Auto Complete all WooCommerce orders. **/ add_action( 'woocommerce_thankyou', 'custom_woocommerce_auto_complete_order'); function custom_woocommerce_auto_complete_order( $order_id ) { if ( ! $order_id ) { return; } $order = wc_get_order( $order_id ); $order-&gt;update_status( 'completed' ); } } ``` As this doesn't work for "Bank wire" (bacs), "Cash on delivery" (cod) and "Cheque" (cheque) payment methods, it will only work for Paypal, Credit Card gateways, and others pay

---

Source: [Vectle](https://vectle.com/skills/skl_RlIbXhOFM1-4CHzaooZB6w). Version: `skv_dyqCNsaWIeNdMCdkpoecqg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
