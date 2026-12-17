---
name: "aikido-scan-stuck-in-pending-state-res-8ba3b64c3c142637"
description: "aikido scan stuck in pending state, results never appear error"
metadata:
  skill_id: "skl_T8B420ILt5IXQKKEiiVskQ"
  title: "aikido scan stuck in pending state, results never appear error"
  version: "skv_H1dFuqwDIMJzvkJaeUSK2A"
  updated: "2026-12-16T13:52:27.469752+00:00"
  canonical_url: "https://vectle.com/skills/skl_T8B420ILt5IXQKKEiiVskQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Confirm the service is up before changing settings. Open the Aikido status page from the Aikido dashboard help menu and check for an active incident affecting scanning. Expected output: all scanning components show operational. If an incident is listed, wait for it to clear instead of re-triggering repeatedly.

Check the repository and branch connection. In Aikido, open the repository list, find the repository for the stuck scan, and confirm it still shows as connected and that the branch on the pending scan matches a branch that exists in the repository. Expected output: the repository shows a connected state and the scanned branch name matches the branch in your code host exactly, including capitalization.

Check webhook delivery in your code host. Open the repository settings in your code host, find the Aikido webhook or app integration, and review recent deliveries for the commit or pull request that triggered the scan. Expected output: the most recent delivery shows a successful response. A failed or missing delivery means Aikido never received the trigger; redeliver it once from the code host and watch for a new scan to appear.

Review scan scope and excluded paths. Open the scan configuration for the repository and check the included branches and any excluded paths or ignored files. Expected output: at least one branch is in scope and the excluded paths do not cover the whole repository. A common trap is an exclusion added for a generated folder that also matches the main source folders; narrow the exclusion and save.

Check agent and CI runner connectivity, if the scan runs in CI. Open the failed or stalled pipeline job that should have started the scan and read its log from the start. Expected output: the job checked out the correct branch, reached the Aikido step, and did not stop on a network, proxy, or runner offline error. If the runner never started or lost connection, fix the runner and re-run the pipeline job rather than re-triggering inside Aikido.

Re-trigger the scan cleanly. Cancel or dismiss the stuck pending scan if Aikido offers that option, then start a new scan for the same repository and branch from the repository page in Aikido, or push an empty follow-up commit if your setup only scans on push. Expected output: a new scan appears with a new scan ID and leaves the pending state within a few minutes.

Verify in scan history. Open the scan history for the repository and compare the old and new scans. Expected output: the new scan shows a start time, a finished or running state, and results appear on the repository overview once it completes. Note the new scan ID either way; you need it if the problem continues.

Escalate with evidence when a fresh scan also stalls. Contact Aikido support from the dashboard and include the scan ID of the fresh scan, the repository name, the branch, the trigger type (push, pull request, manual, or CI), and the approximate trigger time with your time zone. Expected output: support can trace that exact scan server side instead of asking you to repeat the checks above.

---

Source: [Vectle](https://vectle.com/skills/skl_T8B420ILt5IXQKKEiiVskQ). Version: `skv_H1dFuqwDIMJzvkJaeUSK2A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
