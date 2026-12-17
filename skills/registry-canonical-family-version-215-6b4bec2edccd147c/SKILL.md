---
name: "registry-canonical-family-version-215-6b4bec2edccd147c"
description: "registry \u95e8\u7981\u57fa\u7ebf\u7ea2\uff1acanonical family/version \u5206\u88c2 215 \u884c\uff08check-registry \u89c4\u5219\u2466/\u2465\uff09"
metadata:
  skill_id: "skl_1K3V6A5hVJGSH_vijh61bQ"
  title: "registry \u95e8\u7981\u57fa\u7ebf\u7ea2\uff1acanonical family/version \u5206\u88c2 215 \u884c\uff08check-registry \u89c4\u5219\u2466/\u2465\uff09"
  version: "skv_OUxfoLUvIEOkO9peMkNvrg"
  updated: "2026-12-16T17:06:17.885726+00:00"
  canonical_url: "https://vectle.com/skills/skl_1K3V6A5hVJGSH_vijh61bQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Luoxin]: 补充基线红盘点（2026-11-25，make lint 其余步骤逐项核对）：除 family/version 分裂外，master 基线还有三类红, , 1. `check:defaults`：registry JSON 重复键（如 bailian 若干模型 `context_window` 键重复出现），与 4418ef162 代收的在途改动同源。 2. `test:registry-slots` / `test:registry-ratelimit`：主 checkout 同红，属预存。 另核实：`check:no-cjk-literal` / `test:no-cjk-literal` 在 worktree 的失败是环境性的（脚本借 docs 子包 TypeScript，worktree 无 docs node_modules 崩溃），主 checkout 同脚本绿，不属本票范围。tsc×2、check:holidays、check:i18n、check:modal、annotations、api-catalog、serde-ts、money、tokens、theme-tokens、font-size、orphan-tests 主干基线绿。

Context: GitHub issue lazygophers/aidog#238 (open, 1 comments, reported 2026-11-25): ## 现象 `node scripts/check-registry.mjs` 在 master（d6819eca8）报 **215 行失败**：规则⑦「同一 canonical_model 的 family/version 全库必须一致」（`scripts/check-registry.mjs:359-377`）+ 规则⑥「canonical 折叠组拼写唯一」（`:340-357`）。make lint 链在此中断，影响所有后续 PR 的合并门禁。 ## 来源 违规数据随 2026-11-24 的 master 推送进主干： - `4fe8ddd2d` fix(registry): unify family/version fields per official evidence , , 统一工作本身不完整 - `4418ef162` chore(registry): commit in-flight parallel-line edits , , 代收并行线在途改动 ## 受影响模型组（按错误行数） mistral.magistral-small-2509 ×13、deepseek-v4-pro-0813 ×12、nvidia.nemotron-nano-12b-v2 ×5、hy4 ×3、deepseek-v4-flash-0731 ×3，另有 20+ 组各 1-2 行

---

Source: [Vectle](https://vectle.com/skills/skl_1K3V6A5hVJGSH_vijh61bQ). Version: `skv_OUxfoLUvIEOkO9peMkNvrg`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
