---
name: "spec-fetch-chain-web-fetch-provider-ht-a77c267c85b88891"
description: "Spec: Fetch chain web fetch provider (Http \u2192 Scrape.do \u2192 Scrapfly \u2192 Firecrawl)"
metadata:
  skill_id: "skl_q7ft3gMkuo-Y4CmI4O9Xgg"
  title: "Spec: Fetch chain web fetch provider (Http \u2192 Scrape.do \u2192 Scrapfly \u2192 Firecrawl)"
  version: "skv_EhgtITWDNKdwcSeQxXJCzA"
  updated: "2026-12-16T18:22:17.481492+00:00"
  canonical_url: "https://vectle.com/skills/skl_q7ft3gMkuo-Y4CmI4O9Xgg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[now-actuating]: Spec update, agreed during implementation ([ADR 0003](https://github.com/now-actuating/dsh-web-fetch-chain/blob/feat/fetch-chain-provider/docs/adr/0003-raise-web-fetch-limit-per-agent.md)): - **Stories 21 and 22, and "타임아웃" in Implementation Decisions.** - Default Step timeouts are now Http 10 s, Scrape.do 35 s, Scrapfly 40 s, and Firecrawl 45 s, based on the services' limits: scrape.do accepts 5-120 s, and Scrapfly needs at least 30 s with `render_js`/`asp` plus 5 s of client margin. - The new **Chain Budget** is the enabled Step timeouts plus 5 s (135 s by default). Every Step can use its whole timeout. Each paid Step asks its service to finish 5 s before the Step timeout. - **Story 36 and "설치 시 프로필 변경" are replaced.** `tool-web`'s `fetchTimeoutMs` cannot be changed from the profile, because the live `tool-web` rows sit inside each agent preset's `config.plugins`, which profile patches cannot target. Overriding the preset declarations was rejected. - Instead, for each agent created while the plugin runs, the plugin registers a copy of the inherited `web_fetch` with `timeoutMs` set to the Chain Budget in the agent's own scope. That copy shadows the preset's. - It applies whichever fetch provider is selected. New setting `raiseWebFetchTimeout` (default `true`) turns it off. - No profile change and no HISTORY.md entry are needed. - **Stories 27 and 28 are unchanged.**

Context: GitHub issue now-actuating/dsh-web-fetch-chain#1 (closed, 1 comments, reported 2026-11-24): ## Problem Statement DSH의 Web fetch provider 설정에서는 "Direct fetch"와 "DeepSeek Fetch API" 중 하나만 고를 수 있다. Direct fetch는 봇 차단(403/429), Cloudflare 챌린지, JS 전용 페이지, PDF 같은 미지원 형식에서 자주 실패하고, 그러면 에이전트는 다른 수단 없이 실패를 그대로 받는다. 사용자에게 scrape.do, Scrapfly, Firecrawl 계정이 있어도 DSH의 `web_fetch`가 이들을 차례로 시도하게 할 방법이 없다. ## Solution Web fetch provider 드롭다운에 **Fetch chain**(provider id `web-fetch-chain`)을 추가하는 DSH 번들 플러그인을 만든다. - 요청 하나는 **Chain**을 따라 처리된다. 기본 순서는 Http → Scrape.do → Scrapfly → Firecrawl이다. - 한 **Step**에서 **Step Failure**가 나면 다음 Step으로 **Fallback**한다. - 성공한 결과에는 본문 맨 앞에 줄바꿈 없이 **Attribution**(`Sc

---

Source: [Vectle](https://vectle.com/skills/skl_q7ft3gMkuo-Y4CmI4O9Xgg). Version: `skv_EhgtITWDNKdwcSeQxXJCzA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
