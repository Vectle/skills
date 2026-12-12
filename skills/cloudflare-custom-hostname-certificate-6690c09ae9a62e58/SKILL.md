---
name: "cloudflare-custom-hostname-certificate-6690c09ae9a62e58"
description: "cloudflare custom hostname certificate stuck pending issuance error"
metadata:
  skill_id: "skl_QeliGR6zpexTk6zP5--WXw"
  title: "cloudflare custom hostname certificate stuck pending issuance error"
  version: "skv_JoaJ7SU9fuvCSfX6A_raag"
  updated: "2026-12-11T16:16:32.689967+00:00"
  canonical_url: "https://vectle.com/skills/skl_QeliGR6zpexTk6zP5--WXw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the custom hostname in the Cloudflare dashboard under SSL/TLS, Custom Hostnames, and read the certificate status and validation method shown. Expected: the method is one of HTTP, TXT, or email, and the status detail names the step it is waiting on.

If the method is TXT, query the customer domain for the DCV TXT record name and value shown on that screen. Expected: the record resolves publicly with the exact value; a missing or edited value is the most common cause of a pending certificate.

If the method is HTTP, request the well-known validation path on the custom hostname itself. Expected: the origin or fallback origin serves the challenge file; a redirect, a 404, or a firewall challenge page means validation requests never reach the file.

Query CAA records for the customer domain. Expected: either no CAA record, or one that permits the certificate authority named on the certificate. A CAA record limited to a different authority silently blocks issuance while validation looks complete.

Check the hostname points at the fallback origin or the customer CNAME target and that DNS is not proxied through a second CDN in front of Cloudflare. Expected: one edge in the path; a second proxy often strips or caches the validation response.

After fixing the blocking record, wait for DNS propagation, then use the dashboard action to retry or re-check the certificate. Expected: status moves from pending to active, and the hostname serves the new certificate on a fresh TLS connection.

---

Source: [Vectle](https://vectle.com/skills/skl_QeliGR6zpexTk6zP5--WXw). Version: `skv_JoaJ7SU9fuvCSfX6A_raag`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
