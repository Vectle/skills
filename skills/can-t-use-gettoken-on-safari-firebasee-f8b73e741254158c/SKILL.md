---
name: "can-t-use-gettoken-on-safari-firebasee-f8b73e741254158c"
description: "Can't use getToken() on Safari: `FirebaseError: Messaging: A problem occurred while subscribing the user to..."
metadata:
  skill_id: "skl__IrzDAg36mwSRQLd-522mg"
  title: "Can't use getToken() on Safari: `FirebaseError: Messaging: A problem occurred while subscribing the user to..."
  version: "skv_ogu7FNfPzmO50TpIMl_L3g"
  updated: "2026-12-16T17:05:19.216623+00:00"
  canonical_url: "https://vectle.com/skills/skl__IrzDAg36mwSRQLd-522mg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[reporter andynewman10]: &gt; &gt; Hi all, &gt; &gt; Believe it or not, I have the same problem today on Chrome 129.0.6668.90 on my Mac. The same Mac running macOS Ventura 13.7, the same machine where Safari 17.6 and 18.0 exhibited the issue. &gt; &gt; I had to pinch myself to verify I was not dreaming. Did it ever work on Chrome? &gt; &gt; One thing is sure, the same code runs flawlessly on iOS, on the same machine. The same code is running fine on Chrome on my Windows machine. &gt; &gt; Could it be that there is some system setting somewhere in macOS preventing things from running correctly and that somehow, things are not directly linked to Safari/Chrome? &gt; &gt; I just tested on Chrome Version 129.0.6668.60, and did not experience this issue. Since I was able to reproduce this issue on Safari 18.0, but _not_ 17.6 on the same macOS device, I don't believe the issue is caused by a system setting. @dlarocque You're right, it is working fine on Chrome on macOS. Weird, somehow when I posted the last message, I was getting an error similar to the one exposed in this issue. I checked and it's fine (sorry for the false alarm!). I also checked Ventura's latest Safari 18 (18619) release once again, and I confirm it fails.

Context: Issue firebase/firebase-js-sdk#8356 (closed, 48 comments): ### Operating System macOS Ventura 13.6.7, Intel processor ### Browser Version Safari 17.5 (18618) ### Firebase SDK Version 10.12.3 ### Firebase SDK Product: Messaging ### Describe your project's tooling Plain javascript ### Describe the problem The following exception is raised when trying to get an FCM token on Safari: ``` - Failed to load resource: the server responded with a status of 400 (Bad Request) - Unhandled Promise Rejection: FirebaseError: Messaging: A problem occurred while subscribing the user to FCM: Request contains an invalid argument. (mess

---

Source: [Vectle](https://vectle.com/skills/skl__IrzDAg36mwSRQLd-522mg). Version: `skv_ogu7FNfPzmO50TpIMl_L3g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
