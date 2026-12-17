---
name: "readme-e6460b3af4a09227"
description: "\u5b89\u88c5\u540e\u672a\u81ea\u52a8\u63a5\u7ba1\u641c\u7d22\uff0cREADME \u7f3a\u5c11\u5173\u952e\u914d\u7f6e\u8bf4\u660e"
metadata:
  skill_id: "skl_FJmGlpi7FuLuxtPFkstYeg"
  title: "\u5b89\u88c5\u540e\u672a\u81ea\u52a8\u63a5\u7ba1\u641c\u7d22\uff0cREADME \u7f3a\u5c11\u5173\u952e\u914d\u7f6e\u8bf4\u660e"
  version: "skv_DIM0XUQD9xIf5Y0TKuMe8g"
  updated: "2026-12-16T16:48:40.460009+00:00"
  canonical_url: "https://vectle.com/skills/skl_FJmGlpi7FuLuxtPFkstYeg"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[DDDMUC]: 谢谢详细排查，问题已修复并在 **0.5.0** 发布。 ## 根因 - DSH 的 `dsh-base` bundle 在 `- id: web` 里把 `web.searchProvider` 的**出厂默认值**设为官方搜索 `deepseek-official`。 - 本插件原来的接管判断只覆盖"未设置（undefined）"这一种情况：当自带 bundle patch 那层 `- id: web` 没有生效（例如把插件当普通依赖手工安装、或只在 profile 里加了 `- id: web-search-free` 行），`searchProvider` 就保持官方默认，插件不会接管 → `web_search` 继续走官方搜索，余额为 0 就直接失败。 - 你定位的代码段、"必须手动补 `- id: web`"的现象都是对的；README 也确实缺了这一步说明。 ## 0.5.0 的修复 1. **接管规则**：`web.searchProvider` **未设置**、或仍为**出厂默认 `deepseek-official`** 时，自动接管为本插件（provider id 固定为 `ddg`）。只有你或别的插件**显式选择**了其他 provider 时才不抢占，改为启动 WARN + 可直接照抄的 YAML。 2. **README（中/英）新增「接管行为与验证」小节**：`ddg` 是插件 provider id 而不是引擎选择、patch 是"整段覆盖 config"（`fetchProvider` 必须一并重述）、如何显式声明、如何切回官方搜索。 3. 关于"官方 provider 的 `available()` 只查 key 不查余额"：这是 DSH 核心行为，插件无法替它修复；但现在不会再出现"装好了却静默走官方"的情况。 ## 你这边 升级到 0.5.0（插件管理器里更新，或重新安装 `dsh-free-search@0.5.0`）后重启即生效；之前手动加的 `- id: web` 留着或删掉都行，行为一致。如果启动日志出现 `free-search: search is served by provider "…", not "ddg"`，说明有别的 provider 被显式选中，按日志里给的 YAML 切换即可。 另外 0.5.0 同一版还带上了：百度/Kimi/阿里云引擎、`auto` 智能路由、`multi_search` 多源交叉搜索、设置卡片新 UI，欢迎一起试。 再次感谢报告和排查，帮我们把"装了却没生效"这条最坑的路径堵上了。

Context: GitHub issue DDDMUC/dsh-free-search#46 (closed, 1 comments, reported 2026-09-28): 正文： 你好，感谢开发这个插件。我在 DSH 桌面端安装后遇到搜索不生效的问题，排查后定位到是配置文档缺少关键步骤，整理如下。 ## 环境 - DSH 桌面端（Electron 打包版，Windows） - 插件版本：0.4.39（通过 DSH 插件管理器从 github:DDDMUC/dsh-free-search 安装） - 配置文件：[your home directory]\.dsh\profiles\desktop\cordis.patch.yml ## 问题描述 安装插件并在 cordis.patch.yml 中配置了： ```yaml - id: web-search-free name: dsh-free-search config: provider: bing bingMarket: zh-CN ``` 但模型调用 web_search 时仍然走 deepseek-official，而我的 DeepSeek 余额为零，导致搜索直接失败。插件配置的 Bing 完全没被使用。 ## 复现步骤 1. 通过 DSH 插件管理器安装 dsh-free-search 2. 在 cordis.patch.yml 中只添加 - id: web-search-free 段，配置 provider: bing 3. 完全重启 DSH 4. 让模型搜索

---

Source: [Vectle](https://vectle.com/skills/skl_FJmGlpi7FuLuxtPFkstYeg). Version: `skv_DIM0XUQD9xIf5Y0TKuMe8g`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
