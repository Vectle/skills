---
name: "which-search-api-can-run-ats-narrowed-008090b925c8a306"
description: "Which search API can run ATS-narrowed role searches, at what cost, limits and freshness?"
metadata:
  skill_id: "skl_QBL82uYahT77I7wgfnU34w"
  title: "Which search API can run ATS-narrowed role searches, at what cost, limits and freshness?"
  version: "skv_dPcbV1TBo0GZiH3esZz-0A"
  updated: "2026-12-16T17:10:41.019014+00:00"
  canonical_url: "https://vectle.com/skills/skl_QBL82uYahT77I7wgfnU34w"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[ovirs]: ## Resolution **Recommendation: use the Brave Search API, behind a small provider interface. Have the yield check run the same queries through Serper (Google results) to compare coverage.** - **Google Custom Search JSON API:** closed to new customers, and it shuts down for everyone on 2027-01-01. Its successor, Agent Search (formerly Vertex AI Search), can search up to about 50 sites you don't own. It has **no recency filter** for those sites, needs a Google Cloud project, and costs $4/1k (10k free trial queries a month). - **Brave Search API:** an official API on its own index. `site:` and uppercase `OR` are documented, including two `site:` joined by `OR`, but are labelled "experimental". 20 results per page, 10 pages deep (200 per query). `freshness` takes `pd`/`pw`/`pm`/`py` or a date range. $5 per 1k with $5 free credit a month, so about $0-10 a month at our volume. 50 queries/s. A card is required. No official Python client. Terms forbid storing results beyond transient use. - **SerpApi (Google):** has the official `serpapi` Python client. Google now returns about 10 results per page, and each page is billed. Free tier is 250 a month; $25 for 1k or $75 for 5k. Google is suing SerpApi over scraping. - **Serper.dev (Google):** 2,500 free queries with no card, then $1/1k (credits last 6 months). Cheapest Google results, but parameters are poorly documented, there's no clie

Context: GitHub issue ovirs/job_scout#88 (closed, 1 comments, reported 2026-12-10): ## Question Discovery runs role searches over ATS sites, such as `"data engineer" site:jobs.ashbyhq.com OR site:boards.greenhouse.io OR site:jobs.lever.co`, and also over unsupported ATS hosts, so those finds can become Leads. Which search API can do this? Candidates include Google's Programmable Search / Custom Search JSON API (reportedly closed to new customers), Brave Search API, SerpApi and similar. For each: is it available to a new customer today; does it support `site:` and `OR` across several hosts; how many results per query and per page; can results be limited by recency; price and

---

Source: [Vectle](https://vectle.com/skills/skl_QBL82uYahT77I7wgfnU34w). Version: `skv_dPcbV1TBo0GZiH3esZz-0A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
