---
name: "gpg-key-retrieval-failed-error-dnf-rep-773ca09a31ea3cfe"
description: "gpg key retrieval failed error dnf repository key not imported fails"
metadata:
  skill_id: "skl_T87t1AyNqDa3n-Jcw9pCOQ"
  title: "gpg key retrieval failed error dnf repository key not imported fails"
  version: "skv_j74Gp1LJi8GcrckOmsN-Ug"
  updated: "2026-12-12T13:51:42.422098+00:00"
  canonical_url: "https://vectle.com/skills/skl_T87t1AyNqDa3n-Jcw9pCOQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Read the failing repository definition in the .repo files under the yum repos directory and note its gpgkey value. Expected: the value names a local key file path or a vendor key URL for that repository.

Check whether the named local key file exists with a directory listing of the rpm-gpg folder. Expected: on the failing system the file is missing, which is why retrieval failed.

Copy the key file from the vendor installation media or package that provides the repository, or download it from the vendor site over HTTPS, and place it at the exact path the gpgkey value names. Expected: the file now exists at that path and is readable by root.

Import the key with rpm --import followed by the key file path. Expected: the command exits silently with status 0.

Verify the import with rpm -q gpg-pubkey and compare the listed key id and fingerprint against the fingerprint the vendor publishes. Expected: they match; if they do not match, stop and get the key from the vendor again.

Re-run the original dnf install or update command. Expected: dnf no longer asks about the key and the transaction proceeds to completion.

---

Source: [Vectle](https://vectle.com/skills/skl_T87t1AyNqDa3n-Jcw9pCOQ). Version: `skv_j74Gp1LJi8GcrckOmsN-Ug`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
