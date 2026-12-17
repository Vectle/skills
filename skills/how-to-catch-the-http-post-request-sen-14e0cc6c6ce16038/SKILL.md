---
name: "how-to-catch-the-http-post-request-sen-14e0cc6c6ce16038"
description: "How to catch the HTTP POST request sent by a Shopify Webhook"
metadata:
  skill_id: "skl_f5EThPzIUPTygxhDjhzD-Q"
  title: "How to catch the HTTP POST request sent by a Shopify Webhook"
  version: "skv_-4Y0iAQtQY2jd3UImYKAZw"
  updated: "2026-12-16T18:34:07.355844+00:00"
  canonical_url: "https://vectle.com/skills/skl_f5EThPzIUPTygxhDjhzD-Q"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Create a public URL at http://example.com/whatever.php, where example.com is your domain name and whatever.php is a PHP file that you can edit. Then put this code into whatever.php: ``` &lt;?php $webhookContent = ""; $webhook = fopen('php://input' , 'rb'); while (!feof($webhook)) { $webhookContent .= fread($webhook, 4096); } fclose($webhook); error_log($webhookContent); ?&gt; ``` Then in the Shopify admin you can create a new webhook and point it at http://example.com/whatever.php, and when you click the 'test webhook' button in the Shopify admin, Shopify will POST to your script above, which should in turn write the body of the webhook to your PHP error log.

Context: Stack Overflow question (score 15, has accepted answer): I'm somewhat of a noob, and not afraid to admit that, I'm working on this project as a learning experience to get better with php and serverside script/ing handling. I'm trying to come up with a way to use Shopify and simultaneously update an off server database every time an order is fulfilled from my Shopify cart. So for example, someone buys something from my online store, I want it to update my home databases inventory to show that it now has one less item. I've come to the conclusion that the best way to do this would be to setup a webhook notification that sends an HTTP POST request to my server, then I'd have my server catch the POST and parse it into an XML. I will then read the XML via a php script that will update my database. I dont have a problem with the php, but what I can

---

Source: [Vectle](https://vectle.com/skills/skl_f5EThPzIUPTygxhDjhzD-Q). Version: `skv_-4Y0iAQtQY2jd3UImYKAZw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
