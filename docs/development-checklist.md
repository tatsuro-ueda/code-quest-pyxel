---
status: latest
dateCreated: 2026-05-26
dateModified: 2026-12-29
checklist_provenance: {"body_sha256": "faf8c436132da74811b9c70d16d4bca769f7e6eb01e38372bf4c96d5b7df2e29", "fingerprint": "c897df56e818e15a7395eed6fcb4071c794bc9e26174d6946b44cc8a26969c07", "provider": "exe-llm", "source_sha256": {"docs/architecture.md": "7963dc22edd0f8d2ecdcf996b719c663ce9e7d720a3d5b42a6a0d2c80b7017f7", "docs/framework-rule.md": "d573439fee0a5cb1954315588812164622b8fadf899447dbc83d6503645d7f56", "docs/repository-structure.md": "574347f6a52c4aaabbbe3a5eb23231bedb57c9169dd7d3b81dd90b01cca72aa7", "docs/ux-policy.md": "09f6d9c8e0b9708a029204211457261d5841743d57b1642f6a384c3874864bc4"}, "version": 3}
---

# 開発チェックリスト

誤りに気づくためのトリガーです。引っかかったら根拠のdocsと対応するtestsを確認してください。対象外の章は理由を付けて扱ってください。

## 生成時の注意

- docs/repository-structure.md のScene数が36行では11、127行では10、145・161行では9。数を決め打ちせず、変更時に現行構成を確認する。

## A. アーキテクチャ

**読むとき** 起動・状態・入力・保存や描画、編集と配布の境界、データ生成・計測やテスト基盤を変える

- [ ] `.pyxres`がAIやruntimeに上書きされないか？（根拠：docs/architecture.md:19）
- [ ] AIが規約の所在と役割を判別できなくならないか？（根拠：docs/architecture.md:11）
- [ ] 中央集権クラスや一時UIで変更が重くならないか？（根拠：docs/architecture.md:88）
- [ ] Pyxelの利用が許された場所からはみ出さないか？（根拠：docs/architecture.md:27）
- [ ] `pyxel.*`描画がView・最外殻から漏れないか？（根拠：docs/architecture.md:78）
- [ ] ゲーム本体の実装正本が`src/`外に分散しないか？（根拠：docs/architecture.md:28）
- [ ] ブラウザ版が`app2html`の実行経路を外れないか？（根拠：docs/architecture.md:29）
- [ ] ブラウザsave・importがJS bridgeを迂回しないか？（根拠：docs/architecture.md:30）
- [ ] Webプレイ記録がsqliteサービス外へ漏れないか？（根拠：docs/architecture.md:31）
- [ ] pytestのテスト正本が`test/`外へ分散しないか？（根拠：docs/architecture.md:32）
- [ ] buildからheadless・実ブラウザ検査が抜けないか？（根拠：docs/architecture.md:85）
- [ ] データ生成はYAMLからPythonへの一方向か？（根拠：docs/architecture.md:34）
- [ ] ゲームデータの正本がYAML以外に増えないか？（根拠：docs/architecture.md:58）
- [ ] dev・prod別artifactで`dist/`が分岐しないか？（根拠：docs/architecture.md:83）
- [ ] セーブ先の差が`SaveStore`外へ漏れないか？（根拠：docs/architecture.md:82）
- [ ] 状態・入力・共有状態のMVP分担が崩れないか？（根拠：docs/architecture.md:52）
- [ ] Model・Presenterがpyxelなしでテスト不能にならないか？（根拠：docs/architecture.md:53）
- [ ] runtimeがYAML読込部品を必要としないか？（根拠：docs/architecture.md:59）
- [ ] 生成Pythonが独立した正本や代替経路にならないか？（根拠：docs/architecture.md:60）
- [ ] 本番配布がYAML本体を必要としないか？（根拠：docs/architecture.md:61）
- [ ] Code Maker配布が生成Python経路を外れないか？（根拠：docs/architecture.md:63）
- [ ] 配信物をHTTPS proxyで実ブラウザ確認できるか？（根拠：docs/architecture.md:69）
- [ ] undocumented local endpointを使っていないか？（根拠：docs/architecture.md:102）
- [ ] Presenterが入力snapshotを迂回しないか？（根拠：docs/architecture.md:79）
- [ ] 単一`main.py`の手作業コピーが生まれないか？（根拠：docs/architecture.md:80）
- [ ] YAML直読や`generated/`直書きが入らないか？（根拠：docs/architecture.md:84）
- [ ] 危険編集の二系統guardrailが欠けないか？（根拠：docs/architecture.md:86）
- [ ] `AGENTS.md`が100行を超えないか？（根拠：docs/architecture.md:87）
- [ ] 子ども向けの表示に漢字が混じっていないか？（根拠：docs/architecture.md:89）
- [ ] 子ども向けの画面を全画面で使えるか？（根拠：docs/architecture.md:89）
- [ ] 子ども向けボタンのフェードアウトが失われないか？（根拠：docs/architecture.md:89）
- [ ] `src/`冒頭の日本語docstringが欠けないか？（根拠：docs/architecture.md:90）

## B. 配置・責務分担

**読むとき** 正本や生成物の置き場、Sceneや各層の分担、配布物・Code Maker・zipの中身や保存先を変える

- [ ] 正本と配布物にsourceが混在しないか？（根拠：docs/repository-structure.md:21）
- [ ] root main.pyが8行wrapperを越えないか？（根拠：docs/repository-structure.md:22）
- [ ] runtimeのinlineコピーを手で同期していないか？（根拠：docs/repository-structure.md:23）
- [ ] AIやruntimeがpyxresを直接編集しないか？（根拠：docs/repository-structure.md:24）
- [ ] 画像と音声の正本経路を取り違えないか？（根拠：docs/repository-structure.md:25）
- [ ] 各SceneのMVP構成とDIが崩れないか？（根拠：docs/repository-structure.md:26）
- [ ] generatedのPythonを直接編集しないか？（根拠：docs/repository-structure.md:238）
- [ ] BGM等の変更で検証とbuildが抜けないか？（根拠：docs/repository-structure.md:60）
- [ ] zipだけの生成に専用buildを使っているか？（根拠：docs/repository-structure.md:66）
- [ ] 配布に必要なファイルがすべて出力されるか？（根拠：docs/repository-structure.md:79）
- [ ] 全配布物生成が規定入口に一本化されているか？（根拠：docs/repository-structure.md:76）
- [ ] bundleに撤去済みシンボルが残らないか？（根拠：docs/repository-structure.md:97）
- [ ] 再生成後に意図しない非dist差分がないか？（根拠：docs/repository-structure.md:106）
- [ ] Code Makerの編集がpyxres正本へ戻るか？（根拠：docs/repository-structure.md:113）
- [ ] 廃止済み昇格・development配布が復活しないか？（根拠：docs/repository-structure.md:117）
- [ ] runtimeに業務ロジックが入り込まないか？（根拠：docs/repository-structure.md:243）
- [ ] BGM現在値がGameへ分散しないか？（根拠：docs/repository-structure.md:196）
- [ ] 移送済みfieldをGameが直接初期化しないか？（根拠：docs/repository-structure.md:356）
- [ ] YAML生成データの読出し口が分散しないか？（根拠：docs/repository-structure.md:135）
- [ ] 削除済みsrc/app.pyが復活しないか？（根拠：docs/repository-structure.md:142）
- [ ] 廃止したcoreのSceneManagerが復活していないか？（根拠：docs/repository-structure.md:143）
- [ ] SceneManagerがScene本体や余分な状態を持たないか？（根拠：docs/repository-structure.md:176）
- [ ] 廃止したSceneを古い個数に合わせて戻していないか？（根拠：docs/repository-structure.md:161）
- [ ] model.pyにPyxel描画が入り込まないか？（根拠：docs/repository-structure.md:164）
- [ ] view.pyに保存・記録・buildが入り込まないか？（根拠：docs/repository-structure.md:165）
- [ ] presenter.pyがscene外を永続化しないか？（根拠：docs/repository-structure.md:166）
- [ ] scene.pyが配線以外の責務を持たないか？（根拠：docs/repository-structure.md:167）
- [ ] shared servicesが単一Scene状態を持たないか？（根拠：docs/repository-structure.md:171）
- [ ] mapの正本がsnapshotへ分散しないか？（根拠：docs/repository-structure.md:362）
- [ ] 効果音の補完が空きスロットだけに限られるか？（根拠：docs/repository-structure.md:178）
- [ ] audio_systemが音源正本を抱えないか？（根拠：docs/repository-structure.md:363）
- [ ] ImageBanksが通常読取りまで担わないか？（根拠：docs/repository-structure.md:181）
- [ ] プレイヤー状態とルールの正本が分散しないか？（根拠：docs/repository-structure.md:204）
- [ ] pyxresがあるのにworld生成を走らせないか？（根拠：docs/repository-structure.md:186）
- [ ] item_useにアイテムルールが逆流しないか？（根拠：docs/repository-structure.md:188）
- [ ] resource storeが場面別の音やルールを決めないか？（根拠：docs/repository-structure.md:191）
- [ ] GameStateにサービス実体が混入しないか？（根拠：docs/repository-structure.md:193）
- [ ] shared/uiが状態やservice依存を持たないか？（根拠：docs/repository-structure.md:344）
- [ ] constantsにYAML化対象を置かないか？（根拠：docs/repository-structure.md:220）
- [ ] main_runtime.pyに実装が再集積しないか？（根拠：docs/repository-structure.md:247）
- [ ] assetsにbuild済み配布物が混入しないか？（根拠：docs/repository-structure.md:365）
- [ ] headless検査がruntime初期化破壊を見逃さないか？（根拠：docs/repository-structure.md:271）
- [ ] save schema変更で既存セーブが読めなくならないか？（根拠：docs/repository-structure.md:272）
- [ ] 共有URLが実ブラウザで起動不能にならないか？（根拠：docs/repository-structure.md:273）
- [ ] 人とAI双方の誤操作guardが欠けないか？（根拠：docs/repository-structure.md:276）
- [ ] 観測laneがbuild責務へ混ざり欠落しないか？（根拠：docs/repository-structure.md:278）
- [ ] templatesに完成HTMLが混入しないか？（根拠：docs/repository-structure.md:286）
- [ ] distに未承認物やsourceが混入しないか？（根拠：docs/repository-structure.md:291）
- [ ] llm-wikiがdocsの正本を上書きしないか？（根拠：docs/repository-structure.md:313）
- [ ] shared servicesがsceneやruntimeへ逆依存しないか？（根拠：docs/repository-structure.md:343）
- [ ] Scene同士の直接importが生じないか？（根拠：docs/repository-structure.md:346）
- [ ] docsとcodeの責務ずれを放置しないか？（根拠：docs/repository-structure.md:13）
- [ ] Code Makerのinline順がmanifestとずれないか？（根拠：docs/repository-structure.md:70）
- [ ] 全release buildでPYTHONPATH指定が抜けないか？（根拠：docs/repository-structure.md:81）
- [ ] デバッグ状態がDebugService外へ分散しないか？（根拠：docs/repository-structure.md:177）
- [ ] StatusBarを単なる座標helperとして扱わないか？（根拠：docs/repository-structure.md:216）
- [ ] Code Maker zipと本番main.pyが食い違わないか？（根拠：docs/repository-structure.md:408）

## C. 開発規約

**読むとき** 実装・テスト・仕様書・開発手順を直すときは毎回読む。入力・状態・描画の分離、生成やテストの決まりも含む

- [ ] 参照が唯一の正本を迂回・重複しないか？（根拠：docs/framework-rule.md:17）
- [ ] 自動生成物がユーザー編集を上書きしないか？（根拠：docs/framework-rule.md:20）
- [ ] dialogue追加がYAMLからの一方向生成か？（根拠：docs/framework-rule.md:24）
- [ ] 主要操作を本番相当で通しているか？（根拠：docs/framework-rule.md:28）
- [ ] bundleと実機相当でも動作するか？（根拠：docs/framework-rule.md:35）
- [ ] Code Maker zipが初期化・描画まで通るか？（根拠：docs/framework-rule.md:39）
- [ ] 移行漏れを構造的な検査で検出できるか？（根拠：docs/framework-rule.md:47）
- [ ] 旧API・旧フィールドが残っていないか？（根拠：docs/framework-rule.md:48）
- [ ] 存在しないメソッド呼出しを検出できるか？（根拠：docs/framework-rule.md:49）
- [ ] dataclass移行後のdict参照が残らないか？（根拠：docs/framework-rule.md:50）
- [ ] manifest・設定漏れをCIで止められるか？（根拠：docs/framework-rule.md:51）
- [ ] エラーがfallbackで隠れないか？（根拠：docs/framework-rule.md:60）
- [ ] 失敗が警告され、成功表示にならないか？（根拠：docs/framework-rule.md:63）
- [ ] 破壊的処理の対象と影響を確認できるか？（根拠：docs/framework-rule.md:65）
- [ ] 想定する失敗経路をテストしているか？（根拠：docs/framework-rule.md:66）
- [ ] 入力・状態・描画の担当層が崩れないか？（根拠：docs/framework-rule.md:90）
- [ ] ViewがModelを直接参照しないか？（根拠：docs/framework-rule.md:99）
- [ ] ModelがPyxelやSceneに依存しないか？（根拠：docs/framework-rule.md:100）
- [ ] Scene遷移をPresenter以外が決めないか？（根拠：docs/framework-rule.md:102）
- [ ] フレーム処理の順序が入れ替わらないか？（根拠：docs/framework-rule.md:139）
- [ ] 通常のServiceから描画APIを呼んでいないか？（根拠：docs/framework-rule.md:179）
- [ ] 共有状態の処理に画面描画が入り込んでいないか？（根拠：docs/framework-rule.md:180）
- [ ] 描画APIの呼び出し先は許可された層か？（根拠：docs/framework-rule.md:169）
- [ ] 地図を読むpgetの利用は許可された層に限るか？（根拠：docs/framework-rule.md:195）
- [ ] image_banksが通常読取を担わないか？（根拠：docs/framework-rule.md:173）
- [ ] Presenterは入力のスナップショットだけを見るか？（根拠：docs/framework-rule.md:247）
- [ ] Modelに入力機器の状態を渡していないか？（根拠：docs/framework-rule.md:253）
- [ ] 入力APIが最外殻とTracker外へ漏れないか？（根拠：docs/framework-rule.md:203）
- [ ] Viewの基本描画命令が許可範囲内か？（根拠：docs/framework-rule.md:214）
- [ ] 条件付き描画APIを無目的に増やさないか？（根拠：docs/framework-rule.md:223）
- [ ] 入力をフレーム冒頭でsnapshot化するか？（根拠：docs/framework-rule.md:239）
- [ ] RenderDataが表示色の判断をViewに残していないか？（根拠：docs/framework-rule.md:344）
- [ ] ViewがModelを直接受け取っていないか？（根拠：docs/framework-rule.md:363）
- [ ] Viewに解釈前の値を渡していないか？（根拠：docs/framework-rule.md:364）
- [ ] Viewが表示色や形式を判断しないか？（根拠：docs/framework-rule.md:316）
- [ ] Viewにゲームのルールが入り込んでいないか？（根拠：docs/framework-rule.md:304）
- [ ] Viewが状態やゲーム進行を変更しないか？（根拠：docs/framework-rule.md:303）
- [ ] Viewからセーブ・ロードを実行しないか？（根拠：docs/framework-rule.md:305）
- [ ] ViewがServiceを直接利用しないか？（根拠：docs/framework-rule.md:308）
- [ ] Presenterが担当外の責務で肥大化しないか？（根拠：docs/framework-rule.md:370）
- [ ] Modelが副作用や他Scene内部に触れないか？（根拠：docs/framework-rule.md:486）
- [ ] BGM切替が各SceneのViewに局所化されるか？（根拠：docs/framework-rule.md:552）
- [ ] Gameに共有状態を直接追加していないか？（根拠：docs/framework-rule.md:617）
- [ ] 描画・フレーム・private実装依存のテストでないか？（根拠：docs/framework-rule.md:790）
- [ ] AGENTS.mdが100行以内で規約本体へ導くか？（根拠：docs/framework-rule.md:833）
- [ ] Presenterに生座標計算が大量流入しないか？（根拠：docs/framework-rule.md:395）
- [ ] ゲームルールがPresenterやSceneに漏れないか？（根拠：docs/framework-rule.md:396）
- [ ] Scene状態をPresenterにも褽製しないか？（根拠：docs/framework-rule.md:397）
- [ ] 共有状態の所属が曖昧にならないか？（根拠：docs/framework-rule.md:804）
- [ ] 分割Presenterを外部公開しないか？（根拠：docs/framework-rule.md:411）
- [ ] Sceneが配線を越えてService処理を持たないか？（根拠：docs/framework-rule.md:428）
- [ ] Sceneに直接描画が入り込まないか？（根拠：docs/framework-rule.md:427）
- [ ] Sceneごとの入口や処理順がばらつかないか？（根拠：docs/framework-rule.md:436）
- [ ] Presenterの副作用を命令として返しているか？（根拠：docs/framework-rule.md:456）
- [ ] Presenterテストで状態とcommandを混同しないか？（根拠：docs/framework-rule.md:469）
- [ ] Modelに副作用や他のSceneへの依存がないか？（根拠：docs/framework-rule.md:486）
- [ ] Modelに描画系Pyxel依存が混入しないか？（根拠：docs/framework-rule.md:515）
- [ ] 新規状態がdict管理に戻らないか？（根拠：docs/framework-rule.md:486）
- [ ] Modelから音響を直接実行しないか？（根拠：docs/framework-rule.md:516）
- [ ] Modelが画面遷移を実行しないか？（根拠：docs/framework-rule.md:517）
- [ ] Modelが保存処理を直接呼ばないか？（根拠：docs/framework-rule.md:518）
- [ ] Modelが画面メッセージを直接表示しないか？（根拠：docs/framework-rule.md:519）
- [ ] Modelが時刻やsleepに依存しないか？（根拠：docs/framework-rule.md:520）
- [ ] Modelが他Sceneの内部状態を触らないか？（根拠：docs/framework-rule.md:521）
- [ ] playerの文字列キーアクセスが残らないか？（根拠：docs/framework-rule.md:700）
- [ ] Serviceの分類と責務が曖昧にならないか？（根拠：docs/framework-rule.md:540）
- [ ] SFX fallbackが既存slotを上書きしないか？（根拠：docs/framework-rule.md:549）
- [ ] ImageBanksがimport済み画像を巻き戻さないか？（根拠：docs/framework-rule.md:550）
- [ ] 廃止した音声管理の仕組みを戻していないか？（根拠：docs/framework-rule.md:552）
- [ ] BGMの切替判断が各SceneのViewから漏れないか？（根拠：docs/framework-rule.md:669）
- [ ] Serviceが許可外の状態を抱えないか？（根拠：docs/framework-rule.md:573）
- [ ] 保存対象の進行状態がServiceへ漏れないか？（根拠：docs/framework-rule.md:582）
- [ ] 保存しない画面の一時状態がGameStateに混ざらないか？（根拠：docs/framework-rule.md:588）
- [ ] Gameがruntime殻を越えて肥大化しないか？（根拠：docs/framework-rule.md:616）
- [ ] 移送済みfieldをGameで再初期化しないか？（根拠：docs/framework-rule.md:635）
- [ ] 撤去済みmapやroomsを復活させないか？（根拠：docs/framework-rule.md:630）
- [ ] プレイヤー状態とルールがPlayerModelから漏れないか？（根拠：docs/framework-rule.md:653）
- [ ] 旧player補助をルール正本へ戻さないか？（根拠：docs/framework-rule.md:661）
- [ ] 横断Serviceへ局所ルールを逃がさないか？（根拠：docs/framework-rule.md:671）
- [ ] Sceneがprefix付きフラット配置に戻らないか？（根拠：docs/framework-rule.md:730）
- [ ] 層クラス名からSceneと役割が消えないか？（根拠：docs/framework-rule.md:734）
- [ ] Presenterの主要メソッド名が逸脱しないか？（根拠：docs/framework-rule.md:748）
- [ ] Viewの入口がrender(vm)から逸脱しないか？（根拠：docs/framework-rule.md:754）
- [ ] 低優先テストだけで変更を通さないか？（根拠：docs/framework-rule.md:768）
- [ ] Presenterのテストで命令と更新後の状態を見たか？（根拠：docs/framework-rule.md:779）
- [ ] テストがPyxel描画結果に密結合しないか？（根拠：docs/framework-rule.md:790）
- [ ] テストが固定フレーム数に依存しないか？（根拠：docs/framework-rule.md:791）
- [ ] テストがprivate状態の確認だけにならないか？（根拠：docs/framework-rule.md:792）
- [ ] Scene構造とルールを同時に大改造しないか？（根拠：docs/framework-rule.md:807）
- [ ] 人とAIの両方から生成物とpyxresを守れるか？（根拠：docs/framework-rule.md:816）
- [ ] AGENTSからM1〜M5と検証法が消えないか？（根拠：docs/framework-rule.md:820）
- [ ] 規約文書の3層導線が切れないか？（根拠：docs/framework-rule.md:828）
- [ ] AGENTSが100行を超えて自動読込を圧迫しないか？（根拠：docs/framework-rule.md:833）
- [ ] 失敗を成功扱いして成果物を壊さないか？（根拠：docs/framework-rule.md:56）

## D. UX方針

**読むとき** 子どもが見る文・会話・操作・進行・編集結果、保存・配布・スマホやブラウザでの体験を変える。内部の判定も含む

- [ ] せりふやメニューが子どもに読めない表記にならないか？（根拠：docs/ux-policy.md:12）
- [ ] 子ども向け画面に英語や内部用語が露出しないか？（根拠：docs/ux-policy.md:14）
- [ ] 案内や結果表示が次の選択を迷わせないか？（根拠：docs/ux-policy.md:19）
- [ ] 会話を進めたときに今のページだけが表示されるか？（根拠：docs/ux-policy.md:20）
- [ ] ガイドが答えまで先に明かさないか？（根拠：docs/ux-policy.md:21）
- [ ] 次に踏む場所を見て判断できなくならないか？（根拠：docs/ux-policy.md:22）
- [ ] 押下直後の反応や画面切替が分かりにくくないか？（根拠：docs/ux-policy.md:26）
- [ ] 進行不能時に次の操作が分からなくならないか？（根拠：docs/ux-policy.md:28）
- [ ] 上書き・削除・変更破棄が確認なく進まないか？（根拠：docs/ux-policy.md:32）
- [ ] Code Makerが子どもの編集面でなくならないか？（根拠：docs/ux-policy.md:33）
- [ ] AIが子どもの絵や音を勝手に置き換えないか？（根拠：docs/ux-policy.md:34）
- [ ] importでcodeまで採用すると誤解されないか？（根拠：docs/ux-policy.md:35）
- [ ] 公開URL相当で開いてすぐ遊べなくならないか？（根拠：docs/ux-policy.md:41）
- [ ] スマホの全画面プレイ導線が失われないか？（根拠：docs/ux-policy.md:40）
- [ ] 「あそんでみる」がリンク切れにならないか？（根拠：docs/ux-policy.md:42）
- [ ] previewなしで古いcardが表示されないか？（根拠：docs/ux-policy.md:43）
- [ ] 子どもが自分たちのゲームだと感じられるか？（根拠：docs/ux-policy.md:49）
- [ ] ゲームへの反映を子どもが最終決定できるか？（根拠：docs/ux-policy.md:47）
- [ ] 親向けUIやログが子どもの体験を邪魔しないか？（根拠：docs/ux-policy.md:48）
- [ ] 宿屋の料金が「とまる？」より後にならないか？（根拠：docs/ux-policy.md:55）
- [ ] 店の所持バッジが切れて読めなくならないか？（根拠：docs/ux-policy.md:56）
- [ ] HP・MP満タン時に宿代だけ減らないか？（根拠：docs/ux-policy.md:57）
- [ ] status barのzone名で未定義エラーが出ないか？（根拠：docs/ux-policy.md:58）
