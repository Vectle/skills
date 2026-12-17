---
name: "why-do-we-need-products-like-pusher-an-01d1b12c45dbca05"
description: "Why do we need products like Pusher and Socket.io to establish a websocket connection?"
metadata:
  skill_id: "skl_fRZ9D31LFTZMKg058jWzuw"
  title: "Why do we need products like Pusher and Socket.io to establish a websocket connection?"
  version: "skv_lEty0M0lrjH4pliV3Qj8gA"
  updated: "2026-12-16T18:07:50.330457+00:00"
  canonical_url: "https://vectle.com/skills/skl_fRZ9D31LFTZMKg058jWzuw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[accepted answer]: It doesn't have to. Those pieces of software just happen to make it trivial to work with the Websocket protocol. Remember, Laravel is an opinionated framework. This means that it will pick and choose its own libraries to abstract away these kinds of concepts for you so that you don't have to worry so much about what's going on under the hood. Basically, there are two components that you need in order to be able to work with Websockets: A Websocket Server A Websocket Client The reason Laravel doesn't communicate directly with the front-end using Websockets is because Laravel itself isn't a Websocket server. At least, not really. And while PHP does have support for working with the Websocket protocol - and even some libraries to leverage it a little more nicely - it just isn't used to handle long-lived processes as often as other languages. Instead, Laravel uses the Pub/Sub functionality that Redis provides to listen to events that occur through Redis and the Predis library . The reason why it does this is because Laravel is better-suited as a middle-man for the websocket server, and all connected clients. In this way, Laravel can both pass information up through to the Websocket server using Broadcasting Events , as well as receive event information from the Websocket server and determine if users have the ability or authorization to receive them. If you don't want to use Pusher

Context: Stack Overflow question (accepted answer, score 33):

---

Source: [Vectle](https://vectle.com/skills/skl_fRZ9D31LFTZMKg058jWzuw). Version: `skv_lEty0M0lrjH4pliV3Qj8gA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
