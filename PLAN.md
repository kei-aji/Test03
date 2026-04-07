# 需要予測Webアプリケーション 開発計画書

作成日: 2026年4月  
対象要件: REQUIREMENTS.md  
想定合計時間: 約2〜3時間

---

## 開発方針

- フロントエンド（React + TailwindCSS）とバックエンド（FastAPI + Python）を並行実装
- 各ステップで動作確認できる単位に分割
- サンプルデータはフロントエンド・バックエンド双方に埋め込み
- Phase 1完了でデモ可能な状態を目指す

---

## 開発ステップ一覧

| Step | 内容 | 目安時間 |
|------|------|---------|
| 1 | プロジェクト構成・HTMLの骨格作成 | 15分 |
| 2 | CSSの基本スタイル実装 | 20分 |
| 3 | サンプルデータ生成・管理モジュール実装 | 25分 |
| 4 | バックエンドAPI（FastAPI）セットアップ | 25分 |
| 5 | 予測モデル実装（移動平均・指数平滑化・ARIMA） | 30分 |
| 6 | フロントエンド：グラフ表示・精度指標表示 | 25分 |
| 7 | エクスポート機能（CSV/Excel/PNG）実装 | 20分 |
| 8 | 最終調整・Docker化・テスト | 20分 |

---

## Step 1: プロジェクト構成・HTMLの骨格作成

**目安時間**: 15分

### 作成・修正するファイル

```
/
├── frontend/
│   ├── public/
│   │   └── index.html          # HTMLエントリーポイント
│   ├── src/
│   │   ├── index.tsx            # Reactエントリーポイント
│   │   ├── App.tsx              # ルートコンポーネント（タブ構成）
│   │   └── components/
│   │       ├── Header.tsx       # ヘッダーナビゲーション
│   │       ├── DataPanel.tsx    # サンプルデータ選択パネル（骨格）
│   │       ├── SettingsPanel.tsx# パラメータ設定パネル（骨格）
│   │       └── ResultPanel.tsx  # 結果表示エリア（骨格）
│   ├── package.json
│   └── tsconfig.json
└── backend/
    ├── main.py                  # FastAPIエントリーポイント（骨格）
    └── requirements.txt
```

### 完了条件

- [ ] `npm start` でReactアプリが起動し、ブラウザで空のレイアウトが確認できる
- [ ] ヘッダー・サイドパネル・メインエリアの3カラム構成が表示される
- [ ] 「データ選択」「設定」「結果」の3タブが存在する

### Gitコミットメッセージ例

```
feat: initialize project structure with React + FastAPI skeleton

- Set up frontend with React 18, TypeScript, TailwindCSS
- Create basic 3-panel layout (data/settings/result)
- Add FastAPI backend entry point
```

### テスト項目

- `npm start` でエラーなく起動する
- `python main.py` でFastAPIサーバーが起動する
- ブラウザで `http://localhost:3000` にアクセスできる

---

## Step 2: CSSの基本スタイル実装

**目安時間**: 20分

### 作成・修正するファイル

```
frontend/
├── src/
│   ├── index.css                # TailwindCSSディレクティブ + グローバルスタイル
│   ├── App.tsx                  # レイアウト・タブ切り替えスタイル適用
│   └── components/
│       ├── Header.tsx           # ヘッダーデザイン（Blue #4472C4）
│       ├── DataPanel.tsx        # パネルカード・ドロップダウンスタイル
│       ├── SettingsPanel.tsx    # フォーム要素スタイル
│       └── ResultPanel.tsx      # 結果エリアプレースホルダー
├── tailwind.config.js           # カスタムカラー設定
└── postcss.config.js
```

### 完了条件

- [ ] Blue (#4472C4) をプライマリカラーとしたヘッダーが表示される
- [ ] 背景色 #F5F5F5、カード白背景のレイアウトが完成している
- [ ] フォント（System font stack）が適用されている
- [ ] PC・タブレット・モバイルの3ブレークポイントでレイアウトが崩れない

### Gitコミットメッセージ例

```
style: implement base UI layout with TailwindCSS

- Apply primary color (#4472C4) and background (#F5F5F5)
- Add responsive 3-column layout for PC/tablet/mobile
- Style form elements, cards, and navigation tabs
```

### テスト項目

- Chrome/Firefox/Safariで表示が崩れないこと
- ブラウザ幅を320px〜1920pxで変化させてレイアウトが保たれること
- TailwindCSSのビルドエラーがないこと

---

## Step 3: サンプルデータ生成・管理モジュール実装

**目安時間**: 25分

### 作成・修正するファイル

```
frontend/
└── src/
    └── data/
        ├── samples.ts           # 4種サンプルデータ定義（TypeScript配列）
        └── types.ts             # DataSet, DataPoint等の型定義

backend/
└── data/
    ├── __init__.py
    ├── samples.py               # 4種サンプルデータ（Python/DataFrame）
    └── generate_samples.py      # サンプルデータ生成スクリプト（numpy/pandas）
```

### サンプルデータセット

| ID | 名称 | 期間 | 周期 | データ点数 |
|----|------|------|------|----------|
| `product_a` | 商品A（消費財） | 2022/1〜2024/3 | 日次 | ~820点 |
| `product_b` | 商品B（食品） | 2023/1〜2024/3 | 週次 | ~65点 |
| `product_c` | 商品C（電子機器） | 2021/1〜2024/3 | 月次 | 39点 |
| `retail_sales` | 小売売上（百万円） | 2020/1〜2024/3 | 月次 | 51点 |

### 完了条件

- [ ] 4種すべてのサンプルデータが定義されている
- [ ] フロントエンドでドロップダウンからデータを選択できる
- [ ] 選択後にデータプレビュー（先頭・末尾5行）がテーブル表示される
- [ ] 統計情報（件数・最小・最大・平均）が表示される
- [ ] バックエンドの `GET /api/datasets` がデータ一覧を返す

### Gitコミットメッセージ例

```
feat: add 4 built-in sample datasets with preview and stats

- Define product_a/b/c and retail_sales datasets (frontend + backend)
- Implement dataset selection dropdown with data preview table
- Show basic statistics (min/max/mean/count) on selection
```

### テスト項目

- 各データセットを選択してプレビューが正しく表示されること
- 統計値がデータと整合していること
- `GET /api/datasets` が正常なJSONを返すこと（curl で確認）

---

## Step 4: バックエンドAPI（FastAPI）セットアップ

**目安時間**: 25分

### 作成・修正するファイル

```
backend/
├── main.py                      # FastAPIアプリ、CORSミドルウェア、ルーター登録
├── routers/
│   ├── __init__.py
│   ├── datasets.py              # GET /api/datasets, GET /api/datasets/{id}
│   └── forecast.py              # POST /api/forecast（骨格・バリデーションのみ）
├── schemas/
│   ├── __init__.py
│   ├── dataset.py               # DatasetResponse, DataPointスキーマ
│   └── forecast.py              # ForecastRequest, ForecastResponseスキーマ
├── tests/
│   └── test_datasets.py         # データセットAPIのユニットテスト
└── requirements.txt             # fastapi, uvicorn, pandas, numpy 等
```

### 完了条件

- [ ] `uvicorn main:app --reload` でサーバーが起動する
- [ ] `GET /api/datasets` がデータセット一覧を返す
- [ ] `GET /api/datasets/{id}` が指定データセットの詳細を返す
- [ ] `/docs` でSwagger UIが表示される
- [ ] フロントエンドからのAPIリクエストがCORSエラーなく通る

### Gitコミットメッセージ例

```
feat: set up FastAPI backend with dataset endpoints

- Configure CORS, routers, and Pydantic schemas
- Implement GET /api/datasets and GET /api/datasets/{id}
- Add Swagger UI auto-documentation at /docs
```

### テスト項目

- `pytest tests/test_datasets.py` がパスすること
- Swagger UIで全エンドポイントの動作確認ができること
- フロントエンドからデータ取得リクエストが成功すること

---

## Step 5: 予測モデル実装（移動平均・指数平滑化・ARIMA）

**目安時間**: 30分

### 作成・修正するファイル

```
backend/
├── models/
│   ├── __init__.py
│   ├── base.py                  # 予測モデルの基底クラス
│   ├── moving_average.py        # 単純移動平均モデル
│   ├── exponential_smoothing.py # 指数平滑化モデル（statsmodels）
│   ├── arima.py                 # ARIMAモデル（statsmodels）
│   └── model_factory.py         # モデル選択ファクトリ・フォールバック処理
├── routers/
│   └── forecast.py              # POST /api/forecast 実装（進行状況SSE対応）
└── tests/
    └── test_forecast.py         # 予測APIのユニットテスト

frontend/
└── src/
    └── components/
        └── SettingsPanel.tsx    # モデル選択・パラメータUI実装
```

### 完了条件

- [ ] `POST /api/forecast` が予測結果（日付・予測値・信頼区間）を返す
- [ ] 移動平均・指数平滑化・ARIMAの3モデルが選択できる
- [ ] モデル学習失敗時に移動平均へ自動フォールバックする
- [ ] 予測期間（次30日・次3ヶ月・カスタム）が指定できる
- [ ] 信頼区間（90%・95%・99%）が選択できる
- [ ] MAPE・RMSE・R²値が計算されてレスポンスに含まれる

### Gitコミットメッセージ例

```
feat: implement forecast models (MA, ES, ARIMA) with confidence intervals

- Add moving average, exponential smoothing, ARIMA models
- Calculate MAPE, RMSE, R² accuracy metrics
- Implement model fallback on training failure
- Support 90/95/99% confidence intervals
```

### テスト項目

- 各モデルで予測結果が正常に返ること
- 信頼区間下限 ≤ 予測値 ≤ 信頼区間上限 であること
- 精度指標（MAPE・RMSE・R²）が数値として返ること
- 存在しないモデル指定時にエラーが適切に返ること

---

## Step 6: フロントエンド グラフ表示・精度指標表示

**目安時間**: 25分

### 作成・修正するファイル

```
frontend/
└── src/
    ├── components/
    │   ├── ResultPanel.tsx      # 予測実行ボタン、スピナー、結果タブ
    │   ├── ForecastChart.tsx    # Rechartsによる時系列グラフ
    │   ├── MetricsTable.tsx     # 精度指標（MAPE/RMSE/R²）テーブル
    │   └── ProgressBar.tsx      # 予測実行中のプログレスバー
    ├── hooks/
    │   └── useForecast.ts       # 予測APIコール・状態管理カスタムフック
    └── types/
        └── forecast.ts          # 予測結果の型定義
```

### グラフ仕様

- **実績値**: 青線（#4472C4）
- **予測値**: オレンジ線（#ED7D31）
- **信頼区間**: グレー帯（塗りつぶし、透明度0.3）
- **操作**: ズーム、ドラッグ、ホバー時ツールチップ

### 完了条件

- [ ] 「予測実行」ボタン押下でスピナー・プログレスバーが表示される
- [ ] 予測完了後にグラフが表示される（実績・予測・信頼区間）
- [ ] ホバー時に日付・値がツールチップで表示される
- [ ] 精度指標テーブル（MAPE・RMSE・R²）が表示される
- [ ] 複数モデル比較時に色分けで並列表示される

### Gitコミットメッセージ例

```
feat: implement forecast chart and accuracy metrics display

- Add Recharts-based time series chart with confidence interval band
- Show MAPE, RMSE, R² in metrics table
- Add loading spinner and progress bar during forecast execution
- Support multi-model comparison with color-coded lines
```

### テスト項目

- 各サンプルデータで予測実行〜グラフ表示が完了すること
- グラフのホバーツールチップが正しい値を表示すること
- 複数モデルを同時選択して比較グラフが表示されること

---

## Step 7: エクスポート機能（CSV/Excel/PNG）実装

**目安時間**: 20分

### 作成・修正するファイル

```
backend/
├── routers/
│   └── export.py                # POST /api/export/csv, /api/export/excel
└── utils/
    └── exporter.py              # CSV生成、openpyxlによるExcel生成

frontend/
└── src/
    └── components/
        └── ExportPanel.tsx      # ダウンロードボタン群（CSV/Excel/PNG）
```

### エクスポート形式

**CSV出力カラム**:  
`日付, 実績, 予測, 信頼区間下限, 信頼区間上限, モデル, 季節性周期`

**Excel出力シート**:  
1. 概要（データセット情報・パラメータ設定）  
2. 予測結果（全データ）  
3. 精度指標（MAPE・RMSE・R²）

**PNG出力**: Recharts の `toBlob` によるクライアントサイド生成

### 完了条件

- [ ] 「CSVダウンロード」ボタンでCSVファイルがダウンロードされる
- [ ] 「Excelダウンロード」ボタンで3シートのExcelファイルがダウンロードされる
- [ ] 「グラフ保存（PNG）」ボタンでグラフ画像がダウンロードされる
- [ ] ダウンロードしたCSVの列ヘッダーと値が正しいこと

### Gitコミットメッセージ例

```
feat: add CSV, Excel, and PNG export functionality

- Implement CSV export with date/actual/forecast/confidence interval columns
- Generate multi-sheet Excel with openpyxl (summary/results/metrics)
- Add client-side PNG export from Recharts canvas
```

### テスト項目

- ダウンロードしたCSVをExcelで開いて文字化けしないこと
- Excelファイルに3シートが存在すること
- PNGファイルが実際のグラフと一致すること

---

## Step 8: 最終調整・Docker化・テスト

**目安時間**: 20分

### 作成・修正するファイル

```
/
├── docker-compose.yml           # フロント+バックエンドの統合起動設定
├── frontend/
│   └── Dockerfile               # React本番ビルド + Nginx
├── backend/
│   └── Dockerfile               # Python + Gunicorn
├── .env.example                 # 環境変数テンプレート
└── README.md                    # セットアップ手順（日本語）
```

### 調整内容

- エラーハンドリングの統一（ネットワークエラー・APIエラーのトースト通知）
- セッションタイムアウト警告（30分）の実装
- データ5000行超過時のアラート
- ツールチップ・ヘルプテキストの追加（各入力項目）
- レスポンシブデザインの最終確認

### 完了条件

- [ ] `docker-compose up` で全サービスが起動する
- [ ] `http://localhost:3000` でアプリが正常動作する
- [ ] 全ユースケース（UC-001〜003）が一通り実行できる
- [ ] Chrome・Firefox・Safariで表示崩れがない
- [ ] `pytest` でバックエンドの全テストがパスする

### Gitコミットメッセージ例

```
feat: dockerize app and complete final polish

- Add Docker Compose for one-command local startup
- Implement error handling, session timeout warning, and data limit alert
- Add tooltips and help text for all input fields
- Verify responsive design across Chrome/Firefox/Safari
```

### テスト項目（最終確認）

| # | テスト内容 | 期待結果 |
|---|-----------|---------|
| T1 | UC-001: 商品A → ARIMA → 次3ヶ月予測 | グラフ表示・CSV/Excelダウンロード成功 |
| T2 | UC-002: 商品B → 複数モデル比較 | 3モデルが色分けでグラフ表示される |
| T3 | UC-003: 信頼区間90%→99%切り替え | グラフの信頼区間幅が変化する |
| T4 | モデル学習失敗時 | 自動で移動平均にフォールバックする |
| T5 | モバイル表示（375px幅） | レイアウト崩れなし |
| T6 | `docker-compose up` | エラーなく全サービスが起動する |

---

## 技術スタック確認

| 層 | 技術 |
|----|------|
| フロントエンド | React 18 + TypeScript + TailwindCSS + Recharts |
| バックエンド | Python 3.10 + FastAPI + Pandas + Statsmodels |
| 予測モデル | 単純移動平均 / 指数平滑化 / ARIMA |
| エクスポート | Papa Parse（CSV）/ openpyxl（Excel）/ Recharts toBlob（PNG） |
| 開発環境 | Docker Compose + Node.js 18 + Python 3.10 |
| テスト | pytest（バックエンド）/ React Testing Library（フロントエンド） |

---

## リスクと対策

| リスク | 対策 |
|--------|------|
| ARIMAの学習が遅い（30秒超） | 移動平均への自動フォールバック実装 |
| Rechartsでの信頼区間描画が複雑 | `Area` コンポーネントの重ね合わせで実装 |
| Excel出力のファイルサイズ肥大 | データ点数上限（5000行）でアラート |
| フロント↔バックのCORSエラー | FastAPIのCORSMiddleware設定で対応 |

---

**更新日時**: 2026年4月
