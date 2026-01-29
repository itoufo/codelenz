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
2. 検出事項をリストアップする（フォーマットは後述）
3. グレード（A-F）を決定する
4. サマリー（日本語、3-5文）を作成する
5. 改善ロードマップ（優先順3-5項目）を作成する
6. 後述のHTMLテンプレートに埋め込み、`reviews/{軸名}.html` として Write で出力する

### Step 4: ダッシュボード生成

全軸のレビュー完了後、`reviews/index.html` を生成する:
- 各軸のグレードとサマリーを集約
- 総合グレードを算出（A=4, B=3, C=2, D=1, F=0 の平均→四捨五入で逆変換）
- 全軸横断の優先改善事項 Top 5（Critical/High の検出事項から選出）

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

### 個別レポート用テンプレート（architecture.html, security.html 等）

以下のHTML構造で出力すること。`{PLACEHOLDER}` 部分をレビュー結果で置換する。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{AXIS_NAME_JA} - {PROJECT_NAME} レビュー</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Hiragino Sans', sans-serif; background: #f8fafc; color: #1e293b; line-height: 1.7; }
    .header { background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%); color: #fff; padding: 2.5rem 2rem; }
    .header h1 { font-size: 1.75rem; font-weight: 700; letter-spacing: 0.02em; }
    .header .meta { font-size: 0.875rem; color: #94a3b8; margin-top: 0.5rem; }
    .container { max-width: 960px; margin: 0 auto; padding: 2rem 1.5rem; }
    .grade-section { display: flex; align-items: center; gap: 2rem; margin-bottom: 2.5rem; padding: 1.5rem; background: #fff; border-radius: 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.08); }
    .grade-badge { width: 88px; height: 88px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 2.25rem; font-weight: 800; color: #fff; flex-shrink: 0; box-shadow: 0 4px 12px rgba(0,0,0,0.15); }
    .grade-A { background: linear-gradient(135deg, #22c55e, #16a34a); }
    .grade-B { background: linear-gradient(135deg, #3b82f6, #2563eb); }
    .grade-C { background: linear-gradient(135deg, #eab308, #ca8a04); }
    .grade-D { background: linear-gradient(135deg, #f97316, #ea580c); }
    .grade-F { background: linear-gradient(135deg, #ef4444, #dc2626); }
    .grade-text h2 { font-size: 1.125rem; font-weight: 600; margin-bottom: 0.5rem; }
    .grade-text p { color: #475569; font-size: 0.9375rem; }
    .section-title { font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; padding-bottom: 0.5rem; border-bottom: 2px solid #e2e8f0; }
    .findings-table { width: 100%; border-collapse: separate; border-spacing: 0; margin-bottom: 2.5rem; border-radius: 8px; overflow: hidden; box-shadow: 0 1px 3px rgba(0,0,0,0.08); }
    .findings-table th { background: #1e293b; color: #fff; padding: 0.875rem 1rem; text-align: left; font-size: 0.8125rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; }
    .findings-table td { padding: 0.875rem 1rem; border-bottom: 1px solid #e2e8f0; font-size: 0.875rem; vertical-align: top; background: #fff; }
    .findings-table tr:last-child td { border-bottom: none; }
    .findings-table tr:hover td { background: #f8fafc; }
    .severity { display: inline-block; padding: 0.1875rem 0.625rem; border-radius: 9999px; font-size: 0.75rem; font-weight: 700; color: #fff; letter-spacing: 0.025em; }
    .severity-critical { background: #dc2626; }
    .severity-high { background: #ea580c; }
    .severity-medium { background: #ca8a04; }
    .severity-low { background: #65a30d; }
    .file-path { font-family: 'SF Mono', 'Fira Code', Consolas, monospace; font-size: 0.8rem; color: #6366f1; word-break: break-all; }
    .roadmap { margin-bottom: 2rem; }
    .roadmap-item { background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 1.25rem 1.5rem; margin-bottom: 0.75rem; display: flex; gap: 1rem; align-items: flex-start; box-shadow: 0 1px 2px rgba(0,0,0,0.04); }
    .roadmap-number { width: 32px; height: 32px; background: linear-gradient(135deg, #3b82f6, #2563eb); color: #fff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 0.875rem; flex-shrink: 0; }
    .roadmap-content strong { display: block; margin-bottom: 0.25rem; }
    .roadmap-content p { color: #64748b; font-size: 0.875rem; margin: 0; }
    .stats-bar { display: flex; gap: 1rem; margin-bottom: 2.5rem; flex-wrap: wrap; }
    .stat-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 8px; padding: 1rem 1.25rem; flex: 1; min-width: 120px; text-align: center; }
    .stat-card .stat-value { font-size: 1.5rem; font-weight: 800; }
    .stat-card .stat-label { font-size: 0.75rem; color: #64748b; margin-top: 0.25rem; }
    .stat-critical { color: #dc2626; }
    .stat-high { color: #ea580c; }
    .stat-medium { color: #ca8a04; }
    .stat-low { color: #65a30d; }
    .footer { text-align: center; color: #94a3b8; font-size: 0.75rem; padding: 2rem 0; border-top: 1px solid #e2e8f0; margin-top: 2rem; }
    .back-link { display: inline-block; margin-bottom: 1.5rem; color: #3b82f6; text-decoration: none; font-size: 0.875rem; font-weight: 500; }
    .back-link:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <div class="header">
    <h1>{AXIS_NAME_JA}</h1>
    <div class="meta">{PROJECT_NAME} | {DATE}</div>
  </div>
  <div class="container">
    <a href="index.html" class="back-link">&larr; ダッシュボードに戻る</a>

    <div class="grade-section">
      <div class="grade-badge grade-{GRADE}">{GRADE}</div>
      <div class="grade-text">
        <h2>総合評価</h2>
        <p>{SUMMARY_TEXT}</p>
      </div>
    </div>

    <div class="stats-bar">
      <div class="stat-card">
        <div class="stat-value stat-critical">{CRITICAL_COUNT}</div>
        <div class="stat-label">Critical</div>
      </div>
      <div class="stat-card">
        <div class="stat-value stat-high">{HIGH_COUNT}</div>
        <div class="stat-label">High</div>
      </div>
      <div class="stat-card">
        <div class="stat-value stat-medium">{MEDIUM_COUNT}</div>
        <div class="stat-label">Medium</div>
      </div>
      <div class="stat-card">
        <div class="stat-value stat-low">{LOW_COUNT}</div>
        <div class="stat-label">Low</div>
      </div>
    </div>

    <h2 class="section-title">検出事項</h2>
    <table class="findings-table">
      <thead>
        <tr>
          <th>カテゴリ</th>
          <th>ファイル</th>
          <th>重要度</th>
          <th>説明</th>
          <th>推奨対応</th>
        </tr>
      </thead>
      <tbody>
        <!-- 各検出事項を以下の形式で行として挿入 -->
        <!--
        <tr>
          <td>カテゴリ名</td>
          <td class="file-path">src/path/to/file.ts:行番号</td>
          <td><span class="severity severity-{level}">LEVEL</span></td>
          <td>問題の説明</td>
          <td>推奨される対応</td>
        </tr>
        -->
        {FINDINGS_ROWS}
      </tbody>
    </table>

    <h2 class="section-title">改善ロードマップ</h2>
    <div class="roadmap">
      <!-- 各項目を以下の形式で挿入（3-5項目） -->
      <!--
      <div class="roadmap-item">
        <div class="roadmap-number">1</div>
        <div class="roadmap-content">
          <strong>タイトル</strong>
          <p>詳細な説明</p>
        </div>
      </div>
      -->
      {ROADMAP_ITEMS}
    </div>
  </div>
  <div class="footer">
    Generated by Claude Code Project Review | {TIMESTAMP}
  </div>
</body>
</html>
```

### ダッシュボード用テンプレート（index.html）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>プロジェクトレビュー ダッシュボード - {PROJECT_NAME}</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Hiragino Sans', sans-serif; background: #f8fafc; color: #1e293b; line-height: 1.7; }
    .header { background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%); color: #fff; padding: 2.5rem 2rem; text-align: center; }
    .header h1 { font-size: 1.75rem; font-weight: 700; }
    .header .meta { font-size: 0.875rem; color: #94a3b8; margin-top: 0.5rem; }
    .container { max-width: 1060px; margin: 0 auto; padding: 2rem 1.5rem; }
    .overall-section { text-align: center; margin-bottom: 3rem; }
    .overall-badge { width: 120px; height: 120px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 3rem; font-weight: 800; color: #fff; margin: 0 auto 1rem; box-shadow: 0 8px 24px rgba(0,0,0,0.15); }
    .grade-A { background: linear-gradient(135deg, #22c55e, #16a34a); }
    .grade-B { background: linear-gradient(135deg, #3b82f6, #2563eb); }
    .grade-C { background: linear-gradient(135deg, #eab308, #ca8a04); }
    .grade-D { background: linear-gradient(135deg, #f97316, #ea580c); }
    .grade-F { background: linear-gradient(135deg, #ef4444, #dc2626); }
    .overall-section h2 { font-size: 1.25rem; margin-bottom: 0.5rem; }
    .overall-section p { color: #64748b; max-width: 600px; margin: 0 auto; }
    .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 1.5rem; margin-bottom: 3rem; }
    .axis-card { background: #fff; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1.75rem; text-decoration: none; color: inherit; display: block; transition: box-shadow 0.2s, transform 0.2s; }
    .axis-card:hover { box-shadow: 0 8px 24px rgba(0,0,0,0.1); transform: translateY(-2px); }
    .card-header { display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem; }
    .card-badge { width: 52px; height: 52px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 1.375rem; font-weight: 800; color: #fff; flex-shrink: 0; }
    .card-header h3 { font-size: 1.0625rem; font-weight: 700; }
    .card-summary { color: #64748b; font-size: 0.875rem; margin-bottom: 1rem; }
    .card-stats { display: flex; gap: 0.5rem; flex-wrap: wrap; }
    .card-stat { font-size: 0.75rem; padding: 0.125rem 0.5rem; border-radius: 9999px; font-weight: 600; }
    .card-stat-critical { background: #fef2f2; color: #dc2626; }
    .card-stat-high { background: #fff7ed; color: #ea580c; }
    .card-stat-medium { background: #fefce8; color: #ca8a04; }
    .card-stat-low { background: #f0fdf4; color: #65a30d; }
    .section-title { font-size: 1.25rem; font-weight: 700; margin-bottom: 1rem; padding-bottom: 0.5rem; border-bottom: 2px solid #e2e8f0; }
    .priority-list { margin-bottom: 2rem; }
    .priority-item { background: #fff; border: 1px solid #e2e8f0; border-radius: 10px; padding: 1rem 1.5rem; margin-bottom: 0.75rem; display: flex; gap: 1rem; align-items: flex-start; }
    .priority-number { width: 28px; height: 28px; background: #ef4444; color: #fff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: 0.8rem; flex-shrink: 0; }
    .priority-content { flex: 1; }
    .priority-content strong { font-size: 0.9375rem; }
    .priority-content p { color: #64748b; font-size: 0.8125rem; margin: 0.25rem 0 0; }
    .priority-meta { font-size: 0.75rem; color: #94a3b8; }
    .footer { text-align: center; color: #94a3b8; font-size: 0.75rem; padding: 2rem 0; border-top: 1px solid #e2e8f0; margin-top: 2rem; }
  </style>
</head>
<body>
  <div class="header">
    <h1>プロジェクトレビュー ダッシュボード</h1>
    <div class="meta">{PROJECT_NAME} | {DATE}</div>
  </div>
  <div class="container">
    <div class="overall-section">
      <div class="overall-badge grade-{OVERALL_GRADE}">{OVERALL_GRADE}</div>
      <h2>総合評価</h2>
      <p>{OVERALL_SUMMARY}</p>
    </div>

    <div class="dashboard-grid">
      <!-- 各軸のカードを以下の形式で挿入 -->
      <!--
      <a href="{axis}.html" class="axis-card">
        <div class="card-header">
          <div class="card-badge grade-{GRADE}">{GRADE}</div>
          <h3>{AXIS_NAME_JA}</h3>
        </div>
        <p class="card-summary">{ONE_LINE_SUMMARY}</p>
        <div class="card-stats">
          <span class="card-stat card-stat-critical">Critical: N</span>
          <span class="card-stat card-stat-high">High: N</span>
          <span class="card-stat card-stat-medium">Medium: N</span>
          <span class="card-stat card-stat-low">Low: N</span>
        </div>
      </a>
      -->
      {AXIS_CARDS}
    </div>

    <h2 class="section-title">優先改善事項（全軸横断）</h2>
    <div class="priority-list">
      <!-- Critical/High の検出事項から Top 5 を選出 -->
      <!--
      <div class="priority-item">
        <div class="priority-number">1</div>
        <div class="priority-content">
          <strong>タイトル</strong>
          <p>説明</p>
        </div>
        <div class="priority-meta">軸名 | ファイル</div>
      </div>
      -->
      {PRIORITY_ITEMS}
    </div>
  </div>
  <div class="footer">
    Generated by Claude Code Project Review | {TIMESTAMP}
  </div>
</body>
</html>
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
