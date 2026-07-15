# 🔒 Vertex AI 計費風暴與 AI Agent 成本熔斷防禦復盤報告 (Vertex AI Billing Storm Post-Mortem)

🌐 [繁體中文](README.md) | [English](README_EN.md) | [日本語](README_JA.md)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Active-success?style=flat-square)](https://etrnya.github.io/Vertex-AI-Billing-Storm-PostMortem/)
[![System](https://img.shields.io/badge/Agent%20OS-v1.5.0-blue?style=flat-square)](https://github.com/etrnya/model-hub-agent)
[![Category](https://img.shields.io/badge/Incident-PostMortem-red?style=flat-square)]()

本專案為 **2026-07-14 至 2026-07-15** 期間，本地 AI Agent 系統（`model-hub-agent`）在進行考古題大批次解題與詳解生成時，所遭遇的 **GCP Vertex AI 雲端帳單抵用額度異常消耗事件（合計約 NT$ 2,951.35 元）** 的完整事故復盤報告。

本專案旨在深度解構 **「AI Agent 多模型自動級聯降級（Cascade）調度」** 在遭遇 **「本地快取失效」** 與 **「網絡超時」** 時，如何在背景無感重試中產生**「計費黑天鵝風暴」**，並提出針對性的 Agent 成本防禦與安全熔斷（Circuit Breaker）防禦架構。

---

## 📂 專案目錄結構

*   [`index.html`](index.html)：GitHub Pages 精裝版復盤網頁，採用 Cyber-Dark 玻璃擬態風格，包含完整的事件時間線、RCA 根因魚骨圖、以及計費 SKU 的深度視覺化解析。
*   [`incident_post_mortem_and_prevention.md`](incident_post_mortem_and_prevention.md)：技術事後復盤報告，詳細解構四個技術斷點。
*   [`incident_billing_details.md`](incident_billing_details.md)：GCP 雲端計費與本地日誌 Token/Cost 統計的計費偏差分析。
*   [`pic/`](pic/)：保存事件發生時的真實 GCP 帳單截圖與調用 API 紀錄。
    -   [`帳單.pdf`](pic/帳單.pdf)：真實的 GCP 扣費帳單歷史文件。

---

## 📊 一、 事故概要與消費爆表數據

### 1. 財務損耗細項
*   **帳單產生區域**：`Region us-central1` (美國中部第一機房)
*   **總累計費用**：**NT$ 2,951.35 元** (一次性扣光 Google Cloud 專案內所有抵用券額度)
*   **最高扣款 SKU**：`Gemini 2.5 Pro Thinking Text Output - Predictions` (合計扣除 **NT$ 1,329.63 元**)
    *   *註：此項費用來自 Gemini 2.5 Pro 在進行深度邏輯推理（Thinking）以及生成最終回答時，所產生的高額 Output Tokens 計費。*

### 2. 雲端實體 API 呼叫次數 (GCP API Metrics)
*   `google.cloud.aiplatform.v1.PredictionService.GenerateContent` (Gemini 生成內容方法)：**5,454 次**
*   `google.cloud.aiplatform.v1.PredictionService.Predict` (Text-Embedding 向量轉換方法)：**5,857 次**

---

## 🔍 二、 核心根因分析 (RCA)

本次計費黑天鵝事件並非外部惡意攻擊或 API 金鑰外洩，而是由於以下三個技術斷點產生的**「共振效應」**所導致：

```
【本地 Qdrant 快取離線】➔ 【Python 60秒逾時早退】➔ 【未存檔重複請求】➔ 【自動級聯降級至 20倍單價的 Pro 模型】
```

1.  **Qdrant 語意向量快取失效 (Cache Offline)**：
    本地 Docker 運行的 Qdrant 資料庫未啟動，導致系統無法讀寫歷史成功結果。每一次發送的請求都被迫穿透到雲端 API，失去了 `0 Token` 比對的保護。
2.  **客戶端 60 秒「早退」阻斷 Local 快取寫入**：
    Python 腳本超時設為 60 秒，但 Vertex AI 彙整詳解需 80~90 秒。Python 客戶端在 60 秒整早退報錯，導致產生的詳解未能存入快取 JSON 中；但後台 API 其實仍在運算並扣款。
3.  **大批次重試與高單價 Pro 模型級聯 (Cascade to Pro)**：
    由於無快取紀錄，重啟腳本時系統將相同的數萬字 Prompt 重複發送給 API。當 Flash 管道擁堵或因 AI Studio Prepayment 耗盡發生 429 錯誤時，級聯調度將流量轉移至備用管道 `gemini-2.5-pro`。Pro 模型的費率是 Flash 的 **20 倍**，且包含 Thinking 推理費率，最終在幾千次的背景請求中引發了費用爆表。

---

## 🛠️ 三、 本地 Agent 安全防禦加固

為防止類似事件再次發生，我們在 [`model-hub-agent`](https://github.com/etrnya/model-hub-agent) 系統中實施了以下安全重構：

1.  **大批次任務禁用 Pro 模型級聯**：
    在執行非代碼重構的重複性批量任務時，API Payload 必須限縮 `tier` 屬性為 `base` 或 `low`，從源頭鎖死高單價 API 被級聯喚醒的可能。
2.  **安全熔斷指標持久化 (Circuit Breaker Persistence)**：
    將累計消費金額從記憶體移出，持久化寫入本地磁碟（`session_cost_limit.json`），防範因 Node.js 服務重啟導致 Session 費用計算歸零而使熔斷器失效的問題。
3.  **快取服務離線保護 (Offline Fail-Safe)**：
    在啟動批次任務前，腳本必須先驗證向量快取資料庫的活性。若檢測到離線，立即拋出錯誤並終止任務，不允許在「無快取」狀態下裸奔大批次雲端請求。

---

## 📢 版權與致謝

本報告所有分析數據及日誌皆來自真實的 Agent OS 運作環境。若需引用或學習防範雲端 API 計費黑天鵝的架構設計，歡迎 Fork 本專案並給予 Star 支援。
