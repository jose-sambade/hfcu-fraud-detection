# Project 1 Charter — HFCU Card Fraud Detection

**Repo (to be created).** `hfcu-fraud-detection`
**Charter version.** v1.0 — locked
**Charter date.** May 2026
**Course charter this project follows.** Session Zero v3
**Project status.** Selected; not yet started

---

## 1. Business scenario

Hometown Federal Credit Union's card portfolio (debit, credit, and checking-linked
cards across roughly 150,000 active members) has experienced rising fraud losses
over the last 18 months. The pattern is consistent with industry-wide trends:
card-not-present (CNP) fraud is climbing as e-commerce volume grows, and
organized fraud rings increasingly target community institutions because their
detection systems often lag those at money-center banks.

The Chief Risk Officer (CRO) and BSA/AML Officer have asked for a model that
flags transactions in real time as either *legitimate* or *suspected fraud*,
producing a risk score that the fraud-operations team can prioritize. The model
will not autonomously block transactions in v1; it will tier transactions for
human review, with auto-decline reserved for the highest-confidence band.

## 2. Stakeholders

| Role | Stake |
|---|---|
| **Chief Risk Officer** | Owns fraud loss; signs off on model deployment |
| **BSA/AML Officer** | Regulatory compliance; suspicious-activity reporting (SAR) workflow |
| **Fraud Operations Lead** | Day-to-day triage of model alerts; cares about workload and accuracy |
| **Card Services Manager** | Member experience; cares about false-positive rate (legitimate declines) |
| **CFO** | Cost of fraud losses vs. cost of operations team scaling |

## 3. Business questions to answer

1. Which transactions are most likely fraudulent at the moment of authorization?
2. How does fraud risk vary by channel, merchant category, member tenure, and geography?
3. What threshold for the risk score yields the right tradeoff between fraud caught and legitimate transactions falsely declined?
4. How would deploying this model change HFCU's expected fraud loss vs. operational cost?

## 4. Two ways to be wrong (cost asymmetry)

| Error type | What it means | Cost |
|---|---|---|
| **False negative** | Real fraud scored as legitimate, transaction approved | Direct dollar loss + reimbursement to member + reputational harm |
| **False positive** | Legitimate transaction scored as fraud, declined or held | Member friction, possible attrition, call-center load |

These costs are *not* symmetric. The model's threshold and evaluation must
reflect this — a default 0.5 cutoff and plain accuracy will both mislead.

## 5. Data plan

### 5.1 Base dataset (Kaggle)

**Credit Card Transactions Fraud Detection Dataset** by Kartik Shenoy.
Kaggle slug: `kartik2112/fraud-detection`.

| Property | Value |
|---|---|
| Train rows | ~1,852,000 |
| Test rows | ~556,000 |
| Fraud rate | ~0.5% (realistic class imbalance) |
| Time span | Synthetic but date-stamped |
| Interpretable | Yes — every column has business meaning |

Key columns (subset): `trans_date_trans_time`, `cc_num` (anonymized), `merchant`,
`category`, `amt`, `first`, `last`, `gender`, `street`, `city`, `state`, `zip`,
`lat`, `long`, `city_pop`, `job`, `dob`, `trans_num`, `unix_time`, `merch_lat`,
`merch_long`, `is_fraud`.

### 5.2 HFCU synthetic enrichments

Five fields added by an enrichment script committed to the repo. Random seeds
recorded in `DATA_INVENTORY.md`.

| Field | Type | Generation rule |
|---|---|---|
| `member_id` | string | `M-NNNNNN`, six-digit zero-padded, ~150,000 unique values, mapped from `cc_num` |
| `branch_code` | category | `BR-01`–`BR-08`; weighted distribution reflecting realistic branch volumes |
| `channel` | category | `POS_present`, `online_CNP`, `ATM`, `mobile_wallet`, `recurring`; assigned with realistic conditional probabilities given `category` |
| `account_type` | category | `debit_card` (60%), `credit_card` (30%), `checking_with_card` (10%) |
| `member_tenure_yrs` | integer | 0–30, mildly correlated with member age (derived from `dob`) |

### 5.3 What the data does NOT include (deliberately)

- **No prior-fraud features** on the member. Including these in P1 risks teaching shortcut learning and target leakage. Velocity / history features arrive in P2 when a proper feature store can manage point-in-time correctness.
- **No PII beyond what Kaggle ships.** Names and addresses in the raw data are already synthetic.

## 6. Analytics methodology

Binary supervised classification with a strong class-imbalance treatment.
Methodology is justified in detail during CRISP-DM Phase 4 (Modeling — Methodology
Framing). Headline plan:

- Baseline: logistic regression with class weights.
- Tree models: decision tree (interpretability), random forest, XGBoost.
- Imbalance handling: class weights first; SMOTE only if class weights underperform.
- Threshold tuning: cost-sensitive — tied explicitly to the false-positive vs. false-negative cost asymmetry from Section 4.
- Time-aware split: train/validation/test split must respect transaction time order; no random shuffle.

## 7. CAP Essentials domain coverage

| Phase | CAP Domain | What this project covers |
|---|---|---|
| 1. Business Understanding | I — Business Problem Framing | Fraud loss vs. member friction; cost asymmetry |
| 1. Business Understanding | II — Analytics Problem Framing | Binary classification at transaction grain; horizon = real-time |
| 2. Data Understanding | III — Data | EDA, class imbalance, time-aware split rationale |
| 3. Data Preparation | III — Data (cont.) | Feature engineering: distance-from-home, time-of-day, channel × category interactions |
| 4. Modeling | IV — Methodology Framing | Justifying classification family vs. anomaly detection or rules |
| 4. Modeling | V — Model Development | Baselines, tree models, threshold tuning, evaluation |
| 5. Evaluation | VI — Deployment (planning) | Latency budget, alert workflow, monitoring plan stub |
| 6. Deployment | VI — Deployment | AWS + Azure follow-up sessions; deploy.md + teardown.md per cloud |
| All phases | VII — Lifecycle Management | Documentation discipline, drift hooks (light touch — deeper in P2) |

## 8. OSI semantic model deliverable

Project 1 establishes the OSI authoring pattern. Two YAML files in `/semantic/`:

- `datasets.yaml` — defines the enriched fraud transactions dataset, fields, types, primary key.
- `metrics.yaml` — defines three to five business-meaningful metrics, e.g. `fraud_rate`, `avg_transaction_amount`, `transactions_per_member`, `fraud_loss_dollars`, `false_positive_rate_at_threshold`.

Conformance: OSI v1.0. Dimensions, relationships, and contexts come in later
projects per the progressive-deepening table in Session Zero v3 §4.

## 9. Repository structure (created at project start)

```
hfcu-fraud-detection/
├── README.md                          ← Stakeholder-facing executive summary
├── PROJECT_CHARTER.md                 ← This document
├── problem-framing/
│   └── business_case.md               ← CAP Domains I & II
├── data/
│   ├── data_dictionary.md             ← CAP Domain III
│   ├── raw/                           (gitignored)
│   ├── processed/                     (gitignored or DVC-tracked)
│   └── synthetic_enrichment.py        ← Adds the 5 HFCU fields
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_modeling.ipynb
├── semantic/
│   ├── README.md
│   ├── datasets.yaml
│   └── metrics.yaml
├── reports/
│   └── findings_summary.md            ← CAP Domain VI
├── models/
│   └── model_notes.md                 ← CAP Domain V
├── deployments/
│   ├── aws/
│   │   ├── deploy.md
│   │   ├── infra/
│   │   └── teardown.md                ← REQUIRED
│   └── azure/
│       ├── deploy.md
│       ├── infra/
│       └── teardown.md                ← REQUIRED
└── depth-prompts/
    └── revisit_prompts.md             ← Authored at project close
```

## 10. Tentative week-by-week schedule

Schedule assumes ~2 hrs/day, 5 days/week. Adjust as actual pace becomes clear.

| Weeks | CRISP-DM Phase | Focus | Python topics introduced |
|---|---|---|---|
| Pre-week | (Setup) | OSI primer breakout · VS Code / Git breakout · repo creation · Kaggle download | venv, pip, project structure |
| 1–2 | 1. Business Understanding | Stakeholder framing, cost asymmetry, business case writeup | Variables, types, basic syntax, markdown authoring |
| 3–5 | 2. Data Understanding | EDA, class imbalance, distributions, missingness | `pandas` basics, `matplotlib`/`seaborn`, dataframe operations |
| 6–8 | 3. Data Preparation | HFCU enrichment script, feature engineering, train/test/val split | Functions, control flow, list/dict comprehensions, scikit-learn pipelines |
| 9–11 | 4. Modeling | Baselines through XGBoost; threshold tuning | scikit-learn estimators, cross-validation, grid search basics |
| 12–13 | 5. Evaluation | Cost-aware metrics, confusion matrix interpretation, decision threshold | Plotting confusion matrices, classification reports |
| 14–15 | 6. Deployment (planning) | Deployment design doc, monitoring plan stub, OSI YAML authoring | YAML, basic CLI tools |
| 16 | Project close | Findings summary, depth-prompts file, final commit | Documentation polish |
| Post | Follow-ups (separate sessions) | AWS deploy + teardown, then Azure deploy + teardown | AWS/Azure CLIs |

Cloud follow-ups are NOT counted in the 14–16 week core. They run on a flexible
schedule after the project is otherwise closed.

## 11. Definition of done

The project is closed when all of the following are committed to the repo and
visible in `DATA_INVENTORY.md`:

- [ ] Business case (`business_case.md`)
- [ ] Data dictionary (`data_dictionary.md`)
- [ ] Synthetic enrichment script with recorded random seed
- [ ] Three notebooks (EDA, preprocessing, modeling) with narrative markdown
- [ ] OSI YAML files validated against v1.0 schema
- [ ] Findings summary (`findings_summary.md`)
- [ ] Model notes (`model_notes.md`)
- [ ] README executive summary
- [ ] Depth prompts file (`depth-prompts/revisit_prompts.md`)
- [ ] DATA_INVENTORY.md rows for the dataset, fields, OSI files, and member-ID range

Cloud deployments are *follow-up* deliverables tracked separately. The
project's core work is "done" before they begin.

## 12. Open questions deferred to coaching sessions

These are intentionally NOT answered here. They are the seeds of the Socratic
phase 1 questioning:

- What does fraud actually cost HFCU per dollar of fraudulent transaction, when you include reimbursement, ops time, and member churn?
- Is real-time scoring strictly necessary, or would a near-real-time (e.g., 60-second) decision suffice — and what does the answer change about the architecture?
- How will we measure success six months after deployment, and how does that differ from how we measure model accuracy at training time?

---

*Charter authored as part of the HFCU Analytics Portfolio coaching engagement.*
*Replaces no prior document — this is P1's founding charter.*
