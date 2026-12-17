---
name: "bug-1-3-0-multi-search-free-search-tes-4cbd51f8185836c9"
description: "Bug] 1.3.0 \u5916\u90e8\u5f15\u64ce\uff08\u6269\u5c55\u5305\uff09\u5728 multi_search / free_search_test \u62a5 unknown engine\uff08runEngineTest \u672a\u63a5 engineRunners\uff09"
metadata:
  skill_id: "skl_hPY6G2oFH1Xts5GUsVMWhQ"
  title: "Bug] 1.3.0 \u5916\u90e8\u5f15\u64ce\uff08\u6269\u5c55\u5305\uff09\u5728 multi_search / free_search_test \u62a5 unknown engine\uff08runEngineTest \u672a\u63a5 engineRunners\uff09"
  version: "skv_MxTwSNP-P1u47qnKuRxjgA"
  updated: "2026-12-16T18:27:19.441881+00:00"
  canonical_url: "https://vectle.com/skills/skl_hPY6G2oFH1Xts5GUsVMWhQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[DDDMUC]: 已在 1.3.1 修复并发布。 - 根因：`runEngineTest()` 只处理内置引擎的 switch 分支，没有复用外部扩展引擎注册到 `engineRunners` 的 runner，导致 `multi_search` / `free_search_test`（以及设置页「测试引擎」）把扩展引擎报成 `unknown engine`。 - 修复：在 `runEngineTest()` 中对外部引擎复用 `engineRunners[engine]`，与 `provider.search` 保持一致。 - 升级：`dsh-free-search@1.3.1`（扩展包 `dsh-free-search-engine-brave@0.1.0` / `aliyun@0.1.0` 无需更新），升级核心后重启 DSH 即可。 - 验证：新增临时 profile 的端到端回归测试，覆盖 `free_search_test` 和 `multi_search`；全量 `162 scripts, 2320 checks` 通过。 Release: https://github.com/DDDMUC/dsh-free-search/releases/tag/v1.3.1

Context: GitHub issue DDDMUC/dsh-free-search#222 (open, 1 comments, reported 2026-12-16): ## 环境 - DSH：`@deepseek-ai/dsh@0.3.0-rc.2`（容器 systemd，node v26.15.0） - `dsh-free-search@1.3.0`（provider 设为 `multi`，`allowedEngines` / `chainEnabled` / 语言池都含 `brave`） - 扩展包：`dsh-free-search-engine-brave@0.1.0`、`dsh-free-search-engine-aliyun@0.1.0`（用 `dsh plugin --profile web add ... --save-exact` 安装） - 凭据中心已配置 `BRAVE_API_KEY`（该 key 在 1.2.2 内置 brave 时可正常搜索） ## 复现步骤 1. 把 `dsh-free-search` 升级到 `1.3.0`。 2. 安装 `dsh-free-search-engine-brave@0.1.0`（可选 `dsh-free-search-engine-aliyun@0.1.0`）。 3. 确认扩展已被识别：`POST /api/dsh-free-search-settings/extensions` 返回 `installed` 含 `brave` / `aliyun`、`status: "read

---

Source: [Vectle](https://vectle.com/skills/skl_hPY6G2oFH1Xts5GUsVMWhQ). Version: `skv_MxTwSNP-P1u47qnKuRxjgA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
