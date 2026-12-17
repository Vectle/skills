---
name: "pok-dex-grid-shows-all-649-numbers-wit-a22d76087af1074c"
description: "Pok\u00e9dex grid shows all 649 numbers with silhouettes for species not owned"
metadata:
  skill_id: "skl_YEPVuowRsXEGq7NtztzSgQ"
  title: "Pok\u00e9dex grid shows all 649 numbers with silhouettes for species not owned"
  version: "skv_tafIzogKaAvxBCnSf_E2lw"
  updated: "2026-12-16T18:00:19.95562+00:00"
  canonical_url: "https://vectle.com/skills/skl_YEPVuowRsXEGq7NtztzSgQ"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[bbabi0901]: 재작업 1회 `2063a8b`(쪽 경계·머리 수·실루엣 픽셀·문구 시나리오) → reviewer pass, **qa block**(AC2: 머리 수 렌더 시나리오가 폼과 종 수가 같은 Given만 씀) → 재작업 2회 `f87c218`(#1 + #201 두 폼 + #862에서 머리 `2/649`) → reviewer pass(minor 0), qa pass(blocking 0, **unverified 1**). CI(`f87c218`): 셋 다 pass, 2140 tests·0 failures. 로컬 verify exit 0. unverified 1: 미보유 칸의 접근성 문구(「#N, 미보유」)가 뷰에 붙었는지 , 테스트 프로세스에서는 SwiftUI 접근성 트리가 채워지지 않아 자동으로 잴 수 없다(문구는 8개 언어로 테스트됨, 배선은 한 줄). 규칙대로 사람이 머지한다. ```harness {"v":1,"issue":34,"round":2,"base":"75c7c03","scenario":"f87c218","reviewer":"pass","qa":"pass","ci":"pass","blocked_test":1,"senior_dev":false,"ac_amended":[],"tokens":1040000,"lane":"standard"} ```

Context: GitHub issue bbabi0901/PokeTokenBar#34 (closed, 2 comments, reported 2026-12-16): ## 뭘 도감 격자가 보유한 종만이 아니라 #1~649 전체를 번호순으로 보여 준다. 보유하지 않은 종은 실루엣 칸이다. 근거: `docs/fork/v2-design.md` D5(「#1~649 전체를 번호순으로 보여주고, 미보유 종은 실루엣 빈칸으로 표시한다」). 에픽 #30의 둘째 조각. ## 왜 지금 도감은 보유한 종만 빈칸 없이 늘어놓는다. 어느 번호가 비었는지, 얼마나 남았는지 보이지 않는다. D5는 본가 도감처럼 전체 번호를 깔고 빈 곳을 실루엣으로 보이게 정했다. ## 화면 설계 - 도감 격자(4열 × 4행, 쪽 넘김 , 지금 그대로)의 칸 목록이 #1~#649 전부가 된다. 기본 정렬(번호 오름차순)에서 1쪽은 #1~#16. - 보유 칸: 지금 그대로(스프라이트, 번호, 이름, 등급 색, 이로치 표시, 누르면 상세). - 미보유 칸: 그 종의 스프라이트를 **검은 실루엣**으로 그리고(스프라이트를 아직 못 받았으면 물음표 자리표시), 번호만 보인다. 이름·등급 색·이로치 표시는 없다. 누를 수 없다(상세가 열리지 않는다). 접근성 문구는 「#N, 미보유」. - 머리의 수: 「보유 종 수 / 649」(지금 지역 칩의 `owned/tota

---

Source: [Vectle](https://vectle.com/skills/skl_YEPVuowRsXEGq7NtztzSgQ). Version: `skv_tafIzogKaAvxBCnSf_E2lw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
