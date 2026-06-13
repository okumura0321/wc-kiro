# Implementation Plan: 2026 FIFA ワールドカップ 試合日程ページ

## Overview

単一の `index.html` ファイルとして実装する静的Webページ。
インライン CSS でレスポンシブレイアウト、インライン JavaScript で試合データ管理・フィルタリング・レンダリングを実現する。
プロパティベーステストは fast-check を使ったテストスクリプト（`test/`）として別途作成する。

---

## Tasks

- [x] 1. HTMLファイルの基本構造とメタ情報を実装する
  - `index.html` を作成し、`<meta charset>` / `<meta name="viewport">` / `<title>` を設定する
  - `<title>` は「2026 FIFA ワールドカップ 試合日程」とする
  - `<header>`・`<main>`・`<footer>` のセマンティック構造を配置する
  - _要件: 4.1、4.3、5.3_

- [x] 2. Match_Data（試合データ配列）を実装する
  - [x] 2.1 `const MATCHES` 配列を `<script>` 内に定義し、104試合分のデータをハードコードする
    - 各エントリに `id`, `date`（YYYY-MM-DD）, `time`（HH:MM）, `home`, `away`, `venue`, `round` を含める
    - `date` は `YYYY-MM-DD` 文字列形式とし、`<input type="date">` の `.value` と直接比較できるようにする
    - データは日付昇順で定義し、ソート処理を不要にする
    - グループA〜L（各4試合×3試合=36試合）→ ラウンド32（32試合）→ ラウンド16（16試合）→ 準々決勝（8試合）→ 準決勝（4試合）→ 3位決定戦（1試合）→ 決勝（1試合）の順
    - _要件: 1.1、1.3、1.4_

  - [ ]* 2.2 プロパティテスト: Property 3「日付昇順の保持」を記述する
    - **Property 3: 日付昇順の保持**
    - `filterMatches(MATCHES, date)` の結果で隣接する試合ペアが `matches[i].date <= matches[i+1].date` を満たすことを検証する
    - **Validates: 要件 1.3**

- [x] 3. `filterMatches` 関数を実装する
  - [x] 3.1 `function filterMatches(matches, date)` を実装する
    - `date` が空文字の場合は `matches` をそのまま返す
    - `date` が指定された場合は `match.date === date` の試合のみ返す
    - 副作用なしの純粋関数として実装する
    - _要件: 2.2、2.3_

  - [ ]* 3.2 プロパティテスト: Property 1「日付フィルターの整合性」を記述する
    - **Property 1: 日付フィルターの整合性**
    - 有効な試合日付を入力したとき、返る配列の全要素の `date` が一致することを fast-check で検証する
    - **Validates: 要件 2.2**

  - [ ]* 3.3 プロパティテスト: Property 2「空フィルターは全件返却」を記述する
    - **Property 2: 空フィルターは全件返却**
    - `filterMatches(MATCHES, "")` の長さが `MATCHES.length` と等しいことを fast-check で検証する
    - **Validates: 要件 2.3**

- [x] 4. `renderMatches` 関数を実装する
  - [x] 4.1 `function renderMatches(matches)` を実装する
    - `Match_List` の `innerHTML` を毎回クリアしてから再描画する
    - `matches` が空の場合は `<p class="no-results" role="status" aria-live="polite">該当する試合はありません</p>` を表示する
    - 各試合を `<article class="match-card">` として生成し、`date`・`time`・`home`・`away`・`venue`・`round` を全て表示する
    - `<time datetime="{date}T{time}">` を使用してセマンティックな日時表現を提供する
    - _要件: 1.1、1.2、2.4、5.2_

  - [ ]* 4.2 プロパティテスト: Property 4「Match_Card の表示項目完全性」を記述する
    - **Property 4: Match_Card の表示項目完全性**
    - ランダムな試合データを1件渡したとき、生成 HTML に `date`・`time`・`home`・`away`・`venue`・`round` の全フィールド値が含まれることを fast-check で検証する
    - **Validates: 要件 1.2**

- [x] 5. チェックポイント — 全テストが通ることを確認する
  - 全テストが通ることを確認し、不明点があればユーザーに確認する。

- [x] 6. Date_Filter コンポーネントとイベント処理を実装する
  - [x] 6.1 HTML に Date_Filter セクションを実装する
    - `<section class="filter" role="search" aria-label="日付絞り込み">` を配置する
    - `<input type="date" id="date-filter" min="2026-06-11" max="2026-07-19">` を配置する
    - `<button id="clear-btn" type="button" aria-label="フィルターをクリア">クリア</button>` を配置する
    - _要件: 2.1、2.5、4.3、5.1_

  - [x] 6.2 イベントリスナーを実装する
    - `date-filter` の `change` イベントで `filterMatches` を呼び出し `renderMatches` に渡す
    - `clear-btn` の `click` イベントで `input.value = ""` にリセットし全件再表示する
    - ページロード時に `renderMatches(MATCHES)` を呼び出し初期表示する
    - _要件: 2.2、2.3、2.5_

- [x] 7. CSSスタイルとレスポンシブレイアウトを実装する
  - [x] 7.1 基本スタイルと Match_Card のスタイルを実装する
    - `<style>` タグ内にインライン CSS を記述する
    - Match_Card のレイアウト・タイポグラフィ・余白を定義する
    - Date_Filter のスタイルを実装する
    - _要件: 3.3_

  - [x] 7.2 レスポンシブレイアウトを実装する
    - `@media (min-width: 768px)` でマルチカラムレイアウト（CSS Grid / Flexbox）を適用する
    - 768px 未満ではシングルカラムレイアウトとなるようにデフォルトスタイルを設定する
    - _要件: 3.1、3.2_

- [x] 8. アクセシビリティ対応の最終確認と調整を行う
  - [x] 8.1 セマンティック HTML とARIA属性を確認・補完する
    - 各 `<article class="match-card">` に `aria-label="{home} 対 {away}、{date}"` が設定されていることを確認する
    - `<p class="no-results" role="status" aria-live="polite">` の実装を確認する
    - `<title>` 要素が「2026 FIFA ワールドカップ 試合日程」を含むことを確認する
    - _要件: 5.1、5.2、5.3_

- [x] 9. 最終チェックポイント — 全テストが通ることを確認する
  - 全テストが通ることを確認し、不明点があればユーザーに確認する。

---

## Notes

- `*` 付きのタスクはオプションであり、MVP を優先する場合はスキップ可能
- プロパティベーステストは `test/` ディレクトリに Node.js + fast-check を使って実装する
- 各タスクは対応する要件番号を明記し、トレーサビリティを確保する
- チェックポイントはインクリメンタルな検証のマイルストーンとして機能する

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1"] },
    { "id": 1, "tasks": ["3.1", "4.1"] },
    { "id": 2, "tasks": ["2.2", "3.2", "3.3", "4.2", "6.1"] },
    { "id": 3, "tasks": ["6.2", "7.1"] },
    { "id": 4, "tasks": ["7.2"] },
    { "id": 5, "tasks": ["8.1"] }
  ]
}
```
