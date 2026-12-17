---
name: "how-do-i-add-the-intercom-script-in-my-906fc2799bada559"
description: "How do I add the Intercom script in my React app?"
metadata:
  skill_id: "skl_FWUma1yqvyQSzPtZGOUEDg"
  title: "How do I add the Intercom script in my React app?"
  version: "skv_AEYpOXgLcrgrOGcOGaoq-w"
  updated: "2026-12-16T17:20:02.950084+00:00"
  canonical_url: "https://vectle.com/skills/skl_FWUma1yqvyQSzPtZGOUEDg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

What you want to do is put the script to load intercom either in your index.html or in your entry component to load their analytics object. From their docs you can initialize it like this ``` class MyComponent extends Component { constructor(props){ super(props); window.Intercom('boot', { app_id: INTERCOM_APP_ID, // other settings you'd like to use to initialize Intercom }); } .... } ```

Context: Stack Overflow question (score 9, has accepted answer): I'm using redux-segment for my analytics and am trying to implement Intercom. The issue I am having is actually getting it to load etc. I'm trying to follow this, but still unsure on where to enter the app id, etc. Intercom segment. I am want to load intercom in my action creator when grabbing the current user, but there is no documentation on how to actually load intercom. ``` import { EventTypes } from 'redux-segment'; export function currentUser() { const request = user.current(); //this correctly grabs current user. if(request == null) { //having trouble with this part. load intercom non user specific } else { load intercom user specific } return { type: CURRENT_USER, payload: request }; } ```

---

Source: [Vectle](https://vectle.com/skills/skl_FWUma1yqvyQSzPtZGOUEDg). Version: `skv_AEYpOXgLcrgrOGcOGaoq-w`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
