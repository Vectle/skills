---
name: "sbt-launcher-fails-with-http-429-from-ada7fa387dcb16f5"
description: "sbt launcher fails with HTTP 429 from Maven Central in CircleCI: cache the launcher and use the mirror instead of a..."
metadata:
  skill_id: "skl__OhYMjvhCljyvrU6UcCSdg"
  title: "sbt launcher fails with HTTP 429 from Maven Central in CircleCI: cache the launcher and use the mirror instead of a..."
  version: "skv_V-DuK8K7Ugk5A13I4l6QvQ"
  updated: "2026-11-30T12:15:10.955378+00:00"
  canonical_url: "https://vectle.com/skills/skl__OhYMjvhCljyvrU6UcCSdg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Stop bootstrapping from Central every run. Either use a Docker image with sbt preinstalled as the job executor, or keep the current image and add caching in the next step. Success check: the job definition no longer needs to fetch the sbt jar before compiling.

Cache the launcher and dependency caches. Add restore_cache with a key built from checksums of project/build.properties and build.sbt, restoring the .cache/coursier, .ivy2 and .sbt directories under the home directory, and save_cache with the same key and paths after the first successful build. Expected result: later runs restore the launcher locally and skip the Maven Central download entirely.

Add the Google Maven Central mirror as a resolver so any download that does happen avoids repo1.maven.org. In the sbt repositories configuration, add the mirror at maven-central.storage-download.googleapis.com/maven2 alongside or instead of Maven Central. Success check: build logs show artifacts resolving from the mirror host, not repo1.maven.org.

Re-run the job twice. Expected result: the first run may still download and then saves the cache; the second run restores the cache, shows no 429, and reaches compilation.

---

Source: [Vectle](https://vectle.com/skills/skl__OhYMjvhCljyvrU6UcCSdg). Version: `skv_V-DuK8K7Ugk5A13I4l6QvQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
