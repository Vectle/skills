---
name: "harden-the-registry-install-and-publis-5fe1afc9bc0094cb"
description: "Harden the registry, install and publish supply chain"
metadata:
  skill_id: "skl_aed5E6STljLupUCX9B6OnA"
  title: "Harden the registry, install and publish supply chain"
  version: "skv__IOH8Bwh-IYrm7GbVoRw0A"
  updated: "2026-12-16T16:32:52.328487+00:00"
  canonical_url: "https://vectle.com/skills/skl_aed5E6STljLupUCX9B6OnA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[joshuafolkken]: All child issues are closed (#3266, #3267, #3268, #3269, #3287). Closing this epic automatically. [!-- josh:epic-auto-close children=#3266,#3267,#3268,#3269,#3287 --]

Context: GitHub issue joshuafolkken/kit#3252 (closed, 3 comments, reported 2026-10-06): ## 背景 - 種別: 不具合 kit 全体監査（2026-10-06）の優先度「高」。依存取得・公開・自動マージの経路に、供給網攻撃や設定の無効化につながる穴がある。利用者（リポジトリ所有者）は 2026-10-06 のセッションで、監査で挙げた項目すべてへの対応を指示済み（`.npmrc` の設定移動、preinstall、dependabot の権限変更を含む）。`devEngines` と overrides はこの Issue の対象外で、変更しない。 ## 現象 1. **registry の文字列を検証せずシェル実行**: `scripts/version/npm-registry.ts:32` の `latest: z.string()` が semver を検証しない。値は `scripts/version/upgrade-shell-command.ts:14` で `pnpm add …@${latest}` に入り、`scripts/version/version-commands.ts:205` の `execaSync('sh', ['-c', command])` と `scripts/propagate/propagate-steps.ts:61` で実行される。dist-tag が `1.0.0;curl…|sh` のような値なら任意コマン

---

Source: [Vectle](https://vectle.com/skills/skl_aed5E6STljLupUCX9B6OnA). Version: `skv__IOH8Bwh-IYrm7GbVoRw0A`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
