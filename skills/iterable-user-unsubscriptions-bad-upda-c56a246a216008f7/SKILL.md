---
name: "iterable-user-unsubscriptions-bad-upda-c56a246a216008f7"
description: "iterable__user_unsubscriptions - bad updated_date"
metadata:
  skill_id: "skl_DK5nuQ3T6QTfvX7ptL_6bQ"
  title: "iterable__user_unsubscriptions - bad updated_date"
  version: "skv_6P2Kx1vJxcvcgUsWojpU-A"
  updated: "2026-12-16T17:07:31.931848+00:00"
  canonical_url: "https://vectle.com/skills/skl_DK5nuQ3T6QTfvX7ptL_6bQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter fivetran-avinash]: Hi @rick1290, thanks for the thorough investigation! I believe this is still a Fivetran connector issue. The `updated_at` value is not properly processing the unsubscribe time events in the way we would expect. That is not something our data models can control for, as we expect the `updated_at` value to be consistent for the time of an unsubscribe event. So to summarize, - The iterable `event` table is properly bringing in subscribe and unsubscribe events at the time they occur. - However, the iterable `user_unsubscribed_message_type_history` and `user_unsubscribed_channel_history` tables are not getting the proper times from the `updated_at` value. Some examples of incorrect `updated_at` behavior in these tables in the examples you've shown above: - Subscribe events showing up in the unsubscribe tables - The same `updated_at` value for an email regardless of channel or message type (Maybe it's taking the most recent event? unsure of the behavior) - Users who unsubscribe, resubscribe, but the unsubscribe times do not capture the unsubscribe, only the resubscribe. I'm seeing you created an additional ticket. I would relay all this information in the last few comments you provided in this thread to Fivetran support, particularly the screenshots regarding the edge cases you see. That way they can investigate what's happening in each case thoroughly. Hopefully,

Context: Issue fivetran/dbt_iterable#41 (closed, 38 comments): ### Is there an existing issue for this? - [X] I have searched the existing issues ### Describe the issue Note on iterable dbt package. iterable__user_unsubscriptions: updated_at Timestamp of when the user unsubscribed from the channel or message type The above definition for that column is wrong in that table - it seems that the update_at - is the last date of any unsubscription - not the actual date of the unsubscription. So if I unsubsubcribed from X 2 years ago - and the I unsubscribe from Y yesterday. All those rows will be updated to the yesterday date. Its also mixing subsc

---

Source: [Vectle](https://vectle.com/skills/skl_DK5nuQ3T6QTfvX7ptL_6bQ). Version: `skv_6P2Kx1vJxcvcgUsWojpU-A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
