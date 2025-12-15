



# 00_overview.md — プロダクト全体の構成概要

## 1. プロダクト概要

`dynamic_site` は、ECサイト（検索ページ型）向けの **汎用スクレイピング基盤** である。

単なるスクリプトではなく、

- 法務・倫理・運用リスクを考慮し、
- Job設定で柔軟に動作を切り替え、
- EC向けデータモデルに正規化されたデータを出力し、
- 長期運用と案件受注を想定した

**「プロダクトとしてのクローラ」** を目指す。

主な目的は:

- クラウドワークス等で **5,000〜10,000円クラスの案件を安定して受注できること**
- 長期インターン等で **実務レベルの技術力・設計力を示すポートフォリオ** にすること


## 2. レイヤー構造（プロダクトを構成する 8 フェーズ）

このプロダクトは、以下の 8 つのレイヤー（フェーズ）で構成される。

1. **Policy Layer**  
   ① 法務・倫理・クライアント合意に関する土台

2. **Architecture Layer**  
   ② プログラムのアーキテクチャ（Fetcher / Parser / Job / DataModel / CLI）

3. **Security Layer**  
   ③ セキュリティの内部ルール化（Rate Limit / allowed domains / APIポリシー）

4. **Quality Layer**  
   ④ 駆動するプログラムとしての品質保証（テスト体系・壊れ検知）

5. **Ops Layer**  
   ⑤ プログラムの保守・運用性（監視・運用・Runbook）

6. **Delivery Layer**  
   ⑥ 外部に見せるパッケージ化（見栄え・クライアント用出力）

7. **Deliverables QA Layer**  
   ⑦ 納品物の品質保証（納品前のチェック）

8. **Performance Layer**  
   ⑧ 実験・計測（プロダクトの性能・コストに関するレポート）


## 3. docs/ 以下の文書構成

```text
docs/
  00_overview.md              # ← このファイル（全体構成の概要）
  10_scope.md                 # サービスとしてのスコープ定義
  11_policy_legal.md          # 法務・倫理・クライアント合意（Policy Layer）
  20_architecture.md          # 技術アーキテクチャ（Architecture Layer）
  21_data_model.md            # EC向けデータモデル仕様
  22_job_spec.md              # Job設定（YAML/JSON）の仕様
  23_capabilities.md          # Crawlerで「できること」の定義

  30_security_compliance.md   # セキュリティ・コンプラの詳細（Security Layer）

  40_quality_testing.md       # テスト体系・品質保証の方針
  41_failure_detection.md     # 壊れたことにすぐ気づく仕組み（Health Check）

  50_ops_monitoring.md        # 監視・運用設計（Ops Layer）
  51_runbook_failure.md       # 障害対応Runbook

  60_client_extras.md         # クライアント向けエクストラ設計（Delivery Layer）
  
  70_deliverables_qa.md       # 納品物のQAチェックリスト（Deliverables QA Layer）

  80_performance_report.md    # 性能・コスト実験レポート（Performance Layer）
