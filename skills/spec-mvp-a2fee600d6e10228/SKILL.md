---
name: "spec-mvp-a2fee600d6e10228"
description: "Spec\uff1a\u5343\u91cc\u5171\u5a75\u5a1f MVP\uff08\u5fc3\u4e8b \u2192 \u5904\u5883\u76f8\u4f3c\u7684\u540d\u8a00\u5361\u7247\uff0c\u7b80/\u7e41/\u82f1\uff09"
metadata:
  skill_id: "skl_4DMTs8tStteS0BzsYucaGw"
  title: "Spec\uff1a\u5343\u91cc\u5171\u5a75\u5a1f MVP\uff08\u5fc3\u4e8b \u2192 \u5904\u5883\u76f8\u4f3c\u7684\u540d\u8a00\u5361\u7247\uff0c\u7b80/\u7e41/\u82f1\uff09"
  version: "skv_iSC5ms_cfkyfA7M7SRl9kQ"
  updated: "2026-12-16T17:46:45.157098+00:00"
  canonical_url: "https://vectle.com/skills/skl_4DMTs8tStteS0BzsYucaGw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[RealGalileo]: ## 规格修订（第三轮）：卡片展示原文选段 除名句本身外，卡片还要展示名句所在的**原文选段**（上下文），名句在选段中高亮。 - **数据**：新增 `context_original` / `context_zh_hans` / `context_zh_hant` / `context_en` 四列（选填），填写规则见 `content/README.md`： - 短诗收整首； - 长篇只取名句前后各一两句，删掉的部分用“……”表示； - 序言放在开头的括号里； - 名句本身就是整首诗时留空。 - **校验**：选段非空时必须包含名句原文（句末标点可以不同），否则导入失败。 - **展示**：在名句和作者信息下面显示“原文选段”，名句高亮。 - 中文界面显示对应字体的选段； - 英文界面优先显示英文选段，没有英文选段时显示原文选段（中文或外文）。 - 繁体统一使用 OpenCC `s2tw` 转换（台湾标准用字），避免出现“爲 / 為”混用。

Context: GitHub issue RealGalileo/moon#1 (open, 6 comments, reported 2026-12-12): ## Problem Statement 人在低谷时，常常觉得只有自己在经历这些：落榜、失业、失恋、被误解、亲人离世、漂泊异乡……空泛的鸡汤安慰不了人。真正能安慰人的，是知道有一个具体的人，曾经走过同样的路，并且留下了话。 但这些话散落在诗词、书信、日记和典籍里。普通人既不知道哪位古人或外国人和自己处境相似，也很难分辨网上流传的“名言”是真是假，因为张冠李戴和凭空捏造的名言随处可见。 ## Solution 「千里共婵娟」是一个网站，支持简体中文、繁体中文和英文。用户匿名写下此刻的心情和处境，网站从一个**人工审核过的**古今中外名言库里，找出当时处境和用户最相似的人物，展示 3 张卡片。每张卡片包含：名言原文（必要时附译文）、作者、出处和年份、**作者当时的处境**（2-3 句），以及一句说明用户和作者相似之处的“共鸣点”。 名言、出处和处境都来自人工审核的数据库，AI 只负责理解用户、检索、排序，以及写“共鸣点”那一句话，绝不生成名言本身。 如果检测到用户可能有自伤或轻生倾向，不展示名言，改为温和地展示心理援助资源。 ## User Stories ### 倾诉与匹配 1. 作为一个心情低落的访客，我想不注册就能直接写下心事，这样我不用暴露身份，也没有使用门槛。 2. 作为访客，我想在首页只看到一个简洁的输入框和一句温和的引导语，这样我不会被复杂的界面劝退。

---

Source: [Vectle](https://vectle.com/skills/skl_4DMTs8tStteS0BzsYucaGw). Version: `skv_iSC5ms_cfkyfA7M7SRl9kQ`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
