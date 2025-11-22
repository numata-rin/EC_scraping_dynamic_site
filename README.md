# 動的ECサイトクローラー

`dynamic_site`は、検索ページ＋商品一覧＋商品詳細で構成される**動的ECサイト向けの汎用クローラー**です。

単発スクリプトではなく、

- 法務・倫理・コンプライアンスを考慮
- Job設定ファイルで挙動切り替え
- EC向けの標準データモデルにデータを正規化
- 長期運用・案件受注・技術力養成

などの機能・目的がある **「プロダクトとしてのクローラ」** を目指しています。

---

## 特徴

- **Jobベースの設計**  
  →YAML/JSONで「どのサイト」「どんな条件」「どこまで」クロールするかを定義
- **EC向けデータモデルに正規化**  
  →'title', 'price', 'url', 'availability', 'shop_name', 'image_url', 'timestamp' などを共通スキーマに統一
- **動的サイトに対応できる**  
  →シンプルな無限スクロールやJSレンダリングにも対応（過負荷にならない範囲で）
- **品質保証と壊れ検知**  
  →パーサ用フィクスチャテスト、ヘルスチェック（件数・null率・価格分布）を備える
- **監視・運用を前提にした設計**  
  →Jobレポート、Runbook、ログ構造を最初から設計
- **クライアント向けエクストラ**  
  →Data Dictionary / Quality Report / How to Use など、納品物としての付加価値も設計

---

## ディレクトリ構成（概要）

````text
dynamic_site/
├── README.md
├── pyproject.toml
├── .env.example
├── docs/                 # 設計・ポリシー・運用ドキュメント
├── src/
│   └── dynamic_site/     # ライブラリ本体
├── jobs/                 # Job設定ファイル（YAML/JSON）
├── tests/                # テストコード・フィクスチャ
├── data/
│   ├── raw/              # 生HTML・APIレスポンス
│   ├── processed/        # 正規化済みデータ
│   └── deliverables/     # クライアントに渡す成果物
├── logs/                 # 実行ログ・Jobレポート
├── experiments/          # 性能・コスト計測用
└── scripts/              # 補助スクリプト
````
詳しくは 「[docs/00_overview.md](docs/00_overview.md)」 を参照してください。