# 🔒 Vertex AI 額度消耗事件：深度分析、復盤與預防報告 (Incident Post-Mortem & Prevention Report)

* **事件名稱**：Vertex AI 雲端帳單抵用額度異常消耗事故
* **發生時間**：2026-07-14 至 2026-07-15
* **事件級別**：P0 (重大財務與架構故障)
* **報告編寫**：Antigravity Agent OS 安全與架構小組

---

## 📊 一、 事件簡述 (Incident Summary)

在 2026-07-14 至 2026-07-15 的 `iPAS_AI_exam` 專案考古題詳解批次生成過程中，使用者的 GCP Vertex AI 帳單發生了異常的流量爆發，一次性扣光了 Google Cloud 專案內綁定的所有抵用額度（約 **3,000 多元**）。

經系統復盤與日誌代碼審計，證實該費用並非正常合理的模型調用所致，而是由於**本地資料庫斷線、超時配置不當與級聯調度機制缺陷**三者產生的「共振效應」，在背景引發了高達數千萬 Tokens 的「無窮重跑收費風暴」。

---

## 🔍 二、 根因分析 (Root Cause Analysis, RCA)

本次事故由以下四個核心技術斷點鏈條接合而成，缺少任何一個環節，都不會導致如此巨大的財務損失：

### 1. 關鍵斷點一：本地 Qdrant 語意向量快取失效 (Semantic Cache Offline)
* **現象**：日誌中反覆出現 `[MemoryManager] Qdrant connection check failed: fetch failed` 警告。
* **技術分析**：Agent OS 內建的 `MemoryManager` 依賴 Docker 運行的 Qdrant 來保存已完成的 LLM 回覆。當 Qdrant 處於離線狀態時，系統的語意快取功能宣告完全停用。
* **後果**：每次呼叫時，系統無法比對歷史成功紀錄，迫使所有重複的 Objective 請求都必須穿透到雲端 API，無法享受 0 Token 的快取好處。

### 2. 關鍵斷點二：Python 客戶端「60 秒超時早退」導致 Local 快取損壞
* **現象**：Python 客戶端的 `timeout` 參數原本設為 `60.0` 秒，而後台 Server (Agent OS) 在進行多題目的考點重點彙整時通常需要 `80~90` 秒。
* **技術分析**：
  1. Python 客戶端發送請求後，在 60 秒整判定超時並拋出例外（早退）。
  2. 此時 Python 端的快取寫入邏輯被中斷，**沒有將這筆資料記錄在 `synthesis_cache.json` 中**。
  3. 然而，伺服器端（Agent OS / Vertex AI）**其實還在繼續執行**，甚至隨後成功生成了文本。但因為客戶端已經早退，該成果無法回傳給 Python 寫入快取，變成了「無效消耗」。

### 3. 關鍵斷點三：重複重啟引發的「無窮重跑收費風暴」
* **現象**：當使用者看見超時錯誤或執行中斷後，重新執行 `generate_study_guide.py`。
* **技術分析**：由於上述 `synthesis_cache.json` 未能成功寫入快取，當腳本重新啟動時，它會認為所有考點都「從未生成過」，因此**再度將相同的數十題考古題（高達數萬 characters）作為 Prompt 再次向 Vertex AI 發送**。
* **後果**：同一個考點被重複呼叫了多次，每一次都扣除高額 Token 費用，形成重複計費的惡性循環。

### 4. 關鍵斷點四：自動級聯（Cascade）至 20 倍費率的 Pro 模型
* **現象**：當 `google` (AI Studio) 金鑰因預付額耗盡返回 429，或 `vertex/gemini-2.5-flash` 響應過慢時，系統執行了級聯降級。
* **技術分析**：在 `model_registry.js` 中，高階效能層的候選模型 include `vertex/gemini-2.5-pro`。
* **後果**：Flash 模型單次呼叫可能只需不到 0.01 美元，但一旦級聯到 Pro 模型，在龐大考古題 context 的累積下，單次請求費用可能瞬間暴增 20 倍，這是造成 3000 多元抵用額在短時間內被迅速榨乾的「致命一擊」。

---

## 🛠️ 三、 系統防護防線失效分析 (Why Circuit Breaker Failed)

在 `model-hub-agent` 中本來設計有 `BudgetGuard` (預算守護) 與 `CircuitBreaker` (安全熔斷)，設定了單次 Session 最大花費 $0.50 美元。但在此事件中未能發揮作用，原因如下：

1. **記憶體變數的局限性**：
   * `tokenMonitor.totalSessionCost` 是儲存在 Node.js **記憶體中的暫存變數**。
   * 由於在多次偵錯過程中，本地的 Node.js `server.js` 服務被重啟了數次。
   * **每一次重啟，累計費用變數都會直接歸零**。這導致熔斷器根本無法累計跨越多次啟動的真實費用，防護機制完全形同虛設。
2. **單次任務預算計費偏差**：
   * 原本的計費估算只考慮了 input / output 字符長度除以 4，對 Vertex AI 發生的網絡重試、自修正循環（Self-Correction Loop）中產生的多輪 Prompt 疊加未能進行精準加總，導致預算低估。

---

## 📋 四、 預防與優化防禦方案 (Action Items)

為了徹底防範此類 API 費率黑天鵝事件再次發生，我們必須實行以下安全升級：

### 1. 強化本地熔斷器：持久化 Session Cost 警示
* **改進方案**：將累計消費金額從記憶體移出，寫入本地的實體檔案（如 `session_cost_limit.json`）。
* **機制**：即使重啟 Node.js 服務，累計費用也不會歸零。每天或每小時重置一次，一旦跨進程累積的總費用達到設定閾值（例如每天上限 $2.00 美元），立刻拒絕所有 API 請求並強制熔斷。

### 2. 精準控制級聯模型白名單 (Constraint Cascading Range)
* **改進方案**：在執行大批次、非代碼重構的重複性任務時，**強制禁止降級至 Pro 級模型**。
* **實作方式**：在 `generate_study_guide.py` 或 `pre_solve_questions.py` 的 payload 中，明確指定 `tier: "base"` 或在 `constraints` 中寫入 `disable-pro-models`，限制 `cascading_executor` 僅能在 Flash 級別或開源本地模型（如 Llama）之間進行 failover，鎖死最高單價上限。

### 3. 雙層快取安全鎖 (Two-way Cache Double Check)
* **改進方案**：如果 Qdrant 離線且本地 `synthesis_cache.json` 也讀不到，系統應**直接警告並中止大批次任務**，不允許在沒有任何快取保護的情況下，盲目進行大批次 API 請求。
* **防呆警告**：當背景任務檢測到快取資料庫 offline 時，應主動向終端拋出錯誤並中斷，要求開發者先啟動 Docker Qdrant 再進行批次呼叫。

### 4. GCP 帳單與配額主動防禦 (Vertex AI API Quota Limits)
* **改進方案**：
  1. 建議在 GCP 帳單中設定 **$5 美元 / $150 台幣 的嚴格預算警示**。
  2. 在 GCP Console 中，將 `Vertex AI API` 的**每分鐘 Token 使用限制 (TPM)** 或**每分鐘請求次數 (RPM)** 下調到一個安全的低額度，防止其瞬間產生超額大流量。
