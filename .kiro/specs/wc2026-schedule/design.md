# デザインドキュメント

## Overview

2026年FIFAワールドカップ試合日程閲覧ページは、単一のHTMLファイル（HTML/CSS/JavaScript）として実装する静的Webページである。
試合データはJavaScriptの配列としてハードコードし、ユーザーは全試合の一覧表示および日付絞り込みを行える。

### 大会概要（リサーチ結果）

- **大会期間**: 2026年6月11日（木）〜 7月19日（日）
- **参加チーム数**: 48チーム（過去最大規模）
- **試合数**: 104試合
- **開催国**: アメリカ（11都市）、カナダ（2都市）、メキシコ（3都市）の計16会場
- **フォーマット**: グループステージ12グループ（A〜L）× 4チーム → ラウンド32 → ラウンド16 → 準々決勝 → 準決勝 → 決勝
- **グループ組み合わせ**:
  - Group A: メキシコ、南アフリカ、韓国、チェコ
  - Group B: カナダ、ボスニア・ヘルツェゴビナ、カタール、スイス
  - Group C: ブラジル、モロッコ、ハイチ、スコットランド
  - Group D: アメリカ、パラグアイ、オーストラリア、トルコ
  - Group E: ドイツ、キュラソー、コートジボワール、エクアドル
  - Group F: オランダ、日本、スウェーデン、チュニジア
  - Group G: ベルギー、エジプト、イラン、ニュージーランド
  - Group H: スペイン、カーボベルデ、サウジアラビア、ウルグアイ
  - Group I: フランス、セネガル、ノルウェー、イラク
  - Group J: アルゼンチン、アルジェリア、オーストリア、ヨルダン
  - Group K: ポルトガル、DR コンゴ、ウズベキスタン、コロンビア
  - Group L: イングランド、クロアチア、ガーナ、パナマ

### 設計方針

- サーバー不要の純粋な静的ページ（file:// プロトコルで動作）
- 全ロジックをインライン JavaScript で実装（外部ライブラリ・API 不使用）
- CSS はインライン `<style>` タグで記述し、メディアクエリでレスポンシブ対応
- データは JavaScript 定数としてトップレベルに定義

---

## Architecture

### 全体構成

```
index.html（単一ファイル）
├── <head>
│   ├── <meta charset>, viewport, title
│   └── <style>（CSSインライン）
└── <body>
    ├── <header>（ページタイトル）
    ├── <main>
    │   ├── <section class="filter">（Date_Filter）
    │   └── <section class="match-list">（Match_List）
    └── <script>（JavaScriptインライン）
        ├── const MATCHES = [...]（Match_Dataの定義）
        ├── renderMatches(matches)（表示処理）
        ├── filterMatches(date)（絞り込み処理）
        └── イベントリスナー
```

### データフロー

```
ユーザー操作
    │
    ▼
Date_Filter (input[type="date"])
    │
    ▼
filterMatches(date)
    │  ├── date 未入力 → 全件返却
    │  └── date 入力   → 一致する試合を返却
    ▼
renderMatches(filteredMatches)
    │  ├── 試合あり → Match_Card を DOM に追加
    │  └── 試合なし → 「該当する試合はありません」表示
    ▼
Match_List（DOM 更新）
```

---

## Components and Interfaces

### 1. Match_Data（データ構造）

```javascript
const MATCHES = [
  {
    id: number,          // 試合識別子（1始まり）
    date: string,        // ISO 8601 形式 "YYYY-MM-DD"
    time: string,        // 現地時間 "HH:MM"（24h）
    home: string,        // ホームチーム名（日本語）
    away: string,        // アウェイチーム名（日本語）
    venue: string,       // 開催地（都市名・スタジアム名）
    round: string,       // ラウンド名（例: "グループA", "ラウンド32"）
  },
  // ... 104試合分
];
```

**設計上の判断**: `date` フィールドを `YYYY-MM-DD` 形式の文字列にすることで、`<input type="date">` の `.value` と直接比較できる。タイムゾーン変換が不要になり、file:// プロトコルでも安全に動作する。

### 2. Date_Filter コンポーネント

```html
<section class="filter" role="search" aria-label="日付絞り込み">
  <label for="date-filter">日付で絞り込む</label>
  <input
    type="date"
    id="date-filter"
    min="2026-06-11"
    max="2026-07-19"
    aria-label="試合日付を選択"
  />
  <button id="clear-btn" type="button" aria-label="フィルターをクリア">
    クリア
  </button>
</section>
```

### 3. Match_Card コンポーネント

```html
<article class="match-card" aria-label="{home} 対 {away}、{date}">
  <div class="match-round">{round}</div>
  <div class="match-teams">
    <span class="team home">{home}</span>
    <span class="match-vs">vs</span>
    <span class="team away">{away}</span>
  </div>
  <div class="match-meta">
    <time datetime="{date}T{time}">{date} {time}</time>
    <span class="match-venue">{venue}</span>
  </div>
</article>
```

**設計上の判断**: `<article>` 要素を使うことでスクリーンリーダーが各試合カードを独立したコンテンツとして認識できる。`<time>` 要素の `datetime` 属性で機械可読な日時情報を提供する。

### 4. Empty_State コンポーネント

```html
<p class="no-results" role="status" aria-live="polite">
  該当する試合はありません
</p>
```

**設計上の判断**: `aria-live="polite"` を設定することで、フィルター操作後にスクリーンリーダーがステータス変化を読み上げる。

### 5. JavaScript 関数インターフェース

```javascript
// 試合データを絞り込む純粋関数
function filterMatches(matches: Array<Match>, date: string): Array<Match>
// date が空文字 → matches をそのまま返す
// date が "YYYY-MM-DD" → matches[i].date === date の試合を返す

// DOM に試合カードを描画する
function renderMatches(matches: Array<Match>): void
// matches が空 → 「該当する試合はありません」を表示
// matches が非空 → Match_Card を Match_List に挿入（日付昇順は MATCHES 定義順で保証）
```

---

## Data Models

### Match オブジェクト

| フィールド | 型 | 説明 | 例 |
|---|---|---|---|
| `id` | number | 試合番号 | `1` |
| `date` | string | 試合日付（YYYY-MM-DD） | `"2026-06-11"` |
| `time` | string | 試合開始時刻（HH:MM、現地時間） | `"21:00"` |
| `home` | string | ホームチーム（日本語） | `"メキシコ"` |
| `away` | string | アウェイチーム（日本語） | `"南アフリカ"` |
| `venue` | string | 開催地 | `"メキシコシティ (エスタディオ・アステカ)"` |
| `round` | string | ラウンド名 | `"グループA"` |

### Filter_State

| 状態 | `<input>` の `.value` | 表示内容 |
|---|---|---|
| フィルターなし | `""` | 全試合（MATCHES 全件） |
| 日付指定あり | `"YYYY-MM-DD"` | 一致する試合のみ |
| 一致なし | `"YYYY-MM-DD"` | 「該当する試合はありません」 |

### ラウンド名の定義

| 値 | 説明 |
|---|---|
| `"グループA"` 〜 `"グループL"` | グループステージ（各グループ） |
| `"ラウンド32"` | ラウンド32（決勝トーナメント1回戦） |
| `"ラウンド16"` | ラウンド16（ベスト16） |
| `"準々決勝"` | クォーターファイナル |
| `"準決勝"` | セミファイナル |
| `"3位決定戦"` | 3位決定戦 |
| `"決勝"` | ファイナル |

---

## Correctness Properties

*プロパティとは、システムのあらゆる有効な実行において成立すべき特性または振る舞いのことであり、システムが何をすべきかについての形式的な記述である。プロパティは、人間が読める仕様と機械が検証可能な正確性保証との橋渡しとなる。*

プレワーク分析により、以下の受け入れ基準がプロパティベーステストの対象として識別された：1.2（Match_Card フィールド表示）、1.3（日付昇順）、2.2（日付フィルター整合性）、2.3（空フィルター全件返却）。その他の基準はスモーク・例ベーステストで対応する。

**重複排除の検討:** 4つのプロパティはそれぞれ異なる側面（フィルターロジック・ソート順・レンダリング品質）を検証しており、冗長性はない。全て独立したプロパティとして維持する。

### Property 1: 日付フィルターの整合性

*すべての* 有効な試合日付文字列に対して、`filterMatches(MATCHES, date)` が返す配列の各要素の `date` フィールドは、引数の `date` と等しくなければならない。

**Validates: Requirements 2.2**

### Property 2: 空フィルターは全件返却

*すべての* 試合データ配列に対して、`filterMatches(matches, "")` の戻り値の長さは元の配列の長さと等しくなければならない。

**Validates: Requirements 2.3**

### Property 3: 日付昇順の保持

*すべての* 日付入力（空文字列を含む）に対して、`filterMatches(MATCHES, date)` の結果配列において、任意の隣接する試合ペア `(matches[i], matches[i+1])` で `matches[i].date <= matches[i+1].date` が成立しなければならない。

**Validates: Requirements 1.3**

### Property 4: Match_Card の表示項目完全性

*すべての* 試合データオブジェクトに対して、そのデータを含む `renderMatches([match])` が生成する HTML 文字列は、`date`・`time`・`home`・`away`・`venue`・`round` の全フィールドの値を含まなければならない。

**Validates: Requirements 1.2**

---

## Error Handling

### 入力バリデーション

| ケース | 対処 |
|---|---|
| `<input type="date">` に対する無効な日付文字列 | ブラウザネイティブのバリデーションに委ねる。`value` は空文字になるため全件表示 |
| 範囲外の日付（`min`/`max` 外） | ブラウザが UI 上で制限する。`min="2026-06-11"` `max="2026-07-19"` を設定 |
| 試合データ配列が空 | `renderMatches([])` は「該当する試合はありません」を表示 |
| 存在しない日付（例: 2026-06-13 に試合なし） | 「該当する試合はありません」を表示 |

### DOM 操作

- `renderMatches` は毎回 `Match_List` の `innerHTML` を完全にクリアしてから再描画することで、不整合な状態を防ぐ。
- クリアボタンは `<input>` の `value` を `""` にリセットしてから `filterMatches` を呼び出す。

---

## Testing Strategy

### PBT 適用可否の評価

本フィーチャーは単一の静的 HTML ファイルで、主要ロジックは以下の2点に集中する：

1. `filterMatches(matches, date)` — 純粋関数。入力バリエーションが豊富で PBT に適している
2. `renderMatches(matches)` — DOM 操作を伴うが、生成 HTML 文字列の検証は PBT で可能

レスポンシブレイアウトや UI の見た目はスナップショットテストが適切であり PBT 対象外とする。

### ユニットテスト

ユニットテストは具体的なシナリオと境界値に集中する：

- `filterMatches("")` → 全件返却
- `filterMatches("2026-06-11")` → 該当試合のみ
- `filterMatches("2026-01-01")` → 空配列（該当なし）
- `renderMatches([])` → 「該当する試合はありません」が含まれる
- `renderMatches([match])` → `match` の全フィールドが HTML に含まれる

### プロパティベーステスト

プロパティベーステストライブラリ: [fast-check](https://github.com/dubzzz/fast-check)（JavaScript/TypeScript 用）

各プロパティテストは最低 100 イテレーション実行する。

#### Property 1 のテスト実装方針
```
// Feature: wc2026-schedule, Property 1: 日付フィルターの整合性
fc.assert(fc.property(
  fc.constantFrom(...MATCHES.map(m => m.date)),  // 実際の試合日付からランダム選択
  (date) => {
    const result = filterMatches(MATCHES, date);
    return result.every(m => m.date === date);
  }
));
```

#### Property 2 のテスト実装方針
```
// Feature: wc2026-schedule, Property 2: 空フィルターは全件返却
fc.assert(fc.property(
  fc.constant(MATCHES),
  (matches) => {
    const result = filterMatches(matches, "");
    return result.length === matches.length;
  }
));
```

#### Property 3 のテスト実装方針
```
// Feature: wc2026-schedule, Property 3: 日付昇順の保持
fc.assert(fc.property(
  fc.constantFrom(...MATCHES.map(m => m.date).concat([""])),
  (date) => {
    const result = filterMatches(MATCHES, date);
    for (let i = 0; i < result.length - 1; i++) {
      if (result[i].date > result[i + 1].date) return false;
    }
    return true;
  }
));
```

#### Property 4 のテスト実装方針
```
// Feature: wc2026-schedule, Property 4: Match_Card の表示項目完全性
fc.assert(fc.property(
  fc.constantFrom(...MATCHES),  // ランダムな試合データを選択
  (match) => {
    const html = getRenderedHTML([match]);
    return (
      html.includes(match.date) &&
      html.includes(match.time) &&
      html.includes(match.home) &&
      html.includes(match.away) &&
      html.includes(match.venue) &&
      html.includes(match.round)
    );
  }
));
```

### インテグレーションテスト

- ブラウザの `file://` プロトコルで直接開いた際の動作確認
- `<input type="date">` のキーボード操作確認
- スクリーンリーダー（NVDA / VoiceOver）による読み上げ確認

### レスポンシブテスト

- 375px（スマートフォン）: シングルカラム確認
- 768px（タブレット境界）: レイアウト切り替え確認
- 1280px（デスクトップ）: マルチカラム確認
