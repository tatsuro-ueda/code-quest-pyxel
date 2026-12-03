# Block Quest — コードのぼうけん

子どもが「コードを書き換えてゲームを育てる」ことを核に置いた、Pyxel製のRPG。

> **規約に従って実装するには？**
> [AGENTS.md](AGENTS.md) (≤100 行・最優先) → [docs/architecture.md](docs/architecture.md) (設計判断) / [docs/repository-structure.md](docs/repository-structure.md) (責務分担) / [docs/framework-rule.md](docs/framework-rule.md) (規約本体 M1〜M5) の順に辿ってください。


![Block Quest タイトル画面](assets/screenshots/title.png)

## ブラウザで遊ぶ

**▶ [いますぐ遊ぶ（GitHub Pages）](https://tatsuro-ueda.github.io/code-quest-pyxel/)**

ブラウザだけで動きます。インストール不要。スマホでも遊べます。

トップの「あそんでみる」から [`dist/play.html`](dist/play.html) を開きます。プレイ画面の「がぞうを ほぞん」でゲーム画面を PNG に保存できます。対応ブラウザでは保存先を選ぶ画面、それ以外ではダウンロードを使います。

ホーム画面への追加用に `manifest.json`・`sw.js`・`icons/` を用意しています。**ゲーム本体はオフライン対応ではありません**。通信できないときは `offline.html` の案内を表示します。トップとプレイ画面は `ga4.js` を読み込み、設定済みの GA4 測定 ID でアクセスを計測します。

## 操作方法

| 操作 | キーボード | ゲームパッド |
|---|---|---|
| 移動 | 矢印キー | 十字キー |
| 決定 | Z / Space / Enter | B ボタン |
| キャンセル / メニュー | X / Escape | A / Back ボタン |

戦闘・町メニュー・個人メニュー（X / Escape、ゲームパッドは A / Back）・セーブ・ショップなど、ふつうのRPGの操作感です。戦闘の先頭メニューは上下左右で選択でき、装備・道具・魔法・ショップ・売却の一覧には「もどる」があります。

## ゲームの特徴

- **コードのぼうけん** — 主人公は「プログラマー」。敵を倒すことを「りかいする」と呼ぶ
- **5つの魔法システム** — レベルに応じて新しい呪文を覚える
- **武器・防具・道具のショップ** — 町でお金を使って装備を整える
- **やどや & セーブ** — 町に戻って休む／記録を書き留める
- **マルチフェーズのボス戦** — 複数段階の戦いに挑む
- **すべて仮名・カタカナのUI** — 漢字が読めない子どもでも一人で遊べる

## ローカルで遊ぶ

```bash
# 1. 仮想環境を用意
python -m venv .venv
source .venv/bin/activate
pip install pyxel pyyaml pytest

# 2. pre-commit / post-commit hook を install（drift 検出 + top_changes.json 自動更新）
bash tools/install_hooks.sh

# 3. ゲームを起動
python main.py
```

`anthropic` は post-commit hook の AI 判定を使う場合だけ追加します（`pip install anthropic`）。ゲームの起動には不要です。

`tools/install_hooks.sh` は 2 つの hook を `.git/hooks/` に冪等インストールします：

- **pre-commit**: `.githooks/pre-commit` に委譲し、`make verify`（モジュール docstring drift / CJ ↔ カスタマージャーニー / カスタマージョブ整合 / scene_to_cj 対応表）を走らせる。失敗すればコミットがブロックされる。`TASKNOTE_PRECOMMIT=1` では tasknote lint も実行する。`pytest` は hook では実行しない。緊急時は `SKIP_TESTS=1 git commit` でバイパス可能。
- **post-commit**: `tools/update_top_changes.py` が走り、Claude Haiku が「子どもに関係ある変更」を判定して `top_changes.json` の先頭に追記し、`index.html` に反映して直前の commit に取り込む。`ANTHROPIC_API_KEY` と `anthropic` が必要（キー未設定なら警告してスキップ、判定の失敗で commit は止めない）。手動で `top_changes.json` を編集 → `python tools/render_top_changes.py` で kid-pixel `index.html` のマーカー間に反映できる。

CI でも同等の検証が `.github/workflows/verify.yml` で push / PR 時に走ります。

日常の回帰確認は `make test` を使ってください。これは `pytest.ini` により `real_repo_smoke`、`high_value_smoke`、`repo_scan_nightly` を除いた daily suite を実行します。thin CLI shim と高価値 integration smoke は `make test-smoke`、repo 全走査の guardrail / report 系は `make test-nightly` で明示的に回します。

llm-wiki 関連の補助テストには、別途 chezmoi 管理の共有コアが必要です。現在の helper は旧配置 `~/dotfiles/shared/llm-wiki-core/python` を参照しているため、その配置がない環境では全テストの収集や CLI テストが失敗します（ゲーム起動とは別の依存です）。

## 開発・ブラウザ配布の更新

開発時の入口は root `main.py` → `src/runtime/main_runtime.py`（互換 shim）→ `src/runtime/app.py::Game` です。各画面は `src/scenes/`、共有状態や処理は `src/shared/` に分かれています。

敵・道具・呪文などのデータは `assets/*.yaml` が正本で、`python tools/gen_data.py` が `src/generated/*.py` を生成します。画像・マップ・音の正本は `assets/blockquest.pyxres` で、子ども・親が Code Maker で編集します。

```bash
make build                            # verify → データ生成 → daily test → dist/ 更新
python tools/web_runtime_server.py    # 既定は http://127.0.0.1:8000/
```

`python tools/build_web_release.py` は配布物の生成だけを直接実行する入口です。root の `index.html` は書き換えず、`dist/` にブラウザ版・デスクトップ版・Code Maker 用 zip を生成します。プレイ画面のテンプレートは `templates/wrapper.html` です。

## Pyxel Code Maker で遊ぶ・改造する

[Pyxel Code Maker](https://kitao.github.io/pyxel/wasm/code-maker.html) にアップロードする場合は、[`dist/code-maker.zip`](dist/code-maker.zip) を使ってください。ゲームの実行に使うコードが1つの `main.py` にインライン化されています。

```
dist/code-maker.zip
└── block-quest/
    ├── main.py            (tools/codemaker_manifest.txt の対象をインライン化)
    └── my_resource.pyxres
```

## 配布物

- [`index.html`](index.html) — kid-pixel デザインのトップページ（プレイ導線 + 「あたらしくなったこと」）
- [`dist/play.html`](dist/play.html) / [`dist/index.html`](dist/index.html) — ゲームの埋め込み表示と画像保存を備えたプレイ画面
- [`dist/pyxel.html`](dist/pyxel.html) — プレイ画面から読み込む本番ブラウザ版のゲーム本体
- [`dist/pyxel.pyxapp`](dist/pyxel.pyxapp) — 本番デスクトップ版
- [`dist/code-maker.zip`](dist/code-maker.zip) — 本番 Code Maker アップロード用

## ドキュメント

設計と開発の経緯は次にまとめています：

- [`docs/customer-jobs.md`](docs/customer-jobs.md) — この製品で何を解決したいか
- [`docs/customer-journeys.md`](docs/customer-journeys.md) — 子どもと親にどんな体験を作るか
- [`docs/product-requirements-platform.md`](docs/product-requirements-platform.md) — 体験をどう約束し、どう確かめるか
- [`steering/`](steering/) — 機能ごとの task note と完了記録
- [`docs/llm-wiki-ops-schema.md`](docs/llm-wiki-ops-schema.md#tasknote-ship-flow) — 完了した task note を送信箱へ出し、business-docs へ送る手順（`steering/done/` は最終保管先ではない）

## ライセンス

未定（個人プロジェクト）。
