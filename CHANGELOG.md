# Changelog

as-built-atlas の版ごとの変更です。形は [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に、版の付け方は [Semantic Versioning](https://semver.org/lang/ja/) に従います。0 系の間は、互換が切れる変更で 2 番目の数を上げます ([版の決まり](docs/rules/release.md))。

更新でやることは、[移行ガイド](docs/guide/migration.md)にあります。手を動かす変更がある版には、版の見出しの直後に、移行ガイドへのリンクがあります。

## [Unreleased]

## [0.6.3] - 2026-12-15

> 更新で手を動かすことがあります: [移行ガイドの 0.6.3](docs/guide/migration.md#upgrading-to-063-from-062)

### Changed

- `batch-kestra`: `find` で対象を選ぶ所に、`list` を 1 件書く
- `batch-kestra`: 出力先を用意する `mkdir -p` の後の追記を、`append` と書く
- 入口を分析する手順 (版 0.4.9): 動く `find` が GNU か BSD か分からないときは、`-mtime` の日数を言い換えず、引数をそのまま写す
- ことり書店の正解に、`find` の `list` を 2 件足した

### Security

- 配布イメージの OS パッケージ (openssl、libc など) を更新した
- 同梱の uv を 0.13.15 に上げた
- uv の中の `rsa` 0.9.10 (CVE-2023-49092) を、期限付きの例外にした (uv の最新版でも未修正)

## [0.6.2] - 2026-11-26

> 更新で手を動かすことがあります: [移行ガイドの 0.6.2](docs/guide/migration.md#upgrading-to-062-from-061)

### Added

- `cli`、`ui-nextjs`、`ui-sveltekit`: 段の種類を表す語の一覧を足した ([プロファイルの一覧](docs/reference/profiles.md))
- `ui-nuxt`、`ui-vue-router`: 外の段の `sdk` と `library` の分け方を足した (`ui-android` と同じ)
- `batch-kestra`: 段にする外部のコマンド (`pg_dump`、`aws` など) と、段にしない標準のコマンド (`find`、`gzip` など) の決まりを足した
- 入口を分析する手順 (版 0.4.8) とレビューの手順に、読み方が割れやすい所の決まりを足した
- 形式の見本 (`.abatlas/tests/fixtures/result-housekeeping.yaml`) に、外部のコマンドの読み書きを呼ぶ側の段に書く例を足した

### Changed

- `cli`: 外部のコマンドの段を `cli` と書く (`command` は入口の段の語)
- `ui-nextjs`: API の受け口を、App Router は `route_handler`、Pages Router は `route` と書く
- `ui-nextjs`: Pages Router の、描く前にデータを読む関数を `function`、画面が読み込む自前のスクリプトを `script` と書く
- `batch-github-actions`: 外部のコマンドの段を `cli` と書く (前の `command` も誤りにしない)
- ことり書店の正解を、足した決まりに合わせた (`--dry-run` の呼び出し、`find` の日数、`KOTORI_ENV`、`gzip` の読み込み)
- これまでの JSON の形で計算できなかった値 (日時を項目名にした所などがある値) の中の、時差の付いた日時のダイジェストを、同じ時刻にそろえて計算する (`2026-01-05T00:00:00Z` と `2026-01-05T09:00:00+09:00` が同じになる)

### Fixed

- 承認の封などのダイジェストの計算で、自分を中に含む YAML のアンカーや、入れ子が深すぎる値があると、Python のエラーで止まっていた。直す所を知らせて、終了コード 2 で止まる

## [0.6.1] - 2026-11-24

> 更新で手を動かすことがあります: [移行ガイドの 0.6.1](docs/guide/migration.md#upgrading-to-061-from-060)

### Added

- 使う人の手引きを書き、分析リポジトリに配る。`init` と `upgrade` の終わりに、手引きの場所 (`.abatlas/docs/guide/README.md`) を表示する ([手引き](docs/guide/README.md))
- `code-map . --check`: 入口が 1 つも出ていない定義ファイルを見つける。作業定義に `analysis.entry_file_patterns` を書く ([定義ファイルと入口の照合](docs/reference/update-commands.md))
- `evidence`: 根拠の行の前後 5 行に、主張した名前が無い主張を並べる。合否は付けない ([コマンドの一覧](docs/reference/commands.md))
- 入口を分析する手順とレビューの手順で、`evidence` の一覧を出して確かめる
- `api`、`batch-kestra`: 段の種類を表す語の一覧を足した
- 入口を分析する手順とレビューの手順に、読み方が割れていた所の決まりを足した (作業ツリーでない対象の版の確かめ方、ファイルの移動の書き方、指摘の種類と重さなど)

### Changed

- 配布物の文書の置き場を、`.abatlas/docs/` の `guide/`、`architecture/`、`reference/` に分けた
- `batch-kestra`: スクリプトが直接呼ぶ外部のコマンドの読み書きを、呼ぶ側の段に書く
- 入口の定義ファイル、`target.scope`、根拠のパスを、どの OS でも「/」区切りで比べる

### Fixed

- 抽出器を探せない、起動できない、設定 (`run`) を読めないときに、Python のエラーで止まるか、同じ名前の別の抽出器へ進んでいた。原因を表示して、終了コード 2 で止まる
- 項目名に文字列と文字列でないもの (`true:` など) が混ざっていると、次の所で Python のエラーで止まっていた
  - 形式の違反を並べるとき
  - 一括承認の案を作るとき (`propose`) のダイジェストの計算
  - 入口の一覧の検査 (`validate entries`) の `approval.reuse`。承認の後に内容が変わったものとして指摘する

## [0.6.0] - 2026-11-22

> 更新で手を動かすことがあります: [移行ガイドの 0.6.0](docs/guide/migration.md#upgrading-to-060-from-050)

### Added

- 入口の一覧と作業の一覧を、まとめて承認する ([一括承認の手順](docs/guide/first-analysis.md))
  - 「今回の分析を進めて」と頼むと、AI が採否と作業の案を作り、判断が要る点をまとめて聞く
  - 一度の承認で再利用が確定し、分析が要る入口の作業が始まる
  - 中断しても、同じ承認から再開できる

## [0.5.0] - 2026-11-22

> 更新で手を動かすことがあります: [移行ガイドの 0.5.0](docs/guide/migration.md#upgrading-to-050-from-044)

### Added

- `impact`: 対象の Git が更新された後に、入口ごとの作業、理由、呼び出しの経路を出す ([分析を更新する手順](docs/guide/update-analysis.md))
- `reuse`: 前の結果をそのまま使うと確かめた入口を、再利用として記録する

### Changed

- `validate result --work`: 有効な再利用の記録がある入口も合格にする

## [0.4.4] - 2026-11-22

### Added

- 紹介ページと README を、英語でも読めるようにした

### Changed

- CLI の分析の見本を stfw にした

### Security

- 配布イメージの OS パッケージと uv を更新した
- 配布の前に amd64 と arm64 の両方を検査し、修正版のある脆弱性が残ると公開を止める。公開した後も、週 1 回検査する

## [0.4.3] - 2026-11-20

### Added

- 構成の「3D」: 入口からデータストアや外部の接続先に至る呼び出しをたどる
  - 全体図は、ティアを同心円の筒で、レイヤーやデータストアの種類を筒の側面で表す。面を選ぶと、そこに届く入口からの経路が強調される
  - ティアを開くと、レイヤーごとに入口のパスが面として並ぶ。回転、移動、拡大縮小で視点を変えられる

### Changed

- 入口を分析する手順 (版 0.4.3) で、迷いが出ていた所を決めた
  - 条件が「A かつ B」で、片方が決して成り立たない呼び出しは、辿らない
  - 画面の入口では、入口の定義に書いてある「いまどの画面か」を、固定の値と見る。パラメータとクエリは、固定の値と見ない
  - すでに書いた処理を別の所から呼ぶときと、分かれ道の先に段にする処理が無いときは、もう一度書かない
  - この版ではいつも通る権限の確認は、確認として残し、いつも通ることを添える

## [0.4.2] - 2026-11-19

> 更新で手を動かすことがあります: [移行ガイドの 0.4.2](docs/guide/migration.md#upgrading-to-042-from-041)

### Added

- 見本を、プロファイルごとに 1 つ置いた。足したのは 9 つ (API、コマンドラインの道具、dbt、GitHub Actions、Vue Router、Nuxt、SvelteKit、Android、iOS) ([見本の一覧](docs/reference/examples.md))
- プロファイルの項目 `split_from` (任意): 入口の層が、どの層の処理を別の入口に分けたものかを書く
- `ui-nextjs`、`ui-vue-router`、`ui-nuxt`、`ui-sveltekit`: `part` の層に `split_from: [component]` を書いた

### Changed

- 集計表「別の入口に分ける候補」(`mart_split_candidates`) は、プロファイルが別の入口に分けられると決めた層の処理だけを出す
- 入口を分析する手順: この入口から届かないように見える呼び出しを、理由で書き分ける
  - 固定の値で閉じている、手前のコードが弾く: 辿らない
  - 入口の外から来る値で決まる: 条件付きで書く
  - 呼び出し元によって閉じたり開いたりする処理は、開いている呼び出し元の下に、もう一度書く

## [0.4.1] - 2026-11-19

> 更新で手を動かすことがあります: [移行ガイドの 0.4.1](docs/guide/migration.md#upgrading-to-041-from-040)

### Added

- `ui-nextjs`、`ui-vue-router`、`ui-nuxt`、`ui-sveltekit`: 多くの入口が描く大きな部品を、別の入口 (`part`) に分ける
  - 候補は、集計表「別の入口に分ける候補」(`mart_split_candidates`) に出る。3 件以上の入口が通り、下に 10 以上の段を持つ処理が候補になる
- 入口を見つける手順に、分析が進んだ後に入口を見直す手順を足した
- README の画像に、観点のページ (動きを変える物、権限の確認) を足した
- umami の見本で、サイトの画面 21 個が描く部品を別の入口に分けて、分析し直した

### Changed

- 読み書きの箇所の数 (`io_count`) は、同じ入口の中で同じ処理をもう一度書いた分を数えない

### Fixed

- 観点のページの図と、分析の届く範囲のフォルダの木の上に、`null` と出ていた (0.4.0 で入った不具合)

## [0.4.0] - 2026-11-18

> 更新で手を動かすことがあります: [移行ガイドの 0.4.0](docs/guide/migration.md#upgrading-to-040-from-030)

### Added

- プロファイルを 7 つ足した
  - `ui-sveltekit`: SvelteKit の画面。入口は `+page.svelte`、`+layout.svelte`、`hooks.server`
  - `ui-nuxt`: Nuxt の画面。入口は pages、layouts、app.vue、global の route middleware、server middleware
  - `ui-android`: Android のアプリ。入口は Navigation の行き先、Activity、OS から起動される class など
  - `ui-ios`: iOS のアプリ。入口は行き先の enum の case、アプリ全体の枠、OS から起動される入口
  - `ui-android`、`ui-ios` は、端末の中の保存 (Room、DataStore、SwiftData、UserDefaults、Keychain) を読み書きに書く
  - `api`: サーバー側で操作を受けて処理するシステム。入口は操作 1 つ (HTTP なら URL とメソッドの組)
  - `transform-dbt`: dbt の変換。入口は model 1 つで、上流の model を読み書きで表す
  - `batch-github-actions`: GitHub Actions の自動処理。入口は workflow 1 つ
- 抽出器 `abatlas-extract nested-keys`: 定義ファイルの入れ子のキーの組を入口にする (OpenAPI の `paths.<URL>.<メソッド>` など)
- 表示の種類 `heat` (行と列の組ごとの数) と `bridge` (真ん中の物と、左右につながる入口)。ツリーに数の列 (`keys.value`)
- 集計表の宣言の `topic` (観点の表が答える問いの組) と `rollup` (物ごとのまとめ方)
- API の `GET /marts/{name}/groups` と、MCP のツール `group_mart`。絞り込みの `<列>__empty=1`
- 集計表 5 つ: `mart_guard_map`、`mart_behavior_map`、`mart_setting_spread`、`mart_entry_link_hubs`、`mart_unreached_dirs`
- `ui-nextjs`: Pages Router (`pages/`) に使える。App Router と両方がある対象でも、同じ URL は同じ id にする
- `ui-nextjs`: データの読み書きか外部への送信に至る `middleware.ts` を、画面を包む入口にできる
- `ui-nextjs`、`ui-vue-router`: 保存された設定で選ばれて描かれる部品を、別の入口 (`part`) に分ける。画面と部品は、つながりの種類 `embed` で結ぶ
- 作業定義の `analysis.models`: 分析とレビューをサブエージェントに任せるときのモデルを決める
- 分析の手順に、複数の入口をまとめて分析するときの進め方を足した

### Changed

- 観点のページを、直す物から入口を引く形に作り直した。表を 5 つの組 (権限、データの細部、つながり、動きを変える物、分析の届く範囲) にまとめ、同じ物を 1 行にまとめた
- 集計表 `mart_data_links` の表示の種類を、`table` から `bridge` にした
- `ui-vue-router`: 版を 0.4.0 に上げた。入口のファイルの中の見張り (`watch`) の扱いなどを決め直した
- 入口を分析する手順 (版 0.4.1): 固定の値で閉じている呼び出しを、辿らない

## [0.3.0] - 2026-11-18

> 更新で手を動かすことがあります: [移行ガイドの 0.3.0](docs/guide/migration.md#upgrading-to-030-from-020)

### Added

- 分析の観点: 呼び出しの条件、読み書きする列と書く値、ほかの入口へのつながり、権限の確認、動きを変える設定、業務のルール、テストとの対応 (作業定義で選んだときだけ)
- データの辞書 (`analysis/data-dictionary.yaml`): 列ごとの区分 (個人情報など) を、エージェントが案として書き、人が承認する。コマンド `dictionary` と skill `abatlas-classify-data`
- 観点の集計表 10 個。画面のメニュー「aspects」と、入口のページのタブに出る
- 集計表 `mart_data_links` (データを介したつながり) と `mart_unreached_files` (どの入口からも辿られないファイル)
- プロファイル `cli`: コマンドラインから起動する道具。入口はコマンド 1 つ
- コマンド `diff`: 前の分析結果といまの分析結果を、入口ごとに比べる
- 複雑度の集計表に、分岐の数と、失敗のときだけ動く処理の数を足した
- umami の見本を、入口 66 件すべての分析結果にした

### Changed

- 入口を分析する手順 (版 0.4.0): 新しい観点を書く
- 画面の複雑度の表は、層をまたぐ呼び出しの数の代わりに、分岐の数を出す
- 集計 (`build`) は、分析結果を `validate result` と同じ検査に通す
- `ui-nextjs`、`ui-vue-router`: 同じ処理が複数の所から呼ばれるときは、入口から辿って最初に着いた所の下に書く
- レビューの検査 (`validate review --result`) は、`analyzer.reviewed.findings_open` が、レビューのファイルから数えた値と合うかも見る
- レビューの指摘の種類に、`classification_mismatch` と `missing_item` を足した

### Fixed

- 分析結果が数千行になると、集計が「引用符が閉じていない」で失敗することがあった
- レビューの指摘に従って段を消すと、その指摘が「無い段を指している」と、検査に落ちていた
- 業務のルールを持つ段を、終端として認めていなかった

## [0.2.0] - 2026-11-17

> 更新で手を動かすことがあります: [移行ガイドの 0.2.0](docs/guide/migration.md#upgrading-to-020-from-010)

### Added

- 抽出器 `abatlas-extract listed`: 抽出器で取れない入口を、エージェントが根拠と理由を付けて足す。足した入口には印が付く
- 抽出器 `abatlas-extract ast`: コードの中の定義から入口を出し、読めなかった場所を知らせる。読める言語は 23
- コマンド `code-search` (構文で探す)、`extractors` (抽出器の設定項目の説明)、`enumerate --dry-run` (候補を 1 行 1 件で出す)
- プロファイル `ui-vue-router`: Vue Router の画面を持つシステム
- 集計表 `mart_entry_complexity`: 入口ごとの複雑度。画面の分析の状況のページに出る
- 分析とレビューの手順に、レビューの後の扱い、打ち切りの扱い、時刻の書き方を足した

### Changed

- `enumerate`: 人が判断した後に、同じ id の指す先 (階層パス、層、定義のファイル) が変わった入口を `candidate` に戻す
- `enumerate`: 同じ id が 2 つの抽出器から、違う入口 (指す先か行が違う) として出たら止まる。前は警告して片方を残していた

### Removed

- 集計表 `mart_entry_overview` の列 `complexity`

## [0.1.0] - 2026-11-16

### Added

- 最初の公開

[Unreleased]: https://github.com/suwa-sh/as-built-atlas/compare/v0.6.3...HEAD
[0.6.3]: https://github.com/suwa-sh/as-built-atlas/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/suwa-sh/as-built-atlas/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/suwa-sh/as-built-atlas/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/suwa-sh/as-built-atlas/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/suwa-sh/as-built-atlas/compare/v0.4.4...v0.5.0
[0.4.4]: https://github.com/suwa-sh/as-built-atlas/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/suwa-sh/as-built-atlas/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/suwa-sh/as-built-atlas/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/suwa-sh/as-built-atlas/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/suwa-sh/as-built-atlas/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/suwa-sh/as-built-atlas/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/suwa-sh/as-built-atlas/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/suwa-sh/as-built-atlas/releases/tag/v0.1.0
