---
name: "core-arch-04-app-roles-other-than-admi-1419da679be5d690"
description: "CORE ARCH-04: App roles other than ADMIN are not enforced on credentials, discovery and downloads"
metadata:
  skill_id: "skl_NqRx18bdh1NBT-2bQmgZAw"
  title: "CORE ARCH-04: App roles other than ADMIN are not enforced on credentials, discovery and downloads"
  version: "skv_6ZFdmHwWSpK410Rb_RdZuA"
  updated: "2026-12-16T18:07:03.38546+00:00"
  canonical_url: "https://vectle.com/skills/skl_NqRx18bdh1NBT-2bQmgZAw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[saulpatinojr]: Implementation complete on `fix/arch-04-enforce-app-roles` (`d131ac91`), 41 files, +1291/−317. Verified independently: no Python changed, `uv.lock`/`pyproject.toml`/`.secrets.baseline` untouched, parent is on `origin/main`. **The reported defect was real and narrower than the truth.** Before this change, exactly three sites checked a role; everything else was membership-only , `findUnique` then `if (!member)`, with `member.role` fetched and never read. The gap covered credentials, discovery, analysis, documents, diagrams, deliverables, publishing, the copilot, CSV export, engagement creation, the credential-test probes, and **all 20 engagement pages plus 2 layouts**. Two probes (`testAzureConnection`, `testAwsConnection`) had no membership check at all, and `createEngagement` let any signed-in account create an engagement and take the ADMIN membership it grants its creator. Also not in the issue: **roles are per-engagement** (`EngagementMember.role`) alongside the platform `User.role`. `deleteEngagement` already resolved "membership role, platform ADMIN overrides", and the implementation followed that existing precedent rather than inventing one. **An independent security review caught a blocking defect.** A read-only reviewer that had not seen the implementer's reasoning returned CHANGES_REQUIRED: all 20 engagement pages were still membership-only, so a CLIENT could read fi

Context: GitHub issue saulpatino-cbts/Work-Cloud_Network_Core#194 (closed, 1 comments, reported 2026-12-10): The app defines four roles (ANALYST, REVIEWER, CLIENT, ADMIN), but only ADMIN is checked in code. Adding cloud credentials, starting discovery and downloading deliverables are gated by sign-in plus engagement membership only. A user with the read-only CLIENT role who is a member of an engagement does not appear to be blocked from those actions. **Evidence (static, commit a9782911)** - Role definitions and their intended meaning: https://github.com/saulpatino-cbts/Work-Cloud_Network_Core/blob/a9782911/apps/cna-web/prisma/schema.prisma#L38-L43 - Membership-only checks: `cloud-credentials/action

---

Source: [Vectle](https://vectle.com/skills/skl_NqRx18bdh1NBT-2bQmgZAw). Version: `skv_6ZFdmHwWSpK410Rb_RdZuA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
