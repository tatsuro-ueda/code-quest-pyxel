---
status: open
format: rough-dev
devStage: brainstorming
priority: normal
scheduled: 2027-01-02T07:27:30.000+09:00
dateCreated: 2027-01-02T07:27:30.000+09:00
dateModified: 2027-01-02T07:27:30.000+09:00
doneWhen: web実機でバイク走行→ガレージ街→バトル→クリアの通しプレイを本人が3択で「確認できた」と答え、make build・pytest・make verify が green
tags:
  - task
  - handoff
---

# 2027年1月2日 jobを書き換えて近未来バイクアクションにしたい（customer-jobs全面改訂とバイク走行）

> 状態：devStage brainstorming
> 次のゲート：（ユーザー）ゲームの新タイトルを3候補から1つ選ぶ（第一候補「バイククエスト」）

## 0) Handoff

### 依頼の原文

「jobを書き換えてから近未来のバイクアクションゲームにして」（2027年1月2日・Feelさん）

### 期待する挙動

docs が customer-jobs.md を起点に近未来バイクの新世界観で全面改訂され、フィールドがバイクの連続移動（加速・慣性・道路タイルは速い）になる。戦闘はターン制コマンドのまま、名前・演出だけバイクバトル風に変わる。町→ガレージ街、やどや→充電ステーション。

### 既知の原因・観測事実

- 現状はドラクエ型ターン制RPG（「Block」はScratchブロックの比喩。ブロック破壊機構は無い）
- journeys の見出しは43本（11番は欠番）。走行の新ジャーニー（45番）は見出しを journeys に足した同じコミットで本ノートの列挙にも追加する
- `test/test_cj24_sound_editor_truth.py:87-91` が docs 文字列を直接 assert（CJ24 見出しと av/guardrails の Scenario 名3つは一字も変えない）
- pyxres はコード定数から `tools/rebake_pyxres.py` で再生成する設計。再生成すると BGM 8曲は白紙になる（本人了承済み・旧版は git に残る）。SFX はコード定義なので生きる
- AGENTS.md は98行（上限100行）

### 対象ファイル・対象repo

code-quest-pyxel。docs/ 一式（customer-jobs / story-concepts / customer-journeys / product-requirements 6本 / architecture / framework-rule / repository-structure / ux-policy / development-checklist）、assets/*.yaml 7本、src/scenes/explore/、src/scenes/town/presenter.py、src/scenes/battle/presenter.py、src/shared/constants/{tile_data,sprite_data,game_config}.py、src/shared/services/{world_generation,image_banks,audio_system,text_format}.py、README.md、index.html、manifest.json、offline.html、templates/wrapper.html、AGENTS.md、tools/scene_to_cj.json

### 実装時の注意

- 内部識別子は変えない: dialogue.yaml シーンキー・sprite キー・T_* 定数名・PlayerModel フラグ名・CJ/CJG 番号・[JOB:xxx] ID・①〜⑧丸数字。表示文言・本文・ドット絵だけ新世界観にする
- 4文書（architecture/framework-rule/repository-structure/ux-policy）の修正と development-checklist.md 再生成は同一コミット
- enemies.yaml の4フラグ敵（is_glitch_lord / is_professor / is_noise_guardian / post_clear_only）は各1体必須（欠けると起動不能）
- sed 全置換は使わない（docs/superpowers/・llm-wiki/raw/・steering/done/ は凍結）
- PlayerModel.x/y と SAVED_FIELDS は非接触（セーブ互換維持）。ピクセル座標は ExploreModel に置く
- 対象ジャーニー（検証の実働用列挙）: CJ01 CJ02 CJ03 CJ04 CJ05 CJ06 CJ07 CJ08 CJ09 CJ10 CJ12 CJ13 CJ14 CJ15 CJ16 CJ17 CJ18 CJ19 CJ20 CJ21 CJ22 CJ23 CJ24 CJ25 CJ26 CJ27 CJ28 CJ29 CJ30 CJ31 CJ32 CJ33 CJ34 CJ35 CJ36 CJ37 CJ38 CJ39 CJ40 CJ41 CJ42 CJ43 CJ44
- 詳細な調査結果・設計・リスク表は承認済み計画 `~/.claude/plans/job-streamed-mist.md` にある（本ノートには要点のみ）

### 推奨テスト・確認

毎コミットで `make gen`（YAML変更時）→ `python3 -m pytest test/ -q` → `make verify`。rebake 後は Code Maker で pyxres を目視（人作業・スクショ共有）。最終は `make build` green・CI green・web 実機で走る→町→バトル→クリアの通し確認。

### 参考ノート・資料

- 承認済み計画（調査・設計・リスクの全文）: `~/.claude/plans/job-streamed-mist.md`
- 改訂後の語彙対訳表（仮称のSSoT）: `docs/story-concepts.md`（Part A2 で新設）

### 最初の行動

ユーザーにタイトル3候補（第一候補「バイククエスト」）を1問で提示し、決定を受けて docs/customer-jobs.md の書き直し（Part A1）へ進む。

## 概要

- When: 2027年1月2日
- Where: code-quest-pyxel
- Who: AIエージェント
- What: customer-jobs.md（JTBD正本）を起点に docs を近未来バイク世界観へ全面改訂し、フィールド移動をバイクの連続走行に作り替える。戦闘はターン制のまま演出差し替え。pyxres は白紙から再生成
- Why: 本人の依頼「jobを書き換えてから近未来のバイクアクションゲームにして」。子どもが Code Maker で編集できる核心と親子の好循環を保ったまま、題材を転換する

## Spec

### 任せる範囲

- 任せる範囲：実装・検証・main 反映
- 聞いてよいのは：費用増・データ削除・目的変更・本番や全台へ出る変更 のときだけ。それ以外は報告だけして進む

### 決定事項

- 要件変更: あり（題材の転換）。ユーザー指示の順序どおり customer-jobs.md から書き換え、下流（journeys→PRD→コード）を揃える
- あそびの形 = 走りをアクション化: explore をバイク連続移動（加速・慣性・タイル別最高速。道路 3.2px/F・草地 1.2px/F）。戦闘はターン制のまま文言・演出差し替え（2027-01-02 本人選択）
- docs = 全面書き直し: journeys 43本＋走行ジャーニー（45番）新設・PRD 6本。CJ/CJG 番号・①〜⑧・[JOB:xxx]・CJ24 見出し・Scenario 名3つは不変（2027-01-02 本人選択）
- pyxres = 白紙再生成（BGM も白紙・本人了承）。SFX はコード定義で維持（2027-01-02 本人選択）
- ジョブ書き直しの骨格は「競合の限界 × 人格別ジョブ」の2軸（2026年5月の本人採用方針）。競合対象（Scratch/Roblox 等）は変えない
- 作業順序: Step0（起票・タイトル決定・ベースライン）→ Part A（docs: jobs→story-concepts→journeys→PRD→4文書+checklist→外向きページ）→ Part B（コード: 文言データ→ドット絵+rebake→バイク移動→ワールド調整→ビルド）→ Part C（AIレビュー2本→実物確認→llm-wiki追随→close）

### 却下案

- なし（検討過程は承認済み計画に記載）

### 未決事項

なし

### 完了条件

- [ ] docs（customer-jobs / story-concepts / journeys / PRD 6本 / 4文書+checklist 再生成 / README・index.html・manifest 等）が新世界観で改訂され、make verify が green
- [ ] フィールドがバイク連続移動で動き、新規 test_cjg_bike_movement.py を含む pytest 全量が green（セーブ互換テスト含む）
- [ ] pyxres を rebake し、本人が Code Maker の目視で確認した
- [ ] AIレビュー（使いやすさ）と AIレビュー（デザイン）を実施し、採否を記録した
- [ ] make build が green・web 実機で走る→町→バトル→クリアを本人が3択で「確認できた」
- [ ] llm-wiki summaries（customer-jobs / customer-journeys / story-concepts）を ingest で追随した

### 検証

- 検証方式: hybrid
- 検証コマンド: `make gen && python3 -m pytest test/ -q && make verify`
- 手動確認: rebake 後に Code Maker で pyxres（タイル・スプライト・tilemap）を目視。web 配信でバイク走行→町→バトル→クリアを通しプレイ
- 成功条件: pytest（既存711＋新規）green・make verify green・実機で通しプレイが最後まで通る
- 試す: バイク移動テスト（加速・減速・壁停止・タイル跨ぎイベントが1回だけ発火）を足し、presenter の移動置換を戻すと落ちることを見る
- 別の目: /code-review に explore の移動・同期規約（PlayerModel 非接触・跨ぎ検出）を壊しに行かせ、指摘を直したら再実行
- 再実行ルール: 実装中は重点検証と失敗箇所だけを反復する。全体検証と最終レビューは変更を固めた候補で行い、失敗対応や確認後の変更があった場合だけ再実行する
- 未実施時の扱い: 実装またはCloseへ進まず、次のゲートへ戻す

### 設計レビュー

- 原本 checklist: `docs/development-checklist.md`
- レビュー結果: 未実施
- 未通過時の扱い: 実装へ進まず Spec または Discussion へ戻す

## 作業ログ

- skill・tool・MCP確認済み: Pyxel MCP（mcp__pyxel__* 等）
- ブランチ: tn/2027年1月2日-jobを書き換えて近未来バイクアクションにしたい / 作業場所: /home/exedev/worktrees/code-quest-pyxel-tn-2027年1月2日-jobを書き換えて近未来バイクアクションにしたい
- 2027-01-02 Plan mode で方針決定（本人3択×3問に回答済み）→ create plan で起票

## Result

### 中学生向け

- 未実装

### 結果

- 未実装

## Discussion

- なし

## Closing

- 状態: open
- 次のゲート:
- close 条件:
  - [ ] Spec から外れていない
  - [ ] 実装成果が Result に記録されている
  - [ ] 最終レビューを実施した
  - [ ] 未記録の作業ログが記録済み

### 最終レビュー

- 原本 checklist: `docs/development-checklist.md`
- レビュー結果: 未実施
- 未通過時の扱い: Close せず Result または Discussion へ戻す
