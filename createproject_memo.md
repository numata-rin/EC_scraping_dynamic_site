・プロジェクトフォルダ構成

dynamic_site/
├── README.md                 # プロジェクトの入り口。概要・セットアップ・基本の使い方
├── pyproject.toml            # Poetry or 他のツール用。依存関係＆パッケージ設定
├── poetry.lock               # 依存のロックファイル（Poetry利用前提）
├── .gitignore
├── .env.example              # 環境変数のサンプル（APIキーなどはここに書かない）
├── .env                      # 実際の環境変数（Gitには上げない）
├── Makefile                  # よく使うコマンドのショートカット（任意）
│
├── docs/                     # 仕様・設計・ポリシーなど「プロダクトの頭脳」
│   ├── 00_overview.md        # 全体構成の説明（さっき作ったやつ）
│   ├── 10_scope.md           # サービスとしてのスコープ定義
│   ├── 11_policy_legal.md    # 法務・倫理・クライアント合意ポリシー
│   ├── 20_architecture.md    # アーキテクチャ全体図（モジュール図・データフロー）
│   ├── 21_data_model.md      # EC向けデータモデル仕様（Item / RawItem）
│   ├── 22_job_spec.md        # Job YAML/JSON の仕様
│   ├── 23_capabilities.md    # Crawlerで「できること・できないこと」の定義
│   ├── 30_security_compliance.md
│   ├── 40_quality_testing.md
│   ├── 41_failure_detection.md
│   ├── 50_ops_monitoring.md
│   ├── 51_runbook_failure.md
│   ├── 60_client_extras.md
│   ├── 70_deliverables_qa.md
│   └── 80_performance_report.md
│
├── src/                      # 実際のライブラリ本体
│   └── ecscraper/
│       ├── __init__.py
│       ├── cli.py            # `python -m ecscraper` / `ecscraper` コマンドの入口
│       │
│       ├── config/           # 設定・環境変数
│       │   ├── __init__.py
│       │   ├── settings.py   # Pydantic Settings：RateLimitやpathsなど
│       │   └── logging.py    # ログ設定（loggerのフォーマットやレベル）
│       │
│       ├── models/           # データ構造（Pydantic）
│       │   ├── __init__.py
│       │   ├── item.py       # Item / RawItem モデル
│       │   ├── job.py        # JobConfig / Target / FetchConfig など
│       │   └── report.py     # JobReportやQualityMetricsのモデル
│       │
│       ├── security/         # セキュリティまわり
│       │   ├── __init__.py
│       │   ├── domains.py    # allowed_domainsチェック
│       │   ├── rate_limiter.py
│       │   └── robots.py     # robots.txt確認ロジック（必要なら）
│       │
│       ├── fetch/            # 取得レイヤー（HTTP / Playwright）
│       │   ├── __init__.py
│       │   ├── http_client.py   # httpxベース
│       │   ├── browser.py       # Playwrightラッパー
│       │   └── fetcher.py       # JobConfigを受けてURL群を取得する高レベルAPI
│       │
│       ├── parse/            # サイト別パーサ（HTML/JSON→RawItem）
│       │   ├── __init__.py
│       │   ├── base.py       # 共通インターフェース（BaseParser）
│       │   ├── rakuten.py
│       │   ├── yahoo.py
│       │   └── adapters.py   # site名→parserクラスを解決するマップ
│       │
│       ├── transform/        # RawItem→Itemへの正規化や変換
│       │   ├── __init__.py
│       │   ├── normalizer.py # 価格/在庫/カテゴリなどの正規化
│       │   └── mapper.py     # Raw→標準スキーマへのマッピング
│       │
│       ├── pipeline/         # fetch→parse→transform→save をつなぐパイプライン
│       │   ├── __init__.py
│       │   ├── runner.py     # 1 Job を実行するメインフロー
│       │   └── scheduler.py  # 複数Jobを順番に実行（必要なら）
│       │
│       ├── save/             # 保存レイヤー
│       │   ├── __init__.py
│       │   ├── writers.py    # CSV/Parquet/JSONなど
│       │   └── storage.py    # ファイルパス生成・ディレクトリ管理
│       │
│       ├── reporting/        # レポート生成（開発者向け & クライアント向け）
│       │   ├── __init__.py
│       │   ├── job_report.py     # Job実行のサマリ（件数・エラー・HTTP分布など）
│       │   ├── quality_report.py # null率・価格分布などのレポート
│       │   ├── data_dictionary.py# カラム説明の生成
│       │   └── client_package.py # deliverables/ フォルダの構成を作る
│       │
│       └── utils/            # 汎用ユーティリティ
│           ├── __init__.py
│           ├── time.py
│           ├── text.py
│           └── paths.py      # プロジェクト内のパス解決（data/ logs/ など）
│
├── jobs/                     # Job設定(YAML/JSON)を置く場所（案件ごと/サイトごと）
│   ├── examples/
│   │   ├── rakuten_iphone.yml
│   │   └── yahoo_laptop.yml
│   └── templates/            # 汎用テンプレ（search_job.yml など）
│
├── tests/                    # テスト（品質保証レイヤー）
│   ├── conftest.py
│   ├── test_cli.py
│   ├── test_job_validation.py
│   ├── test_rakuten_parser.py
│   ├── test_yahoo_parser.py
│   ├── test_transform.py
│   ├── fixtures/
│   │   ├── rakuten/
│   │   │   ├── search_iphone15.html
│   │   │   └── item_detail_sample.html
│   │   └── yahoo/
│   │       └── ...
│   └── snapshots/
│       ├── rakuten_search_iphone15.json   # 抽出結果のスナップショット
│       └── ...
│
├── data/                     # 実データ（ローカル専用。Gitには基本上げない）
│   ├── raw/
│   │   ├── html/
│   │   │   ├── rakuten/
│   │   │   └── yahoo/
│   │   └── api/
│   ├── processed/
│   │   ├── rakuten/
│   │   └── yahoo/
│   └── deliverables/
│       ├── rakuten_iphone15/
│       │   ├── data.csv
│       │   ├── data_dictionary.md
│       │   ├── quality_report.md
│       │   └── how_to_use_data.md
│       └── ...
│
├── logs/                     # 実行ログ・Jobレポート（機械/人間の両方）
│   ├── crawler.log
│   ├── jobs/
│   │   ├── rakuten_iphone15_2025-11-21.log
│   │   └── ...
│   └── reports/
│       ├── rakuten_iphone15_2025-11-21.md  # 人間向けJobレポート
│       └── ...
│
├── experiments/              # 性能・コスト計測用のコード・ノートブック
│   ├── benchmark_throughput.ipynb
│   ├── benchmark_playwright_memory.ipynb
│   └── notes.md
│
└── scripts/                  # 開発や運用補助用スクリプト（任意）
    ├── run_all_jobs.sh
    ├── clean_old_logs.py
    └── generate_sample_data.py

ざっくり役割と相互関係
🔹 README.md
・入り口。
・「何ができるプロダクトか」「どうセットアップするか」「最初にどの docs を読めばいいか」を案内。
・docs/00_overview.md へのリンクを貼る。

🔹 docs/
・頭脳・設計書のすべて。
・00_overview.md で全体マップ → 各詳細（10_scope, 11_policy_legal, 20_architecture ...）にリンク。
・「まず設計を読む→それから src を読む」という流れにする。

🔹 src/ecscraper/
・プロダクトの本体コード。
・docsの内容（スコープ・アーキテクチャ・セキュリティ・品質）を実装に落とす場所。
・cli.py から pipeline.runner を叩いて、fetch → parse → transform → save → reporting を流すイメージ。

🔹 jobs/
・実行単位（Job）の「設定ファイル」置き場。
・クライアント案件ごとに jobs/client_xxxx/ を分けてもOK。
・src/models/job.py で型定義 → src/pipeline/runner.py が読み取り。

🔹 tests/ と data/raw/ + logs/
・tests/：品質保証。壊れたときにすぐ気付くための仕組み。
・data/raw/：取得した生HTMLやAPIレスポンス。
・logs/：Jobの実行ログ＆レポート（人間確認用Markdown込み）。

🔹 data/deliverables/
・クライアントに渡す最終成果物を「そのままここに」出す設計。

・reporting/client_package.py が自動で

CSV/Parquet
data_dictionary.md
quality_report.md
how_to_use_data.md

をまとめて置く。

Git Hub 常用コマンド
git add .
git commit -m "コメント"
git push
