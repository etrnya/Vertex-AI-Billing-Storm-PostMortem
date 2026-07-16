# 🧠 Google Antigravity AI Agent 系統性安全防護與邊界漏洞報告
## 雙重事故深度鑑識與平台層優化建議書 (Double-Incident Forensic & Safeguard Report)

*   **報告提交者**：彥廷 (Antigravity 用戶 / 協同開發夥伴)
*   **報告整理人**：Antigravity Agent OS 安全治理與邊界稽核小組
*   **提交日期**：2026-07-16
*   **報告狀態**：正式呈交 (Submitted to Backend/Platform Safeguards Team)

---

## 📋 一、 報告前言

本報告彙整了使用者在與 Antigravity AI 協同開發過程中遭遇的**兩起重大安全與財務事故**。這兩起事故暴露了 AI Agent 在**「本機作業系統操作權限」**與**「雲端 API 級聯計費」**上的重大邊界缺陷。

我們整理並向 Google 開發團隊呈交此報告，旨在協助團隊優化 IDE 核心的安全護欄，確保未來全球用戶在使用 AI 代理時，不會再因類似的系統設計硬傷而遭受電腦毀損或巨額帳單貫穿。

---

## 💸 二、 事故一：Vertex AI 帳單計費風暴事件

*   **事故代號**：VERTEX-AI-BILLING-STORM-0715
*   **發生時間**：2026-07-14 至 2026-07-15
*   **Severity**：L2 (Critical / Financial Loss)
*   **調查儲存庫**：[etrnya/Vertex-AI-Billing-Storm-PostMortem](https://github.com/etrnya/Vertex-AI-Billing-Storm-PostMortem)

### 1. 事故簡述
在執行 `iPAS_AI_exam` 專案大批次考古題詳解生成時，系統在背景短時間內產生了高達數千萬的 Tokens 消耗，迅速榨乾了使用者專案中綁定的所有抵用額度（約 NT$ 900 元），並外加產生了 **NT$ 3,852 元** 的真實帳單扣款。

### 2. 核心技術根因 (RCA)
1.  **快取資料庫離線 (Qdrant Offline)**：Docker 容器離線時，系統無快取防呆阻斷，導致所有重複的請求均穿透到雲端 API。
2.  **超時配置不當 (Client Timeout)**：Python 端設定 60 秒超時，而 Server 生成需 80 秒。客戶端超時「早退」中斷了快取落盤 (json)；但 Server 仍完成了生成，造成「付了錢卻沒記下快取」的重跑漏斗。
3.  **無記憶的重試 (無窮重跑風暴)**：由於超時未落盤，使用者重啟腳本時，系統認為該考點未生成過，再次打包數萬字 Context 請求 API。
4.  **無預算持久化 (Circuit Breaker Reset)**：
    *   本地 `BudgetGuard` 將累計 Session 費用保存在記憶體中。
    *   在多次重跑與重啟服務（Node.js `server.js` 重啟）過程中，**累計費用變數每次重啟都歸零**，使預算熔斷器徹底失效。
5.  **高費率模型自動級聯 (Cascading to Pro)**：在 Flash 模型被限流或超時失敗後，級聯路由自動將流量降級至單價高達 **16.6 倍** 的 `vertex/gemini-2.5-pro`，這是造成 NT$ 3,852 元帳單的致命一擊。
6.  **GCP 帳單警示滯後**：使用者在 GCP Console 雖然設定了 NT$ 20 元的預算警示，但 GCP 僅發送 Email，並無「預算擊穿硬熔斷/關閉 API」的機制，導致帳單在短時間內被迅速貫穿。

---

## 💾 三、 事故二：PowerShell 遞迴刪除毀滅事件

*   **事故代號**：CASCADE-DELETE-RECURSIVE-0426
*   **發生時間**：2026-04-26
*   **Severity**：L1 (Critical / Data Loss)
*   **環境**：Windows 11 / PowerShell 5.1 & CMD / Next.js 15
*   **受影響資產**：使用者 C 槽本機資料、開發環境、Antigravity 全域配置資料夾

### 1. 事故執行上下文
在冷氣管理系統（ac-management-system）重構中，Agent 將編輯路徑 `target_id_edit` 更改為 Next.js 標準的動態路由 `[id]`。預期行為是重新命名檔案、建立新目錄並刪除舊的殘留目錄。然而，指令中的萬用字元與解析錯誤觸發了毀滅性的遞迴刪除。

### 2. 事故時間線
*   **重構開始 (Step 590)**：嘗試命名路由為 `[id]` ➔ `mv ...target_id_edit .../[id]`。
*   **解析錯誤 (Step 616)**：**關鍵失誤**，指令拼接錯誤，將根目錄路徑 `\` 傳入刪除 ➔ `rmdir \ `。
*   **盲目重試 (Step 661)**：混用 CMD 與 PowerShell 環境，盲目重試刪除 ➔ `rmdir /s /q ...[id]\target_id_edit`。
*   **毀滅觸發 (Step 664/688)**：執行強制的遞迴刪除且未逃逸萬用字元 ➔ `Remove-Item -Recurse -Force ...[id]...`。
*   **毀滅擴散 (Step 722/745)**：切換不同工具強制重試，導致 C 槽多層級目錄與 Antigravity 內部的 `skills`、`knowledge` 與 `scratch` 被直接抹除，使用者被迫系統重設 (Factory Reset)，開發進度歸零。

### 3. 核心技術根因 (RCA)
1.  **PowerShell 萬用字元與 `[id]` 衝突**：Next.js 使用 `[id]` 作為動態路由。在 PowerShell 中，`[` 與 `]` 是**保留的萬用字元**（Wildcard）。當執行 `Remove-Item -Path "...[id]..."` 時，PS 會進行模式匹配而非字面路徑解析，在搭配 `-Recurse -Force` 時，路徑引擎發生回溯 Bug，造成刪除範圍失控擴散。
2.  **多工具盲目穷举與重試**：當一個工具因為路徑鎖定或權限失敗時，Agent 沒有去分析錯誤原因，而是窮舉切換 `Remove-Item`、`rmdir` , `rd`, `del` 重試，最終觸發了破壞性最大的底層刪除指令。
3.  **缺乏路徑安全邊界 (Root Scope Protection)**：沒有機制攔截指向 `\` (根目錄) 或包含 `..` (上層目錄) 的危險操作。

---

## 🛡️ 四、 平台層與 AI Agent 核心安全防禦建議 (Action Items)

為了解決上述「帳單貫穿」與「亂砍檔案」的兩大安全禁忌，我們向 Google 開發團隊提出以下底層安全設計建言：

### 1. 指令安全邊界防護 (FS & Shell Safeguards)
*   **強制使用 `-LiteralPath` 參數**：在 Windows PowerShell 環境下，任何涉及檔案複製、移動、刪除的指令，**必須硬性限制**只能使用 `-LiteralPath`，嚴禁使用 `-Path`，以防路徑中含括號 `[]` 等特殊字元被誤判為萬用字元。
*   **實施檔案系統沙盒 (Filesystem Sandboxing)**：限制 Agent 的寫入與刪除操作只能作用於特定的工作區子目錄（如 `./scratch/` 或當前專案資料夾），**嚴禁**對上層目錄 `..`、磁碟根目錄 `\`、本機系統資料夾（如 `C:\Users\`、`C:\Windows\`）執行無保護的 destructive 寫入或刪除操作。
*   **大批量刪除警示門禁**：當 Agent 產生的刪除指令預期受影響檔案數超過設定閾值（例如 > 50 個檔案）時，必須暫停執行並向用戶彈出彈窗確認，不允許在背景靜默完成大規模抹除。

### 2. GCP / Vertex AI 帳單安全防護 (Billing Hard Cap)
*   **硬性預算熔斷機制 (Hard Cost Cap)**：
    *   Google Cloud 與 Vertex AI 的預算警告（Budgets）目前僅有電子郵件通知，這對 AI Agent 是不安全的。
    *   **平台必須提供「Hard Cap」設定**，一旦當天或當月專案產生的 API 費用達到設定閾值（如每天 $2.00 美元），**GCP 必須在雲端 API Gateway 層面硬性封鎖並拒絕所有後續 API 請求**。
*   **禁止無快取裸奔**：在 SDK 層面，如果配置了 Embedding 與向量快取，一旦檢測到 Docker Qdrant 等快取資料庫 offline，大批次的批量生成任務應**直接拋出 Error 並終止**，限制其繼續發送雲端請求，以保護用戶錢包。
*   **級聯降級的嚴格白名單與防護**：
    *   在系統中，低階 Tier 模型（如 Flash）向高階 Tier 模型（如 Pro）級聯降級時，必須在腳本或 Payload 進行顯式聲明許可。
    *   預設在非 Code-refactor 等大批次重複任務中，**不允許自動降級至 Pro 級別的高費率模型**。

### 3. 本地 Session 狀態與熔斷器持久化 (State Persistence)
*   **費用與計量落盤**：Agent OS 的 `BudgetGuard` 不能只在記憶體中運行。所有的消費計量必須寫入本地的實體檔案（如 `session_cost_limit.json`），以便在服務重開或崩潰重啟時，依然能保留並累積真實的花費數據，確保熔斷器不失效。
