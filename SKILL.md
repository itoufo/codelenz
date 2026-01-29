---
name: project-review
description: プロジェクトの包括的レビューを5軸で実施し、HTMLレポートを生成します。アーキテクチャ、セキュリティ、パフォーマンス、コード品質、テスト・可観測性の観点でソースコードを分析し、reviews/ ディレクトリに自己完結型HTMLレポートを出力します。引数なしで全軸レビュー、軸名指定で個別レビューも可能です。
---

# プロジェクトレビュー

ソースコードを5つの観点（軸）で体系的にレビューし、HTMLレポートを生成する。

## 使い方

```
/project-review              # 全5軸をレビュー
/project-review architecture  # 特定の軸のみ
/project-review security
/project-review performance
/project-review quality
/project-review testing
```

---

## 実行ワークフロー

以下のステップを順番に実行すること。

### Step 1: 準備

1. プロジェクトルートで `mkdir -p reviews` を実行
2. 基盤ファイルを読み込んでプロジェクトの全体像を把握する:
   - `package.json` -- 依存関係とスクリプト
   - `tsconfig.json` -- TypeScript設定
   - データベーススキーマファイル（`prisma/schema.prisma` 等）
   - フレームワーク設定（`next.config.js`, `nuxt.config.ts` 等）
   - `.gitignore`

### Step 2: ソースファイル列挙

Glob で `src/**/*.ts` と `src/**/*.tsx`（または該当する拡張子）を取得し、ディレクトリ別にグルーピングする。

### Step 3: 軸ごとのレビュー実行

引数が指定されていればその軸のみ、指定なしなら以下の5軸すべてを順に実行する:

1. **architecture** -- アーキテクチャレビュー
2. **security** -- セキュリティレビュー
3. **performance** -- パフォーマンスレビュー
4. **quality** -- コード品質レビュー
5. **testing** -- テスト・可観測性レビュー

各軸について:
1. 後述の「レビュー基準」に沿って対象ファイルを読み込み、分析する
   - **読み込んだファイルを記録する**: ファイルパス、概算トークン数、ファイルの役割を記録しておく
   - 概算トークン数は読み込んだ行数×4で算出する（1行≒4トークン）
2. 検出事項をリストアップする（フォーマットは後述）
3. グレード（A-F）を決定する
4. サマリー（日本語、3-5文）を作成する
5. 改善ロードマップ（優先順3-5項目）を作成する
6. `~/.claude/skills/project-review/templates/axis-report.html` を Read で読み込み、プレースホルダを置換して `reviews/{軸名}.html` として Write で出力する
   - `{TOTAL_FILES_REVIEWED}`, `{TOTAL_INPUT_TOKENS}`, `{FILE_LIST_ROWS}` にはその軸でレビューしたファイルの情報を埋める

### Step 4: ダッシュボード生成

全軸のレビュー完了後、`~/.claude/skills/project-review/templates/dashboard.html` を Read で読み込み、プレースホルダを置換して `reviews/index.html` を生成する:
- 各軸のグレードとサマリーを集約
- 総合グレードを算出（A=4, B=3, C=2, D=1, F=0 の平均→四捨五入で逆変換）
- 全軸横断の優先改善事項 Top 5（Critical/High の検出事項から選出）
- `{TOTAL_FILES_REVIEWED}`, `{TOTAL_INPUT_TOKENS}`, `{FILE_LIST_ROWS}` には全軸で読み込んだファイルの合計（重複除去済み）を埋める

### Step 5: 結果報告

ユーザーに以下を表示:
```
| 軸               | グレード | 検出事項数 |
|------------------|---------|-----------|
| アーキテクチャ    | B       | 12        |
| セキュリティ      | C       | 8         |
| ...              | ...     | ...       |
| 総合              | B       | --        |

レポート出力先: reviews/
```

---

## レビュー基準

### 軸1: アーキテクチャ（architecture）

**対象ファイル**: `src/app/`, `src/lib/`, `src/components/`, `src/hooks/`, `src/store/`, `src/types/`, データベーススキーマ, 設定ファイル, `server/`

**チェック項目**:
- コンポーネント構造: 適切な分解がされているか、ファイルサイズは妥当か、単一責任か
- 依存管理: 冗長/不要な依存がないか、devDependencies の分離
- 関心の分離: ビジネスロジックが lib/ に集約されているか、API route は薄いコントローラか
- API設計: RESTful 規約の遵守、レスポンス形式の一貫性、適切なHTTPステータスコード
- データフロー: 状態管理の設計、Props drilling の有無、Server/Client Component の境界
- データベース設計: 正規化、インデックス、リレーション設計
- ディレクトリ構成: フレームワーク規約の遵守、論理的なグルーピング
- エラーバウンダリとローディング状態

**グレード基準**:
- A: クリーンな分離、一貫したパターン、整理された構成
- B: 軽微な不整合はあるが基本的に健全
- C: 分離や構成に懸念あり
- D: 構造的な問題が顕著
- F: 深刻なアーキテクチャ上の問題

---

### 軸2: セキュリティ（security）

**対象ファイル**: 全APIルート, ミドルウェア, 認証関連, バリデーション定義, Webhook ハンドラ

**チェック項目**:
- 認証: 全保護ルートで認証チェックが行われているか、未保護エンドポイントの有無
- 認可: リソースアクセス時のオーナーシップ検証（例: `userId` による絞り込み）
- 入力バリデーション: Zod 等のスキーマが一貫して使用されているか、全ユーザー入力がDB操作前に検証されているか
- シークレット管理: ハードコードされた秘密情報がないか、`.env` が `.gitignore` に含まれているか
- OWASP Top 10:
  - インジェクション: SQL/NoSQL インジェクションの可能性
  - XSS: `dangerouslySetInnerHTML` の使用、ユーザー入力の直接レンダリング
  - CSRF: フレームワークの保護機構
  - アクセス制御の不備: オーナーシップチェックなしの直接オブジェクト参照
  - セキュリティ設定ミス: ヘッダー、CORS、エラー情報の露出
- API保護: レート制限、リクエストサイズ制限、Webhook 署名検証
- 機密データ露出: スタックトレースのクライアント露出、トークン管理

**グレード基準**:
- A: 全OWASPカテゴリに対応、一貫した認証/認可
- B: 軽微なギャップはあるが致命的な脆弱性なし
- C: バリデーションや認証チェックの欠落あり
- D: 既知の脆弱性パターンが存在
- F: 致命的なセキュリティ上の欠陥

---

### 軸3: パフォーマンス（performance）

**対象ファイル**: 全APIルート, DB クエリ全般, コンポーネント, フレームワーク設定, hooks, package.json

**チェック項目**:
- クエリ最適化: N+1クエリ、不必要なフィールド取得、ページネーション未実装
- キャッシュ: フレームワークのキャッシュ機構活用、静的生成の機会、再検証戦略
- バンドルサイズ: クライアント側への大型依存の包含、動的インポートの活用
- レンダリング: Server/Client Component の適切な使い分け、不要な再レンダリング
- メモリリーク: WebSocket/イベントリスナーのクリーンアップ、useEffect のクリーンアップ関数
- データベース: インデックスカバレッジ、コネクションプーリング
- APIレスポンスサイズ: データの過剰取得、ページネーションの欠如
- アセット最適化: 画像最適化コンポーネントの使用

**グレード基準**:
- A: 最適化されたクエリ、適切なキャッシュ、最小バンドル
- B: 概ね良好、軽微な最適化の余地あり
- C: 複数の最適化機会あり
- D: 顕著なパフォーマンスボトルネック
- F: 深刻なパフォーマンス問題

---

### 軸4: コード品質（quality）

**対象ファイル**: `src/` 配下の全 `.ts`, `.tsx` ファイル, `tsconfig.json`

**チェック項目**:
- TypeScript活用: strict モード、`any` の使用状況、型定義の充実度、ジェネリクスの活用
- エラーハンドリング: 一貫した try/catch パターン、エラー型の定義、ユーザー向けvs内部エラーの区別
- 命名規則: ファイル命名（PascalCase コンポーネント、camelCase ユーティリティ）、変数/関数名の明確さ
- DRY原則: APIルート間のコード重複、共有ユーティリティの抽出
- SOLID原則: 単一責任、インターフェース分離
- 保守性: 関数の長さ（50行超？）、ネストの深さ、認知的複雑度
- インポート整理: パスエイリアスの一貫した使用、循環依存の有無
- Lint/フォーマット: 設定の存在と一貫性

**グレード基準**:
- A: クリーンで型安全、一貫した規約
- B: 良好だが軽微な不整合あり
- C: 機能はするが品質面に課題
- D: 品質面の懸念が顕著
- F: 全体的に品質が低い

---

### 軸5: テスト・可観測性（testing）

**対象ファイル**: テストファイル（`*.test.ts`, `*.spec.ts`, `__tests__/`）, ロギングパターン, エラートラッキング設定, package.json のテスト依存

**チェック項目**:
- テストカバレッジ: テストファイルの存在、ユニット/統合/E2Eテスト、テストフレームワーク設定
- テスト品質: エッジケースのカバー、モック戦略、テスト分離
- ロギング: 構造化ログ、ログレベル、機密データの非出力、一貫したパターン
- モニタリング: ヘルスチェックエンドポイント、パフォーマンスメトリクス、APM統合
- エラートラッキング: Sentry等の導入、React Error Boundary、未処理エラーのハンドリング
- デバッグ支援: ソースマップ、開発ツール
- 可観測性: リクエストトレーシング、相関ID、監査ログ

**グレード基準**:
- A: 包括的なテスト、構造化ログ、モニタリング完備
- B: 良好なテストカバレッジとモニタリング
- C: テストは一部存在、基本的なロギング
- D: テストまたは可観測性が最小限
- F: テストなし、構造化ログなし

---

## 検出事項のフォーマット

各検出事項は以下の情報を含めること:

| フィールド | 説明 | 例 |
|-----------|------|-----|
| カテゴリ | チェック項目のカテゴリ | 認証、クエリ最適化、型安全性 等 |
| ファイル | 該当ファイルのパス（行番号付き） | `src/app/api/meetings/route.ts:45` |
| 重要度 | Critical / High / Medium / Low | High |
| 説明 | 問題の具体的な説明（日本語） | 認証チェックが欠落している |
| 推奨対応 | 改善のための具体的な提案（日本語） | `getServerSession()` による認証チェックを追加する |

---

## HTMLテンプレート

テンプレートファイルは外部HTMLファイルとして管理されている。レポート生成時に Read で読み込み、`{PLACEHOLDER}` 部分をレビュー結果で置換して出力する。

### 個別レポート用テンプレート（architecture.html, security.html 等）

**テンプレートファイル**: `~/.claude/skills/project-review/templates/axis-report.html`

レビュー実行時、このファイルを Read で読み込み、プレースホルダを置換して `reviews/{軸名}.html` に Write で出力する。

**プレースホルダ一覧**:
- `{AXIS_NAME_JA}` -- 軸の日本語名
- `{PROJECT_NAME}` -- プロジェクト名
- `{DATE}` -- レビュー日
- `{GRADE}` -- A/B/C/D/F
- `{GRADE_LABEL}` -- A=優秀, B=良好, C=要改善, D=要注意, F=危険
- `{SUMMARY_TEXT}` -- サマリー文（3-5文）
- `{CRITICAL_COUNT}`, `{HIGH_COUNT}`, `{MEDIUM_COUNT}`, `{LOW_COUNT}` -- 各重要度の件数
- `{CRITICAL_PCT}`, `{HIGH_PCT}`, `{MEDIUM_PCT}`, `{LOW_PCT}` -- 各重要度の比率（%）
- `{TOTAL_FINDINGS}` -- 検出事項の合計数
- `{FINDING_CARDS}` -- 検出事項カードのHTML（下記形式）
- `{ROADMAP_ITEMS}` -- ロードマップ項目のHTML（下記形式）
- `{TOTAL_FILES_REVIEWED}` -- レビュー対象ファイル数
- `{TOTAL_INPUT_TOKENS}` -- 入力トークン数（概算）
- `{FILE_LIST_ROWS}` -- ファイル一覧テーブル行のHTML（下記形式）
- `{TIMESTAMP}` -- ISO 8601 形式のタイムスタンプ

**検出事項カードの形式**:
```html
<div class="finding-card finding-card-{level}">
  <div class="finding-header">
    <span class="severity severity-{level}">LEVEL</span>
    <span class="finding-category">カテゴリ名</span>
    <span class="file-path">src/path/to/file.ts:行番号</span>
  </div>
  <div class="finding-body">
    <p class="finding-desc">問題の説明</p>
    <p class="finding-recommend">推奨される対応</p>
  </div>
</div>
```

**ロードマップ項目の形式**:
```html
<div class="roadmap-item">
  <div class="roadmap-number">1</div>
  <div class="roadmap-content">
    <strong>タイトル</strong>
    <p>詳細な説明</p>
  </div>
</div>
```

**ファイル一覧行の形式**:
```html
<tr>
  <td class="rf-path">src/path/to/file.ts</td>
  <td class="rf-desc">ファイルの役割・内容の説明</td>
</tr>
```

### ダッシュボード用テンプレート（index.html）

**テンプレートファイル**: `~/.claude/skills/project-review/templates/dashboard.html`

全軸レビュー完了後、このファイルを Read で読み込み、プレースホルダを置換して `reviews/index.html` に Write で出力する。

**プレースホルダ一覧**:
- `{PROJECT_NAME}` -- プロジェクト名
- `{DATE}` -- レビュー日
- `{OVERALL_GRADE}` -- 総合グレード A/B/C/D/F
- `{OVERALL_GRADE_LABEL}` -- A=優秀, B=良好, C=要改善, D=要注意, F=危険
- `{OVERALL_SUMMARY}` -- 総合サマリー文
- `{AXIS_CARDS}` -- 軸カードのHTML（下記形式）
- `{PRIORITY_ITEMS}` -- 優先改善事項のHTML（下記形式）
- `{TOTAL_FILES_REVIEWED}` -- レビュー対象ファイル数
- `{TOTAL_INPUT_TOKENS}` -- 入力トークン数（概算）
- `{FILE_LIST_ROWS}` -- ファイル一覧テーブル行のHTML（下記形式）
- `{TIMESTAMP}` -- ISO 8601 形式のタイムスタンプ

**軸カードの形式**:
```html
<a href="{axis}.html" class="axis-card">
  <div class="card-accent card-accent-{GRADE}"></div>
  <div class="card-body">
    <div class="card-header">
      <div class="card-badge grade-{GRADE}">{GRADE}</div>
      <h3>{AXIS_NAME_JA}</h3>
    </div>
    <p class="card-summary">{ONE_LINE_SUMMARY}</p>
    <div class="card-dist">
      <div class="card-dist-critical" style="width:{CRITICAL_PCT}%"></div>
      <div class="card-dist-high" style="width:{HIGH_PCT}%"></div>
      <div class="card-dist-medium" style="width:{MEDIUM_PCT}%"></div>
      <div class="card-dist-low" style="width:{LOW_PCT}%"></div>
    </div>
    <div class="card-stats">
      <span class="card-stat card-stat-critical">Critical: N</span>
      <span class="card-stat card-stat-high">High: N</span>
      <span class="card-stat card-stat-medium">Medium: N</span>
      <span class="card-stat card-stat-low">Low: N</span>
    </div>
  </div>
</a>
```

**優先改善事項の形式**:
```html
<div class="priority-item">
  <div class="priority-number">1</div>
  <div class="priority-content">
    <strong>タイトル</strong>
    <p>説明</p>
  </div>
  <div class="priority-meta">軸名 | ファイル</div>
</div>
```

**ファイル一覧行の形式**:
```html
<tr>
  <td class="fl-path">src/path/to/file.ts</td>
  <td class="fl-desc">ファイルの役割・内容の説明</td>
</tr>
```

---

## 軸名の対応表

| 引数名 | 日本語名 | ファイル名 |
|--------|---------|-----------|
| architecture | アーキテクチャレビュー | architecture.html |
| security | セキュリティレビュー | security.html |
| performance | パフォーマンスレビュー | performance.html |
| quality | コード品質レビュー | quality.html |
| testing | テスト・可観測性レビュー | testing.html |

## 注意事項

- HTML は自己完結型とする。外部CSS/JSへの参照は一切含めない
- 検出事項にはファイルパスと行番号を必ず含める（`src/path/file.ts:42` 形式）
- 全テキストは日本語で記述する
- グレードは客観的に、厳しめに評価する（甘い評価は改善につながらない）
- テンプレートの `{PLACEHOLDER}` はコメントごと置換し、最終HTMLにプレースホルダやコメントを残さない
