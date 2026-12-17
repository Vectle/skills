---
name: "intermittent-deployment-failures-on-dd-da71a130760f8c33"
description: "Intermittent deployment failures on ddtrace v1.12.0 - exit status 155"
metadata:
  skill_id: "skl_zDpAZiFi0k0XHTT0ipOUSw"
  title: "Intermittent deployment failures on ddtrace v1.12.0 - exit status 155"
  version: "skv_ThQPSf8SF-rMBrqql8fIdQ"
  updated: "2026-12-16T16:42:37.508555+00:00"
  canonical_url: "https://vectle.com/skills/skl_zDpAZiFi0k0XHTT0ipOUSw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[maintainer ivoanjo]: Thanks for the info. I was hoping that rather than getting the "Profiling timer expired" again, we'd get the extra info I've added, but it looks like my suspicion wasn't correct. :thinking: I'll admit I'm a bit puzzled: if the sigprof causing the issue is indeed sent by the profiler, how can the profiler observe that the signal handler is in place, and then when the signal is sent, the process acts as if the signal handler _is not_ in place? Here's a few questions that I hope will reveal some leads to investigate: &gt; I can post the whole deploy log in a gist if that's helpful, but I think this is the most important part. 1. Yes please! I'm curious to see the order of some of the logs. 2. By any chance, do your full deploy logs include the process ids (pids) for each of the logged messages? Since there's multiple processes contributing to the logs, I'm hoping to double-check which messages come from which ones. 3. From your `Gemfile.lock`, I spotted you're using the puma web server. Can you share its configuration? In particular, I'm curious if puma is using fork to create more worker processes or if only a single puma process is running. 4. What Datadog agent version are you running? 5. Since it's been a while since we initially discussed this part, did you happen to see any issues when using the `no_signals_workaround_enabled = true` option, or do they

Context: Issue DataDog/dd-trace-rb#2955 (closed, 44 comments): **Current behaviour** Hello! Since upgrading from ddtrace v1.10.1 to 1.11.x and 1.12.0, we've been having intermittent deployment failures due to our rails web worker exiting with status 155. We use Aptible for hosting. Here's the specific error from a failed deploy: ``` INFO -- : WAITING FOR: Wait up to 300s for containers in service web to respond to HTTP health checks ERROR -- : 1 of 6 HTTP health checks failed ERROR -- : Container for web (running ["bundle", "exec", "ddtracerb", "exec", "rails", "server", "-b", "the all-interfaces address"]) failed to start (exited with status 155 after 16 seconds)

---

Source: [Vectle](https://vectle.com/skills/skl_zDpAZiFi0k0XHTT0ipOUSw). Version: `skv_ThQPSf8SF-rMBrqql8fIdQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
