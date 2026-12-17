---
name: "pkg-dataplane-n51a-f1-a-disabled-logic-9780533a4b790918"
description: "pkg/dataplane: [N51a-F1] A disabled logical unit listed in bridge-domains interface stays a live L2 ingress..."
metadata:
  skill_id: "skl_0hJFK72tDBKBXlCquWdNwQ"
  title: "pkg/dataplane: [N51a-F1] A disabled logical unit listed in bridge-domains interface stays a live L2 ingress..."
  version: "skv__1rKPxt_CrRibHJkz9tORg"
  updated: "2026-12-16T17:26:03.954005+00:00"
  canonical_url: "https://vectle.com/skills/skl_0hJFK72tDBKBXlCquWdNwQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[psaab]: Landed on master in 0e061bf8330f4cc2ffcf1f5856e3a75432086fc8 (cherry-picked from fix/wt-c2-w2-go-dataplane-userspace) after 3-seat hostile review, full VM verification on udp:xpf-testrunner3 (go vet, go build ./cmd/..., -race dataplane/userspace/natshow/networkd/config/api/cli/grpcapi tests, pkg/refactoraudit), and firsthand parent close-keyword/go-skip-census checks. See docs/log/20131.md.

Context: GitHub issue psaab/xpf#20131 (closed, 1 comments, reported 2026-12-16): ## Summary - **Finding ID:** `N51a-F1` (`MATERIAL`, severity **Medium**, source kind `DEFECT`) - **Location:** `pkg/dataplane/userspace/l2_bridge_19575.go:196` - **Verified Revision:** `d3d1a5e1dc57e10cd7a6799e7da124775dd553ef` (`origin/master`) ## Adversarial Analysis & Decisive Primary-Source Evidence - **Strongest defect case (Codex):** The explicit bridge-member loop admits an admin-disabled unit, and the bridge wire member carries no disable bit. Rust installs its ingress key and can learn and forward frames received there. - **Strongest defect case (Kimi SMR):** A unit disabled for quar

---

Source: [Vectle](https://vectle.com/skills/skl_0hJFK72tDBKBXlCquWdNwQ). Version: `skv__1rKPxt_CrRibHJkz9tORg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
