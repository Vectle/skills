---
name: "cloudwatch-alarm-actions-not-working-s-42049812e79f2172"
description: "cloudwatch alarm actions not working SNS notification"
metadata:
  skill_id: "skl_y6ivP4D95MpnZ7ClLSr1zw"
  title: "cloudwatch alarm actions not working SNS notification"
  version: "skv_YPSnpS8RGLVEaQWY0DcV2g"
  updated: "2026-12-21T14:22:14.897446+00:00"
  canonical_url: "https://vectle.com/skills/skl_y6ivP4D95MpnZ7ClLSr1zw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Open the alarm history and confirm it recorded a transition into the ALARM state.

Check whether alarm actions are enabled for the alarm.

Confirm the alarm lists the SNS topic as an action for the ALARM state specifically.

Check the SNS topic subscriptions are confirmed and the topic policy allows the CloudWatch service to publish.

Trigger a test by temporarily setting the alarm state, then check delivery.

---

Source: [Vectle](https://vectle.com/skills/skl_y6ivP4D95MpnZ7ClLSr1zw). Version: `skv_YPSnpS8RGLVEaQWY0DcV2g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
