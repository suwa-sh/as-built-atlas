# Migration Guide

[← 手引きの入口へ](README.md)

いつもの更新の手順は、[配布物を新しくする](upgrade.md)にあります。
この文書は、それに加えて手を動かす変更だけを、版ごとに書きます。
飛び越える版の節を、古い版から順に読みます。

更新の前に読むときは、as-built-atlas のリポジトリの最新の移行ガイド (main の `docs/guide/migration.md`) で、更新先の版までの節を読みます。
分析リポジトリの中のこの文書 (`.abatlas/docs/guide/migration.md`) は、いま入っている版までの分です。
版ごとの変更の一覧は、as-built-atlas のリポジトリの `CHANGELOG.md` にあります。

## Impact Levels

| Level | 意味 |
|---|---|
| High | 当たる人は、手を動かさないと、集計かコマンドが止まるか、結果が分析し直しの対象になる |
| Medium | 条件に当たるときだけ、止まる、結果が古いと扱われる、分析の漏れが出る、承認のやり直しが要る |
| Low | 止まらない。数、表示、自前の道具での読み方、戻し方が変わる |

## Summary

| Version | Highest impact | Re-analysis |
|---|---|---|
| [0.6.3](#upgrading-to-063-from-062) | Medium | `batch-kestra` の一部 |
| [0.6.2](#upgrading-to-062-from-061) | Medium | 7 つのプロファイルの一部 |
| [0.6.1](#upgrading-to-061-from-060) | Medium | `api` と `batch-kestra` の一部 |
| [0.6.0](#upgrading-to-060-from-050) | Low | None |
| [0.5.0](#upgrading-to-050-from-044) | Low | None |
| 0.4.4 | None | None |
| 0.4.3 | None | None |
| [0.4.2](#upgrading-to-042-from-041) | Low | None |
| [0.4.1](#upgrading-to-041-from-040) | Low | None |
| [0.4.0](#upgrading-to-040-from-030) | High | `ui-vue-router` のすべて。`ui-nextjs` で、データに届く middleware を持つ対象は、その middleware |
| [0.3.0](#upgrading-to-030-from-020) | High | すべて |
| [0.2.0](#upgrading-to-020-from-010) | Medium | None |

Re-analysis の「一部」は、対象の変更に合わせて分析を更新するとき (`impact`、`propose`) に、分析し直しと判定される入口があることを指します。
分析リポジトリの中のプロファイル (標準の置き場は `.abatlas/profiles/<id>`) を使っていれば、説明が変わった入口が当たります。
「一部」の版でも、前の版で分析した結果は、検査、集計、画面で、そのまま使えます。

入口を分析し直したときは、最後にもう一度、集計し直して (`build`)、画面と MCP を起動し直します。

## Upgrading to 0.6.3 from 0.6.2

### Profile Context Updated: batch-kestra

- **Impact**: Medium
- **Affected**: `batch-kestra` のプロファイルを使っていて、次のどれかをする
  - 対象の変更に合わせて、分析を更新する (`impact`、`propose`)
  - まだ承認していない案を承認する
  - 残っている一括承認の作業を進める
  - 前の結果を再利用している入口を集計する
- **Steps**:
  1. 承認していない案と、残っている一括承認の作業は、案を作り直し (`propose`)、承認する (`approve`)
  2. 再利用している入口は、`impact` で判定し、再利用を確かめ直す (`reuse`、または一括承認) か、分析し直す
  3. 集計し直す (`build`)
- **If skipped**: `approve` と `queue` が、案と照合できずに止まる。再利用した入口が、集計で古い結果として扱われる
- **Re-analysis**: 分析済みの入口は、そのまま使える。分析リポジトリの中のプロファイルを使っていれば、`impact` と `propose` が、説明が変わった入口を分析し直しと判定する。案、一括承認、再利用の照合は、プロファイルの置き場によらず当たる

### Sample Answers Updated: Kotori Books

- **Impact**: Low
- **Affected**: ことり書店の正解で、適合率と再現率を測っている (`evaluate`)
- **Steps**:
  1. 前の値と比べるときは、前の結果も新しい正解で測り直す (`find` の `list` を 2 件足した)
- **If skipped**: 前の正解で測った値と、そのまま比べられない
- **Re-analysis**: None

## Upgrading to 0.6.2 from 0.6.1

### Profile Context Updated: 7 Profiles

- **Impact**: Medium
- **Affected**: `cli`、`ui-nextjs`、`ui-sveltekit`、`ui-nuxt`、`ui-vue-router`、`batch-kestra`、`batch-github-actions` のどれかを使っていて、次のどれかをする
  - 対象の変更に合わせて、分析を更新する (`impact`、`propose`)
  - まだ承認していない案を承認する
  - 残っている一括承認の作業を進める
  - 前の結果を再利用している入口を集計する
- **Steps**:
  1. 承認していない案と、残っている一括承認の作業は、案を作り直し (`propose`)、承認する (`approve`)
  2. 再利用している入口は、`impact` で判定し、再利用を確かめ直す (`reuse`、または一括承認) か、分析し直す
  3. 集計し直す (`build`)
- **If skipped**: `approve` と `queue` が、案と照合できずに止まる。再利用した入口が、集計で古い結果として扱われる
- **Re-analysis**: 分析済みの入口は、そのまま使える。分析リポジトリの中のプロファイルを使っていれば、`impact` と `propose` が、説明が変わった入口を分析し直しと判定する。案、一括承認、再利用の照合は、プロファイルの置き場によらず当たる。入口を分析する手順の版の違い (0.4.7 と 0.4.8) だけでは、判定は出ない。前の書き方は、レビューで指摘されない

### Digest of Timezone-Aware Datetimes

- **Impact**: Medium
- **Affected**: ダイジェストを計算する値 (入口の一覧の属性、抽出器の既定値など) に、次の 2 つがそろう所がある
  - これまでの JSON の形で計算できなかった値 (日時を項目名にした所、`true:` などの文字列でない項目名が混ざった所がある値)
  - その中に、時差の付いた日時 (`Z` や `+09:00` の付いたもの)
- **Steps**:
  1. 承認していない案と、残っている一括承認の作業は、案を作り直し (`propose`)、承認する (`approve`)
  2. 再利用している入口は、`impact` で判定し、再利用を確かめ直す (`reuse`、または一括承認) か、分析し直す
  3. 集計し直す (`build`)
- **If skipped**: 承認と再利用の照合が合わない。`approve` と `queue` が止まり、再利用した入口が古い結果として扱われる
- **Re-analysis**: None。これまでの JSON の形で計算できた値のダイジェストは、変わらない

### Sample Answers Updated: Kotori Books

- **Impact**: Low
- **Affected**: ことり書店の正解で、適合率と再現率を測っている (`evaluate`)
- **Steps**:
  1. 前の値と比べるときは、前の結果も新しい正解で測り直す
- **If skipped**: 前の正解で測った値と、そのまま比べられない
- **Re-analysis**: None

## Upgrading to 0.6.1 from 0.6.0

### Profile Context Updated: api and batch-kestra

- **Impact**: Medium
- **Affected**: `api` か `batch-kestra` を使っていて、次のどれかをする
  - 対象の変更に合わせて、分析を更新する (`impact`、`propose`)
  - 残っている一括承認の作業を進める (`queue` に残りがある)
  - 前の結果を再利用している入口を集計する
- **Steps**:
  1. 残っている一括承認の作業は、案を作り直し (`propose`)、承認し直す (`approve`)
  2. 再利用している入口は、`impact` で判定し直し、再利用を確かめ直すか、分析し直す
  3. 集計し直す (`build`)
- **If skipped**: `queue` が「承認時の入口・対象・規約と照合できません」で止まる。再利用した入口が、照合できなくなる
- **Re-analysis**: 分析済みの入口は、そのまま使える。更新の前のコミットを基準に計画を作ると、対象のコードが変わっていない入口も、分析し直しと判定される

### Evidence Reasons for New Results Only

- **Impact**: Low
- **Affected**: `evidence` の一覧に並ぶ主張がある結果を持っている
- **Steps**:
  1. 入口を分析する手順の版 0.4.6 より前の結果は、そのままでよい (名前が近くに無い理由を書き足さなくても、レビューは指摘しない)
  2. 0.4.6 以降の手順で分析した結果は、根拠を直すか、名前が近くに無い理由を `notes` に書く
- **If skipped**: 0.4.6 以降の結果は、レビューで指摘される
- **Re-analysis**: None

### Distributed Docs Moved

- **Impact**: Low
- **Affected**: 自前の道具やメモで、配布物の文書 (`.abatlas/` の下) の場所を指している
- **Steps**:
  1. 次の表で書き換える (`upgrade` が新しい配置に置き換えるので、ほかには何もしなくてよい)

     | これまで | これから |
     |---|---|
     | `.abatlas/README.md` | 配らない。入口は `.abatlas/docs/guide/README.md` |
     | `.abatlas/docs/architecture/formats.md`、`api.md`、`examples.md` | `.abatlas/docs/reference/` の同じ名前のファイル |
     | `.abatlas/docs/architecture/profiles.md` | `.abatlas/docs/reference/profiles.md` と、`.abatlas/docs/reference/profiles/<id>.md` |
     | `.abatlas/docs/architecture/` にあった、コマンドと集計表の仕様 | `.abatlas/docs/reference/` の `commands.md`、`update-commands.md`、`marts.md` |

- **If skipped**: 古い場所を指したリンクが切れる
- **Re-analysis**: None

### Extractor Errors Exit with Code 2

- **Impact**: Low
- **Affected**: `enumerate` などの終了コードを、自前の道具で見ている
- **Steps**:
  1. 抽出器を探せない、起動できないときも、終了コード 2 になることを受け入れる
- **If skipped**: 自前の道具が、知らない終了コードとして扱う
- **Re-analysis**: None

## Upgrading to 0.6.0 from 0.5.0

### Rolling Back to 0.5.0

- **Impact**: Low
- **Affected**: 一括承認を使った後に、0.5.0 に戻す
- **Steps**:
  1. いまの分析資産をコミットで残す
  2. 別の checkout で、一括承認の前の分析資産と、対応する対象の版を使う
- **If skipped**: 一括承認で `analysis/entry-list.yaml` に加わった承認の記録を、0.5.0 は扱えない
- **Re-analysis**: None

## Upgrading to 0.5.0 from 0.4.4

### Reuse Records in Validation

- **Impact**: Low
- **Affected**: 自前のランナーで、分析結果の版を読んでいる
- **Steps**:
  1. `effective_commit` を今回使える版、`target_commit` を実際に分析した版として読む (`validate result --work` は、有効な再利用の記録がある入口も合格にする)
- **If skipped**: 再利用した入口の版を、取り違える
- **Re-analysis**: None

### Rolling Back to 0.4.4

- **Impact**: Low
- **Affected**: 再利用を使った後に、0.4.4 に戻す
- **Steps**:
  1. 更新の後の分析資産をコミットで残す
  2. 別の checkout に、更新の前の分析資産、対象のコード、固定した前のイメージをそろえる
  3. 検査と集計をやり直す
- **If skipped**: 前の版は再利用の記録を知らないので、検査に落ちる
- **Re-analysis**: None

## Upgrading to 0.4.2 from 0.4.1

### Split Candidates Limited by Profile

- **Impact**: Low
- **Affected**: 集計表「別の入口に分ける候補」(`mart_split_candidates`) を読んでいる
- **Steps**:
  1. 集計し直す (`build`)。どの入口も通るサーバー側の確認などが、表から消える (見本の umami では、98 件が 66 件)。画面を持たないプロファイル (API、バッチなど) では、何も出ない
  2. 自前のプロファイルで候補を出したいときは、入口の層に `split_from` を書いてから、集計し直す
- **If skipped**: 集計し直さないと、前の候補が残る。自前のプロファイルに `split_from` を書かないと、集計し直した後に候補が出ない
- **Re-analysis**: None

## Upgrading to 0.4.1 from 0.4.0

### IO Count Excludes Repeated Frames

- **Impact**: Low
- **Affected**: 読み書きの箇所の数 (`io_count`) を読んでいる
- **Steps**:
  1. 集計し直す (`build`)
- **If skipped**: 入口の概要、読み書きの表、列の読み書き、層のつながりの数が、2 回数えたままになる (見本の umami では、3,619 件のうち 388 件)
- **Re-analysis**: None

## Upgrading to 0.4.0 from 0.3.0

### Profile Version Bumped: ui-vue-router

- **Impact**: High
- **Affected**: `ui-vue-router` を使っている
- **Steps**:
  1. 入口を分析し直す ([分析し直しが要るとき](upgrade.md#分析し直しが要るとき))
- **If skipped**: 0.3.0 の結果に、分析し直しの印が付いたままになる
- **Re-analysis**: `ui-vue-router` のすべての入口

### Middleware as an Entry: ui-nextjs

- **Impact**: Medium
- **Affected**: `ui-nextjs` を使っていて、データの読み書きか外部への送信に至る `middleware.ts` を持つ対象を分析している
- **Steps**:
  1. 入口を見つける手順をやり直して、middleware を入口に足す
  2. 足した 1 件を分析する (画面の結果は、分析し直さなくてよい)
- **If skipped**: middleware の処理が、どの入口の結果にも入らない
- **Re-analysis**: 足した middleware の入口だけ

### View Type of mart_data_links Changed

- **Impact**: Low
- **Affected**: 集計表の宣言 (`view`) を、自前の道具で読んでいる
- **Steps**:
  1. 表示の種類 `bridge` と `heat` を受け入れる (行の読み方は、これまでと同じ)
- **If skipped**: 自前の道具に、知らない種類が出る
- **Re-analysis**: None

## Upgrading to 0.3.0 from 0.2.0

### New Analysis Aspects

- **Impact**: High
- **Affected**: すべての分析リポジトリ
- **Steps**:
  1. 入口を分析し直す。費用は、前より増える
- **If skipped**: 結果は読めるが、分析し直しの対象になる。足した集計表は、その入口について空になる
- **Re-analysis**: すべての入口

### Caller Rule Changed: ui-nextjs and ui-vue-router

- **Impact**: High
- **Affected**: `ui-nextjs` か `ui-vue-router` を使っている
- **Steps**:
  1. 入口を分析し直す (上の「New Analysis Aspects」と同じ 1 回で済む)
- **If skipped**: 結果が、分析し直しの対象のまま残る
- **Re-analysis**: この 2 つのプロファイルのすべての入口

### Build Validates Results

- **Impact**: Medium
- **Affected**: `validate result` の検査に通らない結果がある分析リポジトリ
- **Steps**:
  1. 先に `validate result` で、結果を確かめる
  2. 集計 (`build`) の出力に出た指摘を直す
- **If skipped**: 検査に通らない結果があると、集計が止まる。対象 (リポジトリ、範囲、コミット) が作業定義と違う結果は、止めずに知らせる
- **Re-analysis**: None

### Open Findings Count Checked

- **Impact**: Medium
- **Affected**: 結果に記録した、直っていない指摘の数 (`analyzer.reviewed.findings_open`) が、レビューのファイルと合っていない
- **Steps**:
  1. 直した指摘に `resolved: true` を書くか、結果の数を直す
- **If skipped**: 結果とレビューの組が、`validate review --result` に落ちる
- **Re-analysis**: None

### New Finding Kinds

- **Impact**: Low
- **Affected**: レビューのファイルを、自前の道具で読んでいる
- **Steps**:
  1. 指摘の種類 `classification_mismatch` と `missing_item` を受け入れる
- **If skipped**: 自前の道具に、知らない種類が出る
- **Re-analysis**: None

## Upgrading to 0.2.0 from 0.1.0

### Complexity Column Removed

- **Impact**: Medium
- **Affected**: API、MCP、自前の集計表で、`mart_entry_overview` の列 `complexity` を読んでいる
- **Steps**:
  1. 新しい集計表 `mart_entry_complexity` の列を読む。前の値は、`frame_count` と、`mart_entry_overview` の `io_count` の和
- **If skipped**: 列を読む所が失敗する
- **Re-analysis**: None

### Approved Entries Reset to Candidate

- **Impact**: Medium
- **Affected**: 列挙し直したとき、人が判断した入口のうち、同じ id の指す先 (階層パス、層、定義のファイル) が変わったものがある。抽出器の設定を変えたときのほか、対象のコードが変わったときにも起きる
- **Steps**:
  1. 列挙の出力の「candidate に戻す」を読み、その入口を承認し直す
- **If skipped**: 戻った入口が、承認されないまま残る
- **Re-analysis**: None

### Duplicate IDs Stop Enumeration

- **Impact**: Medium
- **Affected**: 抽出器を 2 つ以上使い、同じ id が、違う入口 (指す先が違うか、定義の行が違う) として出る
- **Steps**:
  1. 出力に出た 2 つの抽出器の、どちらかの id を変えるか、片方の設定から外す
- **If skipped**: 列挙 (`enumerate`) が止まる
- **Re-analysis**: None
