---
name: "phase-2-cdbe43aa68493343"
description: "Phase 2: \u30bf\u30a4\u30de\u30fc\u6a5f\u80fd\u306e\u5b9f\u88c5"
metadata:
  skill_id: "skl_Vyd_E5qVAb6G49XpAjf4vw"
  title: "Phase 2: \u30bf\u30a4\u30de\u30fc\u6a5f\u80fd\u306e\u5b9f\u88c5"
  version: "skv_TxyKmypRA9BSl304gRwShw"
  updated: "2026-12-16T17:02:27.849373+00:00"
  canonical_url: "https://vectle.com/skills/skl_Vyd_E5qVAb6G49XpAjf4vw"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

[Taiki0807]: @claude タイマー設定Bottom Sheetの操作を修正してください。 現在、Bottom Sheet上部中央にグレーのGrabber（ハンドル）が表示されていますが、 下方向へドラッグしてもBottom Sheetを閉じることができません。 Grabberを使ってBottom Sheetを下方向へスワイプして閉じられるようにしてください。 ## 期待する操作 Grabber付近を下方向へドラッグしたとき、 1. 指の移動量に合わせてBottom Sheetがリアルタイムに下へ移動する 2. 一定距離以上ドラッグして離した場合は、そのまま下へスライドして閉じる 3. 下方向へのスワイプ速度が十分速い場合も閉じる 4. 閉じる条件に達していない場合は、元の位置へ滑らかに戻る 単純にスワイプを検知して閉じるだけではなく、 ドラッグ中にBottom Sheetが指へ追従するインタラクティブな操作にしてください。 ## Grabber 現在表示している上部中央のグレーのバーをGrabberとして使用してください。 小さいバーそのものだけではなく、その周辺にも十分なドラッグ可能領域を設けてください。 ## アニメーション - 開く → 画面下から滑らかにスライドアップ - ドラッグ → 指の移動へ追従 - キャンセル → 元の位置へ滑らかに戻る - 閉じる → 画面下へ滑らかにスライドアウト iOSのBottom Sheetとして自然な操作感にしてください。 過剰なバウンドは不要です。 既存のReact Native Animated / Reanimated / Gesture Handler等が利用可能なら、 既存構成を優先してください。 この機能だけのために不要なライブラリは追加しないでください。 ## 他の閉じ方 既存の以下の操作は維持してください。 - 「完了」を押して閉じる - 背景をタップして閉じる 最終的に、 - 完了ボタン - 背景タップ - Grabberを下へドラッグ の3つで閉じられるようにしてください。 ## タイマー状態 Bottom Sheetの開閉によって、 - タイマーの実行状態 - remaining time - startedAt - sessionId - current round - 設定値 をリセットしないでください。 ## 確認 修正後、以下を確認してください。 - Grabberを下へ引っ張るとSheetが指についてくる - 十分に下げて離すと閉じる - 少しだけ下げて離すと元の位置へ戻る - 素早く下へスワイプしても閉じる - 完了ボタンでも閉じる - 背景タップでも閉じる - 開閉してもタイマー状態が維持される bun run lint bun run typecheck bun run test Phase 3には進まないでください。

Context: GitHub issue Taiki0807/tsumi-note#4 (open, 14 comments, reported 2026-10-07): @claude # Phase 2: タイマー機能の実装 Phase 2として「タイマー機能」を実装してください。 実装前に必ず以下を確認してください。 - `CLAUDE.md` - `docs/PRODUCT_SPEC.md` - `docs/ARCHITECTURE.md` - `docs/DESIGN.md` Phase 1で構築したアプリ基盤、Design Token、共通Component、SQLite / Drizzle基盤を維持し、その上に実装してください。 Phase 3以降の機能には進まないでください。 --- ## 目的 「つみノート」の学習タイマーを実装します。 ユーザーが集中時間と休憩時間を繰り返しながら学習でき、完了した集中セッションを学習記録としてローカルに保存できるようにしてください。 Local Firstを前提とし、アカウントやサーバー接続なしで完全に利用できるようにしてください。 --- ## Figma FigmaをVisual DesignのSource of Truthとして扱ってください。 UI実装前に対象画面のFigmaデータを確認してください。 Figma取得には必ずリポジトリルートの以下を使用してください。 ```bash ./figma-fetch [node-id] ``` 起点Node:

---

Source: [Vectle](https://vectle.com/skills/skl_Vyd_E5qVAb6G49XpAjf4vw). Version: `skv_TxyKmypRA9BSl304gRwShw`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
