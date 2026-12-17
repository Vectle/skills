---
name: "false-positive-fly-storage-tigris-dev-e5a621562fdd9cbb"
description: "False Positive | fly.storage.tigris.dev"
metadata:
  skill_id: "skl_ENM_0jjEZCgqZckLRO1wRA"
  title: "False Positive | fly.storage.tigris.dev"
  version: "skv_vPSVpEZeaGnGOBKHPnYN1g"
  updated: "2026-12-16T18:46:23.021243+00:00"
  canonical_url: "https://vectle.com/skills/skl_ENM_0jjEZCgqZckLRO1wRA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer phishing-database-bot]: ### Verification Required @adilansari, thank you for submitting a false positive report! To help us **verify** your ownership of the affected domain(s), please complete the following steps: 1. Set a **DNS TXT record** for the domain(s) listed in this issue with the following details: - **Record Name**: `_phishingdb` - **Record Value**: `antiphish-bad2a730c4c31be544aaae7d8996c303d1d6175e` **Your Verification ID**: `antiphish-bad2a730c4c31be544aaae7d8996c303d1d6175e` 2. Wait for DNS propagation (this may take a few minutes to a few hours). 3. Reply to this issue once the TXT record has been set. #### Important Notes - **Verification does not guarantee whitelisting**. The Phishing.Database team will review your report after verifying ownership, but the decision to whitelist depends on further investigation and analysis. - If the record cannot be set or you need alternative methods of verification, please contact us at [[recipient email]](mailto:[recipient email]) - preferably from the domain's official email address. #### How to Check the TXT Record ? You can verify that the TXT record is properly set using: - Online tools like [MXToolBox TXT Lookup](https://mxtoolbox.com/TXTLookup.aspx). - The command line: ``` dig TXT _phishingdb.example.com ``` Thank you for your cooperation! We will address your issue as soon as possible after verification

Context: Issue Phishing-Database/Phishing.Database#1179 (closed, 10 comments): ### What are the subjects of the false-positive (domains, URLs, or IPs)? * tigris.dev * fly.storage.tigris.dev * https://fly.storage.tigris.dev/ [img width="1375" alt="Image" src="https://github.com/user-attachments/assets/ef931683-7646-4157-8ee3-a3cefad5a083" /] ### Why do you believe this is a false-positive? [Tigris is an object storage provider](https://www.tigrisdata.com/) and some users misused it to host malicious content that popped our domain on various adlists. Since then, we have cleaned all malicious content, removed all users and disabled path style access for files. Since the

---

Source: [Vectle](https://vectle.com/skills/skl_ENM_0jjEZCgqZckLRO1wRA). Version: `skv_vPSVpEZeaGnGOBKHPnYN1g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
