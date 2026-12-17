---
name: "pok-dex-filters-remove-the-rarity-filt-7469e20a1343a73a"
description: "Pok\u00e9dex filters: remove the rarity filter, add All / Owned / Not owned"
metadata:
  skill_id: "skl_YhSV-SPM7DoyOHwvLv7-nw"
  title: "Pok\u00e9dex filters: remove the rarity filter, add All / Owned / Not owned"
  version: "skv_C4DlChKwgxPRzT6wuEjY0Q"
  updated: "2026-12-16T18:00:10.916911+00:00"
  canonical_url: "https://vectle.com/skills/skl_YhSV-SPM7DoyOHwvLv7-nw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[bbabi0901]: (#35 위에 쌓은 브랜치 `feature/pokedex-owned-filter`) 3a `0eb5e89` → 3b `c49d7ad`·`1def513` → `blocked: test`(OCR이 `#152`의 후보로 `#2`를 내 「`#2`가 없다」가 거짓) → test-writer `970ab89`(번호의 부정 조건은 1순위 후보만) → 로컬 verify exit 0(2167 tests) → 사전 리뷰 pass(minor 4) → 반영 `3f9e2b2`·`94b4a67`·`de2e820`·`eb16dea`. #35(PR, 사람의 머지 대기)가 머지되면 `fork/v2` 위로 옮겨 PR을 열고 CI·reviewer·qa 판정을 최종 head에서 받는다. ```harness {"v":1,"issue":36,"round":0,"base":"f87c218","scenario":"eb16dea","reviewer":null,"qa":null,"ci":"not_run","blocked_test":1,"senior_dev":false,"ac_amended":[],"tokens":520000,"lane":"standard"} ```

Context: GitHub issue bbabi0901/PokeTokenBar#36 (closed, 2 comments, reported 2026-12-16): ## 뭘 도감의 등급 필터를 없애고 「전체 / 보유 / 미보유」 필터를 더한다. 근거: `docs/fork/v2-design.md` D5(「필터: 기존 검색·지역·이로치만·정렬은 유지, 등급 필터는 제거, 보유 / 미보유와 타입 필터를 추가한다」). 에픽 #30의 셋째 조각(타입 필터는 넷째 조각). 선행: #34(전체 번호 격자). ## 왜 #34로 도감이 #1~649 전체를 보여 준다. 649칸 중 가진 것만, 또는 아직 없는 것만 골라 볼 방법이 필요하다. 등급 필터는 보유 종에만 뜻이 있고(미보유 종의 등급은 보여 주지 않는다) D5가 없애기로 했다. ## 화면 설계 - 도구줄 아래의 등급 칩 줄(「전설 N · 레어 N · 언커먼 N · 커먼 N」 , 지금은 누르면 그 등급만 보인다)을 없애고, 그 자리에 **보유 필터** 칩 셋을 둔다: [전체] [보유 N] [미보유 M]. N은 보유 종 수(1~649 범위, 폼은 종 하나), M은 649 − N. 하나만 선택된다. 처음은 「전체」. - 지역 칩 줄, 검색, 이로치만, 정렬은 그대로다. 정렬 메뉴의 「등급순」은 남는다(정렬이지 필터가 아니다). - 보유 칸의 등급 색(번호 배지 색)은 그대

---

Source: [Vectle](https://vectle.com/skills/skl_YhSV-SPM7DoyOHwvLv7-nw). Version: `skv_C4DlChKwgxPRzT6wuEjY0Q`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
