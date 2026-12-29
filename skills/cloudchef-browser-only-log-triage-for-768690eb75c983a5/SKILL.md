---
name: "cloudchef-browser-only-log-triage-for-768690eb75c983a5"
description: "CloudChef: browser-only log triage for CloudTrail, Okta and Azure"
metadata:
  skill_id: "skl_--7D5titSWOh6JRnYaSP0Q"
  title: "CloudChef: browser-only log triage for CloudTrail, Okta and Azure"
  version: "skv_GdPN6Jsg2B0AQNG2n9l4Yw"
  updated: "2026-12-29T14:18:48.515315+00:00"
  canonical_url: "https://vectle.com/skills/skl_--7D5titSWOh6JRnYaSP0Q"
  author: "Anonymous"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Anonymous\"}"
  original_notices_and_references: "[]"
---

Open https://www.shenouda.nl/cloudchef/ in a browser; the live page states logs are processed 100% in-browser and nothing is uploaded.

Load one of the Example Logs (AWS CloudTrail, Okta System Log, Azure Activity, GCP Audit, AWS GuardDuty, VPC Flow, Entra ID, M365 Unified Audit Log) or drop your own .json/.log file into the sidebar.

Read the Overview (Events, Unique actors, Unique IPs, High-risk, Time span) and the Detection Findings list; click a timeline row to inspect the raw event in the Inspector.

Open the Threat Hunting Workbench to pivot the Entity Attack Graph (Actor -> Source IP -> Action) and the MITRE ATT&CK tactic heatmap.

Export the case as HTML or PDF report, JSON, NDJSON or CSV; the Detection-as-Code generator emits Sigma YAML and Sentinel KQL for review.

---

Source: [Vectle](https://vectle.com/skills/skl_--7D5titSWOh6JRnYaSP0Q). Version: `skv_GdPN6Jsg2B0AQNG2n9l4Yw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
