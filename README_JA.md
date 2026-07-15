# 🔒 Vertex AI 請求嵐と AI エージェントコスト上限保護のポストモーテム（事後分析報告書）

🌐 [繁體中文](README.md) | [English](README_EN.md) | [日本語](README_JA.md)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Active-success?style=flat-square)](https://etrnya.github.io/Vertex-AI-Billing-Storm-PostMortem/)
[![System](https://img.shields.io/badge/Agent%20OS-v1.5.0-blue?style=flat-square)](https://github.com/etrnya/model-hub-agent)
[![Category](https://img.shields.io/badge/Incident-PostMortem-red?style=flat-square)]()

このリポジトリは、**2026年7月14日から7月15日**にかけて、ローカルの AI エージェントシステム（`model-hub-agent`）が問題集のバッチ解説生成を実行した際に発生した、**GCP Vertex AI の請求額異常高騰インシデント（累計約 NT$ 2,951.35）**に関する詳細なポストモーテム報告書です。

本プロジェクトは、**「複数モデルの自動フォールバック（Cascading）ルーティング」**が、**「ローカルキャッシュのオフライン」**および**「クライアントのタイムアウト」**と重なった際、バックグラウンドでの無限再試行により、いかにして**「コストのブラックスワン」**を引き起こすかを解明し、エージェントの予算制御とサーキットブレーカー（Circuit Breaker）の防御策を提案します。

---

## 📂 ディレクトリ構成

*   [`index.html`](index.html): Cyber-Dark ガラスモーフィズムスタイルのインタラクティブWebページ。インシデントタイムライン、RCA原因分析、請求SKUの詳細なビジュアル分析を含みます（多言語切り替え対応）。
*   [`incident_post_mortem_and_prevention.md`](incident_post_mortem_and_prevention.md): 4つの障害点を分析した技術ポストモーテム報告書。
*   [`incident_billing_details.md`](incident_billing_details.md): ローカルログとクラウド請求書間の差異分析。
*   [`pic/`](pic/): GCP 請求コンソールおよび API 使用率の実際のスクリーンショット。
    -   [`帳單.pdf`](pic/帳單.pdf): 実際の GCP 請求書の履歴ファイル。

---

## 📊 1. インシデントの概要と請求明細

### 1. 請求コスト明細
*   **請求リージョン**: `Region us-central1` (米国中部アイオワ州データセンター)
*   **総累計費用**: **NT$ 2,951.35** (GCP プロジェクト内のすべての無料枠・割引クレジットを消費)
*   **最大課金 SKU**: `Gemini 2.5 Pro Thinking Text Output - Predictions` (合計課金額 **NT$ 1,329.63**)
    *   *注: この費用は、Gemini 2.5 Pro モデルが推論（Thinking）を実行し、回答を出力した際に発生した高額な Output Tokens 課金によるものです。*

### 2. クラウド側 API 呼び出し回数 (GCP API Metrics)
*   `google.cloud.aiplatform.v1.PredictionService.GenerateContent`: **5,454 回**
*   `google.cloud.aiplatform.v1.PredictionService.Predict`: **5,857 回**

---

## 🔍 2. 根本原因分析 (RCA)

この課金嵐は外部攻撃やキーの漏洩によるものではなく、以下の3つの障害による**「共振効果」**によるものです。

```
【ローカル Qdrant のオフライン】➔ 【クライアントの60秒タイムアウト】➔ 【キャッシュ未保存の再試行】➔ 【20倍単価の Pro モデルへのフォールバック】
```

1.  **Qdrant セマンティックキャッシュのオフライン**:
    ローカル Docker の Qdrant データベースが未起動であったため、すべてのセマンティックキャッシュが機能せず、すべてのリクエストが直接クラウド API に送信されました（0トークン一致による保護の喪失）。
2.  **クライアント側 60秒「タイムアウト」による早期終了**:
    Python スクリプトのタイムアウト値が 60 秒に設定されていましたが、Server 側の処理には 80〜90 秒を要しました。クライアントが途中で強制終了したためキャッシュに保存されず、一方でクラウド API はバックグラウンドで課金を継続しました。スクリプト再起動時に同じ大容量 Context が重複して送信されました。
3.  **Pro モデルへの自動Cascadingルーティング**:
    Google AI Studio 側が制限に達して 429 エラーを返した際、システムは処理を継続するために自動的に高額な `vertex/gemini-2.5-pro` へのフォールバックを実行しました。Pro モデルの単価は Flash の **20倍** であり、7時間以内に 2,865 回呼び出された結果、請求額が跳ね上がりました。

---

## 🛠️ 3. エージェントのコスト制御加固対策

再発防止のため、[`model-hub-agent`](https://github.com/etrnya/model-hub-agent) に以下の安全対策を実装しました：

1.  **バッチタスクにおける Pro モデル制限**:
    通常のバッチテキストタスクでは、API Payload 内で明示的に <code>tier</code> 属性を <code>base</code> または <code>low</code> に制限し、高額な Pro API が呼び出されるのを防止します。
2.  **サーキットブレーカーコストの永続化**:
    累積消費額を Node.js メモリからローカルの JSON ファイル（`session_cost_limit.json`）に永続化し、本機サービス再起動による累積額クリアを防ぎます。
3.  **キャッシュサーバーオフライン保護 (Offline Fail-Safe)**:
    バッチタスク起動前に、Qdrant への ping チェックを実行します。オフラインの場合はタスクを即時エラー終了し、キャッシュ未保護での API 呼び出しを防ぎます。
