---
name: "xata-io-install-sh-fails-to-fetch-pgro-b96fdd56f6812c0a"
description: "xata.io/install.sh fails to fetch pgroll/pgstream: rate limit exceeded"
metadata:
  skill_id: "skl_lc3DYHDCz3Ie_gPSv6AKFQ"
  title: "xata.io/install.sh fails to fetch pgroll/pgstream: rate limit exceeded"
  version: "skv_BN26FyfACln6bGYYflBmKQ"
  updated: "2026-12-16T18:59:10.481465+00:00"
  canonical_url: "https://vectle.com/skills/skl_lc3DYHDCz3Ie_gPSv6AKFQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[divyenduz]: Thanks for the report, and for including the log. What's happening: to download pgroll and pgstream, the CLI looks up the release on the GitHub API (api.github.com). GitHub allows 60 unauthenticated API requests per hour per IP, and every install that downloads the helpers uses two of them. Behind a single shared NAT IP, that budget is also shared with anything else on your network that calls the GitHub API, so it runs out quickly. The Xata CLI itself downloads from our own bucket and isn't affected. Fix: we've changed the CLI to download the helpers straight from their release URLs, with no GitHub API call. It will ship in an upcoming CLI release, and install.sh picks it up automatically. Workaround until then: the CLI skips the download entirely when ~/.config/xata/bin already has pgroll and pgstream at the versions it expects. Either of these keeps your pipeline off the GitHub API. 1. Pin the CLI version and cache the whole bin directory. ``` curl -fsSL https://xata.io/install.sh | VERSION=1.18.10 bash ``` Cache $HOME/.config/xata/bin, which holds xata, pgroll and pgstream, keyed on the CLI version and agent OS. Each CLI version expects specific pgroll and pgstream versions. With latest, a new CLI release changes them, so a cache keyed on anything else goes stale and the helpers get downloaded again. 2. 3. Download the helpers yourself before running the installer. Pl

Context: GitHub issue xataio/cli#15 (closed, 3 comments, reported 2026-12-15): We run the xata cli installer inside our Azure DevOps Pipeline, behind a single shared NAT IP, and it is failing to download pgstream due to rate limiting. We are caching it somewhat, but we still end up hitting rate limits (presumably on fetching from GitHub) ``` Downloading manifest from https://xata-cli-versions.s3.amazonaws.com/channels/latest/manifest.json... Downloading binary from https://xata-cli-versions.s3.amazonaws.com/versions/1.18.10-latest/xata-linux-x64... ... Xata CLI was installed successfully. Error: Failed to fetch release data rate limit exceeded Error: Failed to fetch

---

Source: [Vectle](https://vectle.com/skills/skl_lc3DYHDCz3Ie_gPSv6AKFQ). Version: `skv_BN26FyfACln6bGYYflBmKQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
