# FinTech Fraud & AML Graph Sentinel

Leakage-free temporal AML & payment fraud detection engine combining **2-hop entity-device graph features (`NetworkX`)**, **gradient-boosted decision trees (`LightGBM`)**, **Isotonic probability calibration**, and **investigator-ready `SHAP TreeExplainer` risk triage** — served via a containerized **FastAPI + Docker** microservice.

> **Project Scope:** Independent Applied ML / FinTech Risk prototype evaluated on a chronological 25,000-transaction synthetic payment & mule-ring stream with zero future data leakage.

---

## Verified 25,000-Tx Temporal Ablation Results (Unseen Future Test Set)

Evaluated chronologically on an unseen future test window (strict 65% Train / 15% Val / 20% Future Test split; graph artifacts strictly fit on past edges):

| Model | PR-AUC | ROC-AUC | Recall@1%FPR | Precision@100 | Brier Score | P95 Latency (ms/tx) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Rule Baseline (Velocity + Amount) | 0.4838 | 0.9129 | 50.0% | 51.0% | 0.0807 | 0.000 |
| 2. LightGBM (Tabular Only) | 0.6061 | 0.9172 | 62.7% | 65.0% | 0.0109 | 1.997 |
| **3. LightGBM + 2-Hop Graph (Calibrated)** | **0.7868** | **0.9346** | **88.2%** | **88.0%** | **0.0049** | **2.917** |

### Key Engineering Insights

1. **Graph Signal Lift (+29.8% PR-AUC):** Adding 2-hop graph features (`device_shared_accounts`, `sender_degree`, `sender_2hop_neighbors`, `sender_pagerank`, `component_size`) boosted PR-AUC from `0.6061` to **`0.7868`** and Precision @ Top-100 queue from `65.0%` to **`88.0%`**.
2. **FinTech False Positive Constraint (Recall @ 1% FPR):** Under an industry-standard 1% false positive alarm budget, the 2-hop graph model captured **88.2% of all fraud events** (vs. 62.7% tabular-only and 50.0% rule baseline).
3. **Low-Latency Inference:** Feature extraction, scoring, and SHAP triage complete at **2.92 ms/tx P95 latency**, well within sub-50ms payment authorization windows.

---

## AML Investigator Case Brief (Sample Unseen Alert)

```text
=== AML INVESTIGATOR CASE BRIEF (UNSEEN TEST TRANSACTION) ===
Transaction ID : TX-20003 | Timestamp: 2026-01-26 11:12:15
Amount         : 5,513.02 SAR | True Label: FRAUD (Confirmed)
Calibrated Prob: 78.7% | Tier: CRITICAL - HOLD & ESCALATE SAR

Top Risk Drivers (SHAP TreeExplainer):
  - sender_2hop_neighbors    =  10.0000 | SHAP +9.6278 (INCREASES RISK)
  - component_size           =  11.0000 | SHAP +1.3964 (INCREASES RISK)
  - sender_pagerank          =   0.0002 | SHAP +1.0724 (INCREASES RISK)
  - amount_vs_sender_avg     =   1.6840 | SHAP -1.0448 (reduces risk)
  - log_amount               =   8.6150 | SHAP +0.7083 (INCREASES RISK)
  - receiver_pagerank        =   0.0002 | SHAP -0.4529 (reduces risk)
```

---

## Repository Structure

```text
├── 03_fintech_fraud_graph_sentinel.ipynb   # 25,000-tx temporal split & ablation notebook
├── main.py                                 # FastAPI REST scoring service (/health, /score)
├── requirements.txt                        # Pinned dependencies
├── Dockerfile                              # Containerized deployment setup
└── README.md                               # Architecture, benchmark methodology & findings
```

---

## Quickstart

### 1. Run Evaluation Notebook
Open `03_fintech_fraud_graph_sentinel.ipynb` in **Google Colab** or Jupyter and run all cells.

### 2. Run FastAPI Scoring API Locally
```bash
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
# Interactive Swagger UI: http://localhost:8000/docs
```

### 3. Run via Docker
```bash
docker build -t fintech-fraud-sentinel .
docker run -p 8000:8000 fintech-fraud-sentinel
```

### Sample API Request
```bash
curl -X POST http://localhost:8000/score \
  -H "Content-Type: application/json" \
  -d '{
    "amount_sar": 5513.02,
    "tx_velocity_1h": 5,
    "new_device_flag": 1,
    "hour_of_day": 11,
    "device_shared_accounts": 2,
    "sender_degree": 4,
    "sender_2hop_neighbors": 10,
    "component_size": 11
  }'
```

---

## Tech Stack

`Python` · `LightGBM` · `NetworkX` · `SHAP` · `Scikit-Learn` · `FastAPI` · `Docker` · `Pydantic`

---

## Author

**Uzma Akthar** — Full Stack (RAG & Agentic) AI/ML Engineer  
- GitHub: [github.com/Uzmaakhter110](https://github.com/Uzmaakhter110)  
- LinkedIn: [linkedin.com/in/uzma-akhtar-4666b35a](https://www.linkedin.com/in/uzma-akhtar-4666b35a)  
- Email: `aiinfo365@gmail.com`
