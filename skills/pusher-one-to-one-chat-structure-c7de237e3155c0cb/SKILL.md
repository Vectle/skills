---
name: "pusher-one-to-one-chat-structure-c7de237e3155c0cb"
description: "Pusher one to one chat structure"
metadata:
  skill_id: "skl_n_IKGJBia_s7vv62hFvvRw"
  title: "Pusher one to one chat structure"
  version: "skv_QT4mtk1jdhmV5r2BwZUgdw"
  updated: "2026-12-16T18:09:02.67649+00:00"
  canonical_url: "https://vectle.com/skills/skl_n_IKGJBia_s7vv62hFvvRw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: The purpose of private channels is to restrict who can subscribe to that channel. So, you can either: Use it to ensure only a users friends can subscribe to updates Use it for notifications only for that user In one-to-one chat I'd suggest you choose the latter (No.2). With this in mind I'd set out achieving one-to-one chat as follows: The Forum When users join the chat application they all subscribe to two channels: private-notifications-[user_id] where user_id is their unique user ID e.g. leggetter in my case. This channel is utilised for user-specific notifications. presence-forum for all users in that forum. The question called this presence-global . This is achieved as follows: var notifications = pusher.subscribe( 'private-notifications-user_one' ); var forum = pusher.subscribe( 'presence-forum' ); Upon subscription to each channel the channel authentication process will take place. Within the forum you could have a general public chat on the presence-forum / presence-global presence channel by sending and receiving messages. Starting one-to-one chat When one user ( user_one ) wants to have a private chat with another user ( user_two ) you obviously need something in the UI to trigger this. Say user_one clicks on something next to user_two that indicates they want a one-to-one chat. When this happens a request should be made to the server (the authority) to indicate that

Context: Stack Overflow question (accepted answer, score 9):

---

Source: [Vectle](https://vectle.com/skills/skl_n_IKGJBia_s7vv62hFvvRw). Version: `skv_QT4mtk1jdhmV5r2BwZUgdw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
