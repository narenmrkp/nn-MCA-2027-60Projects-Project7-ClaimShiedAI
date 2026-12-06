<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=180&amp;section=header&amp;text=ClaimShield%20AI&amp;fontSize=52&amp;fontColor=ffffff&amp;desc=Project%2007%20%2F%2060&amp;descAlignY=75" alt="ClaimShield AI — Project 07" width="100%" />

# 🛡️ ClaimShield AI
### Insurance Fraud Investigation Intelligence
**PROJECT 07 / 60 · DATA SCIENCE & ML ENGINEERING · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-ML-3776AB?style=for-the-badge) ![Gradio](https://img.shields.io/badge/Gradio-12_Tabs-F59E0B?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-13_Endpoints-009688?style=for-the-badge)

![Data](https://img.shields.io/badge/Synthetic_Claims-50K-7C3AED?style=for-the-badge) ![Graph](https://img.shields.io/badge/Graph_Nodes-31%2C826-2563EB?style=for-the-badge) ![Tests](https://img.shields.io/badge/API_Tests-41%2F41-16A34A?style=for-the-badge)

![Government career](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Ordnance Factories](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

![NetworkX](https://img.shields.io/badge/NetworkX-149%2C688_Edges-0891B2?style=for-the-badge) ![Parity](https://img.shields.io/badge/Reference_Parity-9%2C913_PASS-16A34A?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Government Service — Historical Professional Background**

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**

Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Pursuing**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio project. Former service is biographical; no government affiliation or endorsement is implied.

[Full HTML report](ClaimShield_Full_Report.html) · [API test evidence](evidence/api/test_results.csv)

## 🟣 Architecture

```mermaid
flowchart TD
 A[Synthetic claims] --> B[Prior-day graph features]
 B --> C[Temporal split]
 C --> D[Isolation Forest + supervised models]
 D --> E[Validation selection]
 E --> F[Gradio and FastAPI]
 F --> G[Human investigation]
```

## 🟣 Executive summary

ClaimShield AI is a synthetic motor-insurance investigation decision-support prototype. It combines chronological feature engineering, entity graph analytics, supervised risk ranking, independent anomaly analysis and capacity-constrained review queues. It is designed to assist human investigators, not deny claims or establish fraud. Unlike transaction-level banking fraud detection, it examines customer–vehicle–repair-provider relationships and repeated incident identifiers.

## 🟣 Architecture and data lineage

Synthetic claims → prior-day counts and graph features → chronological train/validation/test split → Isolation Forest anomaly feature → supervised model selection by validation average precision → validation-selected blend and threshold → Gradio and FastAPI → human review. Each day is scored before its edges are added. The final frozen graph is used only for new claims after day 729; historical reference claims retain point-in-time features. The graph is undirected, with typed customer, vehicle and provider nodes and three pairwise edges per claim.

## 🟣 Dataset and feature engineering

50,000 synthetic claims over days 0–729; 29,972 training (day <438), 10,115 validation (438–583), 9,913 test (584–729). Overall synthetic fraud prevalence 2.958%. ID pools: 15,000 customers, 18,000 vehicles, 500 providers. Six base numeric features: policy age, vehicle age, estimated repair, claim amount, report delay, amount ratio. Seven historical features: prior customer/provider/incident counts, customer/vehicle/provider degree, prior customer-provider link. Isolation Forest supplies the fourteenth supervised input. Labels are sampled from a synthetic logistic rule, not verified claims.

## 🟣 Model selection and limitations

HistGradientBoosting selected by validation AP (0.08335); Random Forest has higher test AP but is not substituted after observing test results. The selected anomaly blend weight is zero; the hybrid equals the selected supervised score. The raw anomaly feature remains an input to the supervised model. Threshold 0.07994739 selected by validation F1 over candidate quantiles. Test threshold precision 8.74%, recall 23.10%, F1 12.68%. Absolute discrimination is modest. No calibration, real-world external validation, graph-feature ablation, or measured business uplift is established.

## 🟣 Investigation decision support

Financial ranking uses risk score × claim amount, not expected recovery. At 10% capacity, 991 claims are queued, including 91 synthetic positives; precision 9.18%, recall 24.73%. Flagged exposure INR 127,941,244.95; synthetic positive exposure INR 10,463,446.42. Risk-only ranking and threshold flags are distinct policies. Repeated incident IDs and graph links are leads, not proof. Median perturbation explanations are neither causal nor additive and may break feature relationships.

## 🟣 API engineering and security

13 application endpoints; /docs and /openapi.json also tested. Latest user Colab run: 41/41 tests passed (17 functional, 18 validation, 6 authentication). HTTP 422 for invalid inputs, 401 for missing/wrong keys, 404 for missing test claim. X-API-Key protects application endpoints except health; documentation remains public. Strict claim schema, batch limit 1,000, queue capacity 1–50%. Mean 21.13 ms, P95 22.75 ms over 20 sequential in-process TestClient requests, excluding network. No concurrent load or production security audit. History is in-memory; API history is bounded to 1,000 entries.

## 🟣 Inference reproducibility

Reference parity: 9,913 test claims, max risk error 9.888e-17, max anomaly error 5.551e-17, zero review flag mismatches. PASS indicates implementation agreement, not prediction accuracy. Use only trusted joblib artifacts because deserialization can execute code. Original package versions were not captured in the reports; cross-version compatibility is not guaranteed.

## 🟣 Production roadmap

Before operational use: validate on representative adjudicated claims, audit fairness and privacy, calibrate scores, monitor drift and investigator outcomes, implement durable audit storage and access controls, rotate secrets, use TLS, rate limiting and concurrency tests, and evaluate incremental value of graph and anomaly features. Gradio sharing is a synthetic demonstration only. No real customer data should be uploaded to a public demo.

## 🟣 Author and project scope

Narendra Nandyala — Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India). MCA (Cyber Security), pursuing, SRM-IST Chennai. Independent portfolio project; former employment and education are biographical context, not institutional endorsement.

## 🟣 Independent test comparison

| Model | ROC-AUC | AP | Precision @10% | Recall @10% |
|---|---:|---:|---:|---:|
| Logistic | 0.63646 | 0.06941 | 8.27% | 22.28% |
| RandomForest | 0.66231 | 0.08236 | 10.19% | 27.45% |
| HistGradientBoosting | 0.66097 | 0.07677 | 8.78% | 23.64% |
| IsolationForest | 0.58407 | 0.04677 | 4.44% | 11.96% |
| Hybrid | 0.66097 | 0.07677 | 8.78% | 23.64% |

## 🟣 API contract

| Method | Endpoint |
|---|---|
| GET | `/health` |
| POST | `/assess` |
| POST | `/batch` |
| GET | `/duplicates/{incident_id}` |
| GET | `/network/{entity_type}/{entity_id}` |
| GET | `/provider/{provider_id}` |
| GET | `/anomalies` |
| POST | `/investigation-queue` |
| POST | `/capacity-simulation` |
| GET | `/explain/{claim_id}` |
| GET | `/metrics` |
| GET | `/models` |
| GET | `/history` |

## 🟣 Reproduction (private source required)

Public documentation package intentionally excludes source notebooks, Python scripts, serialized model and full datasets. Authorized reviewers can request private source and trusted Phase 1 ZIP. In Colab, upload the three scripts and Phase 1 ZIP into `/content`. Install dependencies and run the phases separately. Phase 1 regenerates the synthetic data; skip it if using the original trusted ZIP.

```python
!pip -q install numpy pandas scikit-learn networkx joblib matplotlib plotly gradio==6.5.1 fastapi uvicorn httpx
%cd /content
# Run separately in Colab cells:
# %run ClaimShield_Phase1.py
# %run ClaimShield_Phase2.py
# %run ClaimShield_Phase3.py
```

Phase 3 runs automated tests by default. For local Swagger, set CLAIMSHIELD_SERVE=1 and optionally CLAIMSHIELD_API_KEY before running Phase 3; server binds to 127.0.0.1:8007. Never commit keys. Colab localhost is not directly accessible from the desktop browser.

## 🟣 Evidence gallery

### 01 — Executive dashboard

![Executive dashboard](screenshots/Project-7.1.png)

### 02 — Individual claim assessment

![Individual claim assessment](screenshots/Project-7.2.png)

### 03 — Batch screening

![Batch screening](screenshots/Project-7.3.png)

### 04 — Potential duplicate claims

![Potential duplicate claims](screenshots/Project-7.4.png)

### 05 — Customer relationship network

![Customer relationship network](screenshots/Project-7.5.png)

### 06 — Repair provider analytics

![Repair provider analytics](screenshots/Project-7.6.png)

### 07 — Provider relationship network

![Provider relationship network](screenshots/Project-7.7.png)

### 08 — Anomaly detection

![Anomaly detection](screenshots/Project-7.8.png)

### 09 — Financial investigation queue

![Financial investigation queue](screenshots/Project-7.9.png)

### 10 — Capacity simulator

![Capacity simulator](screenshots/Project-7.10.png)

### 11 — Model comparison

![Model comparison](screenshots/Project-7.11.png)

### 12 — Feature sensitivity explanation

![Feature sensitivity explanation](screenshots/Project-7.12.png)

### 13 — Reference parity and report export

![Reference parity and report export](screenshots/Project-7.13.png)

## 🟣 Repository structure

```text
README.md
ClaimShield_Full_Report.html
screenshots/  # 13 original screenshots
charts/       # 4 original model charts
evidence/
  phase1/     # summary and model metrics
  phase2/     # parity and UI reports
  api/        # 46 latest Colab API reports
```