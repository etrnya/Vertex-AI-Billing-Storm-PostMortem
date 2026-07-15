# 🔒 Vertex AI Billing Storm & AI Agent Budget Guard Post-Mortem

🌐 [繁體中文](README.md) | [English](README_EN.md) | [日本語](README_JA.md)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Active-success?style=flat-square)](https://etrnya.github.io/Vertex-AI-Billing-Storm-PostMortem/)
[![System](https://img.shields.io/badge/Agent%20OS-v1.5.0-blue?style=flat-square)](https://github.com/etrnya/model-hub-agent)
[![Category](https://img.shields.io/badge/Incident-PostMortem-red?style=flat-square)]()

This repository contains the comprehensive post-mortem report of a GCP Vertex AI billing incident (totaling **NT$ 2,951.35**) that occurred between **2026-07-14 and 2026-07-15**. The incident was triggered by a local AI Agent system (`model-hub-agent`) performing large-batch question-solving and explanation generation tasks.

The goal of this project is to deeply dissect how **"AI Agent multi-model cascading failover (routing) dispatching"** coupled with **"local cache failure"** and **"network timeout"** can lead to a **billing black swan storm** through silent background retries, and to propose defensive architectures for Agent budget limits and safety circuit breakers.

---

## 📂 Directory Structure

*   [`index.html`](index.html): The interactive post-mortem webpage featuring Cyber-Dark glassmorphism styling, showing the event timeline, RCA fishbone logic, and detailed billing SKU analysis (supports i18n language toggle).
*   [`incident_post_mortem_and_prevention.md`](incident_post_mortem_and_prevention.md): Technical root cause analysis detailing the four failure points.
*   [`incident_billing_details.md`](incident_billing_details.md): Explanation of discrepancies between local logs and cloud bills.
*   [`pic/`](pic/): Folder storing real screenshots of the GCP billing console and API metrics.
    -   [`帳單.pdf`](pic/帳單.pdf): Original GCP bill historical record.

---

## 📊 1. Incident Summary & Bill Breakdown

### 1. Financial Cost Details
*   **Billing Region**: `Region us-central1` (Iowa, USA)
*   **Total Cost**: **NT$ 2,951.35** (completely depleting all prepayment credits in the GCP project)
*   **Highest Billing SKU**: `Gemini 2.5 Pro Thinking Text Output - Predictions` (costing **NT$ 1,329.63**)
    *   *Note: This charge stems from the Gemini 2.5 Pro model running reasoning chains (Thinking) and generating final text output.*

### 2. Cloud API Metrics (GCP Console Records)
*   `google.cloud.aiplatform.v1.PredictionService.GenerateContent`: **5,454 calls**
*   `google.cloud.aiplatform.v1.PredictionService.Predict`: **5,857 calls**

---

## 🔍 2. Root Cause Analysis (RCA)

This billing storm was not caused by external attacks or key leakage, but rather by the **resonance** of three technical failure points:

```
[Local Qdrant Offline] ➔ [Python Client 60s Timeout] ➔ [Uncached Retries] ➔ [Cascading Failover to 20x Price Pro Model]
```

1.  **Qdrant Semantic Cache Offline**:
    The local Docker Qdrant database was offline, disabling semantic caching. Every single request was forced to query the cloud API, losing 0-token match protection.
2.  **60s Client Timeout Causing "Early Exit" & Unsaved Cache**:
    The Python script timeout was set to 60s, while Vertex AI compilation required 80–90s. The client exited early, preventing the results from saving to the local JSON cache. However, the server-side API continued running and charging.
3.  **Cascading Failover to Gemini 2.5 Pro**:
    Due to missing cache logs, restarting the script re-sent the identical 30,000-token prompt. When the Flash model encountered 429 errors from exhausted prepayment credits on Google AI Studio, the cascade engine automatically routed requests to `vertex/gemini-2.5-pro` (20x more expensive), running 2,865 attempts in a loop.

---

## 🛠️ 3. AI Agent Cost Defenses & Mitigation

The following architectural safeguards have been implemented in [`model-hub-agent`](https://github.com/etrnya/model-hub-agent):

1.  **Limit Cascading Tier on Batch Tasks**:
    For routine, repetitive text tasks, the payload explicitly restricts the `tier` parameter to `base` or `low`, preventing failover to expensive Pro models.
2.  **Persist Session Cost to Disk**:
    Accumulated costs are written to a local JSON file (`session_cost_limit.json`) instead of in-memory variables. This ensures the Circuit Breaker limit is maintained even if the Node.js service is restarted.
3.  **Vector Cache Connection Check**:
    The system verifies the health of the Qdrant server before launching batch tasks. If the cache is offline, the execution halts immediately to prevent unprotected API billing loops.
