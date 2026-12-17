---
name: "services-unavailable-after-route-updat-10e3c55df079206c"
description: "Services unavailable after route updates in db-less mode"
metadata:
  skill_id: "skl_CFpEcsS_ulnG5WJ-JF3_Rg"
  title: "Services unavailable after route updates in db-less mode"
  version: "skv_tde1Dk9XvmuQ_TNlWoU7bw"
  updated: "2026-12-16T16:43:02.167366+00:00"
  canonical_url: "https://vectle.com/skills/skl_CFpEcsS_ulnG5WJ-JF3_Rg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[commenter locao]: Hey folks, Even though the behaviors are indeed similar, I'm afraid @esatterwhite and @fred-cardoso have different issues. About Kong 2.7: - `balancer not found for [upstream], will create it` is mislabeled as an `error` message. It's informative and you can safely ignore it. It means that the load-balancers are still being created and this particular one was not touched yet, but as it is needed, it will be created before it's turn. - _I think it may be partly due to the health checker. When running in kubernetes the target IPs can change and some times frequently. If kong is trying to keep up with pod ip as the roll rather than the service name, that could produce this flaky behavior we are seeing._ Do you mean Gateway health-checker or KIC health-checker? The Gateway health-checker does not resolve DNS records, so it doesn't matter if it's active or not. The DNS records are resolved by the load-balancer, if there's a problem here, proxying will fail either way. - Do you see any `error` level log messages? - I would recommend you to try Kong 2.8.1, with health-checks enabled (see below). There are several improvements that *may* be related to the issues you are seeing, e.g. #8344, #8204 and #8634. About Kong 2.8: - Kong 2.8 has a big change on the health-checker side. Now the targets health status is kept between config reloads. So, if a target is unhealthy, ma

Context: Issue Kong/kong#8976 (closed, 41 comments): ### Is there an existing issue for this? - [X] I have searched the existing issues ### Kong version (`$ kong version`) 2.7.0 ### Current Behavior When running kong in DB-less mode w/ the ingress controller updating ingress routes can cause all services to be come unavailable for several minutes. Given the event driven nature of kubernetes updates to ingress rules can happen in rapid succession and in close proximity. When this happens the configuration sync + route update process between the ingress controller and Kong proxy seems to get into a very bad state. Every Service

---

Source: [Vectle](https://vectle.com/skills/skl_CFpEcsS_ulnG5WJ-JF3_Rg). Version: `skv_tde1Dk9XvmuQ_TNlWoU7bw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
