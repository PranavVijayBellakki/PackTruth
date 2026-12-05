# PackTruth – Project Planning Document

**PackTruth – Hidden Inflation Detector**
*End-to-End Retail Pricing, Shrinkflation & AI-Powered Analytics Platform*

> This document was produced by inspecting the actual, working project codebase.
> Every feature, module, function name, table schema, and test result is grounded in real source files.
> Planned or not-yet-implemented items are explicitly labelled **[PLANNED]**.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Objectives](#3-objectives)
4. [Technology Stack](#4-technology-stack)
5. [Project Architecture](#5-project-architecture)
6. [Complete Project Workflow](#6-complete-project-workflow)
7. [Phase-wise Development Plan](#7-phase-wise-development-plan)
8. [Timeline and Milestones](#8-timeline-and-milestones)
9. [Analytical & ML Methods](#9-analytical--ml-methods)
10. [Database Design](#10-database-design)
11. [Dashboard Modules](#11-dashboard-modules)
12. [Testing and Verification](#12-testing-and-verification)
13. [Deployment Plan](#13-deployment-plan)
14. [Screenshot Checklist](#14-screenshot-checklist)
15. [Current Project Status](#15-current-project-status)
16. [Future Scope](#16-future-scope)
17. [Final Deliverables](#17-final-deliverables)

---

## 1. Project Overview

| Field | Detail |
|---|---|
| **Project Name** | PackTruth – Hidden Inflation Detector |
| **Domain** | Retail Pricing & Consumer Inflation Analytics |
| **Platform** | Web Application (Streamlit) & Python API |
| **Language** | Python 3.11+ (tested on Python 3.14.0) |
| **Database** | SQLite (`packtruth/data/packtruth.db`, configurable via `PACKTRUTH_DB_PATH`) |
| **Data Sources** | User-uploaded CSV, Excel (`.xlsx`/`.xls`), or JSON retail datasets (plus bundled synthetic datasets) |
| **Analytics Type** | Rule-based Unit-Price/Shrinkflation Detection + Statistical & ML Analytics (Isolation Forest, LOF, MAD Z-Score, ETS, ARIMA, SMA) |
| **Version** | v5.0.0 (Parts 1–5 Complete) |
| **Context** | IBM Miniproject – Data Analytics & AI Application |

PackTruth is a multi-part, production-hardened retail analytics platform and Streamlit dashboard designed to uncover **shrinkflation**, **hidden price increases**, and **unit-price inflation**. It ingests messy retail datasets with arbitrary column names, automatically maps columns to a standard schema, cleans and standardises quantities and prices with a full audit trail, persists raw and processed layers in SQLite without overwriting originals, computes consumer financial impact, runs anomaly detection and time-series forecasting, and exposes up to 24 interactive dashboard tabs alongside downloadable CSV reports.

---

## 2. Problem Statement

Consumers frequently experience "hidden inflation" (shrinkflation) where product package sizes are reduced while retail prices remain unchanged or increase slightly. Because unit prices and pack sizes vary across brands, stores, and time periods, raw retail datasets are difficult to compare directly without automated normalisation and period-over-period tracking.

**Key challenges addressed by this project:**
- Retail datasets arrive in heterogeneous formats (CSV, Excel, JSON) with inconsistent column names, currency symbols (`₹`, `$`, `€`), embedded units (e.g. `"500gm"`), and mixed date formats
- Comparing prices across different package sizes (e.g., `1 kg` vs `850 g` or `1 L` vs `750 ml`) requires dimension-aware unit standardisation without mixing incompatible units (weight vs volume vs count)
- Distinguishing genuine shrinkflation from overt price increases, package expansions, promotional drops, or anomalous data spikes requires configurable threshold classification
- Consumers and analysts need transparent, evidence-backed explanations, theoretical financial impact calculations, early-warning alerts, and validated price forecasts without fabricated metrics

---

## 3. Objectives

| # | Objective | Status |
|---|---|---|
| 1 | Parse CSV, Excel (`.xlsx`/`.xls`), and JSON uploads with auto-encoding and delimiter detection | ✅ Implemented |
| 2 | Automatically map arbitrary column names to a standard schema with fuzzy/keyword matching | ✅ Implemented |
| 3 | Profile dataset quality (0–100 score) and clean data with a complete transformation `AuditLog` | ✅ Implemented |
| 4 | Standardise compatible units (`kg`→`g`, `L`→`ml`, `pcs`→`count`) and compute comparable unit prices | ✅ Implemented |
| 5 | Detect period-over-period changes and classify 9 event categories including shrinkflation | ✅ Implemented |
| 6 | Persist raw, cleaned, analysed, audit, and Part 3/4 outputs in SQLite with session isolation | ✅ Implemented |
| 7 | Provide Part 3 decision intelligence: product timelines, brand/category intel, store benchmarking, consumer impact, and CSV reports | ✅ Implemented |
| 8 | Provide Part 4 AI/ML intelligence: anomaly detection, chronological ETS/ARIMA/SMA forecasting, early-warning alerts, and model evaluation | ✅ Implemented |
| 9 | Ensure security hardening (file limits, extension whitelist, SQL table whitelist, parameterised queries) | ✅ Implemented |
| 10 | Package for deployment with `Dockerfile`, `.env.example`, `DEPLOYMENT.md`, `SECURITY.md`, and comprehensive pytest suites | ✅ Implemented |

---

## 4. Technology Stack

| Component | Technology | Version Constraint | Source File |
|---|---|---|---|
| Frontend Framework | Streamlit | `>=1.32` | `requirements.txt` |
| Data Processing | Pandas | `>=2.0` | `requirements.txt` |
| Numerical Computing | NumPy | `>=1.24` | `requirements.txt` |
| Excel Support | OpenPyXL / xlrd | `>=3.1` / `>=2.0` | `requirements.txt` |
| Visualisation | Plotly Express + Graph Objects | `>=5.18` | `requirements.txt` |
| Machine Learning | scikit-learn (Isolation Forest, LOF, RobustScaler) | `>=1.3` | `requirements.txt` |
| Time-Series Forecasting | statsmodels (Holt-Winters ETS, ARIMA) | `>=0.14` | `requirements.txt` |
| Scientific Computing | SciPy | `>=1.11` | `requirements.txt` |
| Database | SQLite3 (Python built-in, WAL + FK enabled) | stdlib | `packtruth/core/storage.py` |
| Configuration | python-dotenv | `>=1.0` | `requirements.txt` |
| Testing & Coverage | pytest + pytest-cov | `>=7.0` / `>=4.0` | `requirements.txt` |
| Containerisation | Docker (`python:3.11-slim`, non-root user) | — | `Dockerfile` |

---

## 5. Project Architecture

### 5.1 Folder Structure (Actual)

```
IBM Miniproject/
│
├── Dockerfile                       ← Production image (python:3.11-slim, non-root packtruth user)
├── .dockerignore                    ← Docker build context exclusions
├── .env.example                     ← Environment variable template (PACKTRUTH_DB_PATH, flags)
├── pytest.ini                       ← Pytest discovery and default options
├── requirements.txt                 ← Python dependencies
├── README.md                        ← Comprehensive project guide (Parts 1–5)
├── CHANGELOG.md                     ← Release history (v1.0.0 → v5.0.0)
├── DEPLOYMENT.md                    ← Local, Docker, and Streamlit Cloud deployment guide
├── TESTING.md                       ← Testing guide and coverage instructions
├── SECURITY.md                      ← Security controls, limitations, and recommendations
├── test_results.md                  ← Part 2 execution report (104/104 pass, 89% coverage)
├── part3_test_results.md            ← Part 3 execution report (198/198 pass, 90% coverage)
├── part4_test_results.md            ← Part 4 execution report (290/290 pass, 89% coverage)
├── part5_test_results.md            ← Part 5 final validation report (403/404 pass, 1 skip)
├── dataset.csv                      ← Root dataset file
├── packtruth_master_analytics-v3.csv← Master synthetic dataset with ground-truth labels (7,680 rows)
├── plan.md                          ← This planning document
│
├── .streamlit/
│   └── config.toml                  ← Streamlit headless/port/XSRF/light theme configuration
│
└── packtruth/
    ├── app.py                       ← Streamlit dashboard entry point (sidebar + dynamic tabs)
    │
    ├── data/
    │   ├── packtruth.zip            ← Compressed data archive
    │   ├── packtruth_test_dataset.csv   ← Generated clean test dataset (720 rows)
    │   ├── packtruth_test_dataset.xlsx  ← Generated Excel test dataset
    │   ├── packtruth_test_dataset.json  ← Generated JSON test dataset
    │   └── packtruth_test_messy.csv     ← Messy variant (mixed columns, symbols, unit aliases)
    │
    ├── core/
    │   ├── __init__.py
    │   ├── file_parser.py           ← Part 1/2: CSV/XLSX/XLS/JSON parser, size/type guards
    │   ├── column_mapper.py         ← Part 1/2: Keyword + SequenceMatcher schema mapping
    │   ├── data_profiler.py         ← Part 1: 0–100 data quality scoring & profiling
    │   ├── data_cleaner.py          ← Part 1/2: Cleaning pipeline, unit normalisation, AuditLog
    │   ├── unit_price_engine.py     ← Part 1/2: Unit-price calculation & groupby shift change detection
    │   ├── shrinkflation_detector.py← Part 1/2: 9-category event classification (DetectionConfig)
    │   ├── analytics.py             ← Part 1: Dashboard KPIs, brand/store/category/product stats
    │   ├── storage.py               ← Part 1–5: SQLite WAL persistence, whitelist & session isolation
    │   ├── pipeline.py              ← Part 1–4: Single entry point run_pipeline() orchestrator
    │   ├── product_intelligence.py  ← Part 3: Product timelines, period comparisons, volatility
    │   ├── brand_category_analytics.py ← Part 3: Brand & category quartile inflation analytics
    │   ├── store_benchmarking.py    ← Part 3: Cross-store price benchmarking & cheapest-store finder
    │   ├── consumer_impact.py       ← Part 3: Theoretical equivalent-quantity cost calculator
    │   ├── trend_analysis.py        ← Part 3: Monthly/quarterly trends with gap detection
    │   ├── insight_engine.py        ← Part 3: Structured evidence-backed Insight generator
    │   ├── report_generator.py      ← Part 3: Downloadable CSV report builders
    │   ├── advanced_analytics.py    ← Part 3: run_part3() orchestrator
    │   ├── anomaly_detector.py      ← Part 4: MAD Z-score/IQR, Isolation Forest, Store Divergence
    │   ├── forecasting_engine.py    ← Part 4: Chronological ETS, ARIMA, SMA/Naive forecasting
    │   ├── model_evaluator.py       ← Part 4: MAE/RMSE/MAPE & benchmark confusion matrix
    │   ├── alert_engine.py          ← Part 4: Historical, anomaly, and forecast early-warning alerts
    │   ├── ai_insights.py           ← Part 4: Template-based explainable AI insights
    │   └── model_manager.py         ← Part 4: run_part4() orchestrator & store_part4_results()
    │
    └── tests/
        ├── __init__.py
        ├── generate_test_data.py    ← Synthetic retail test dataset generator (SEED=42)
        ├── test_packtruth.py        ← Parts 1 & 2 test suite (104 tests)
        ├── test_part3.py            ← Part 3 test suite (94 tests)
        ├── test_part4.py            ← Part 4 test suite (92 tests)
        └── test_part5.py            ← Part 5 integration, failure, security & deployment suite (114 tests)
```

### 5.2 Mermaid Architecture Diagram

```mermaid
graph TD
    A[User Browser] -->|HTTP :8501| B[Streamlit packtruth/app.py]
    B -->|Upload CSV/XLSX/JSON + Thresholds| C[pipeline.py: run_pipeline]
    C -->|1. Parse| D[file_parser.py: parse_file]
    D -->|2. Map| E[column_mapper.py: map_columns & apply_mapping]
    E -->|3. Profile| F[data_profiler.py: profile_dataframe]
    F -->|4. Clean| G[data_cleaner.py: clean_dataframe + AuditLog]
    G -->|5. Unit Price & Changes| H[unit_price_engine.py: calculate_unit_prices & detect_changes]
    H -->|6. Classify| I[shrinkflation_detector.py: detect_shrinkflation]
    I -->|7. Core Analytics| J[analytics.py: KPIs & Insights]
    I -->|8. Part 3| K[advanced_analytics.py: run_part3]
    I -->|9. Part 4| L[model_manager.py: run_part4]
    C -->|Persist by session_id| M[(SQLite: packtruth.db)]
    K --> N[report_generator.py: CSV Exports]
    J --> O[Dynamic Dashboard Tabs & Plotly Charts]
    K --> O
    L --> O
```

---

## 6. Complete Project Workflow

### 6.1 Data Processing Flowchart

```mermaid
flowchart LR
    A([Upload CSV / XLSX / JSON]) --> B[parse_file\n100 MB limit, ext check\nencoding & delimiter detection]
    B --> C[map_columns + apply_mapping\nKeyword + fuzzy match\n16-field standard schema]
    C --> D[profile_dataframe\n0-100 quality score\nmissingness & cardinality]
    D --> E[clean_dataframe\nStrip whitespace, deduplicate\nFix dates, prices, qty & units\nGenerate AuditLog]
    E --> F[calculate_unit_prices\nINR per 100g / 100ml / unit\nNo cross-dimension mixing]
    F --> G[detect_changes\nGroupby shift % deltas\nqty, price, unit_price]
    G --> H[detect_shrinkflation\n9 EventCategory labels]
    H --> I[Part 1 + Part 3 + Part 4\nAnalytics, ML & Alerts]
    I --> J[(SQLite packtruth.db\n13 tables, session-isolated)]
    J --> K[Interactive Dashboard\nUp to 24 Dynamic Tabs + CSV Downloads]
```

### 6.2 Session Caching & Re-execution Control

In `packtruth/app.py`, a `cache_key` is constructed from the uploaded filename and the three sidebar slider thresholds (`qty_decrease_threshold_pct`, `price_change_tolerance_pct`, `unit_price_increase_min_pct`). Uploading a new file clears stale `st.session_state` entries (`result`, `cache_key`), while adjusting thresholds re-runs `run_pipeline()` cleanly and generates a fresh 8-character UUID `session_id` persisted to SQLite.

### 6.3 Sidebar Controls & Filters

| Control | Location | Default | Effect |
|---|---|---|---|
| Dataset Uploader | Sidebar (`file_uploader`) | None | Accepts `.csv`, `.xlsx`, `.xls`, `.json` |
| Min qty decrease (%) | Sidebar slider (`0.5`–`20.0`) | `1.0%` | Minimum quantity drop to qualify as reduction |
| Price change tolerance (%) | Sidebar slider (`0.5`–`10.0`) | `2.0%` | Band within which price is considered unchanged |
| Min unit-price increase (%) | Sidebar slider (`0.5`–`20.0`) | `2.0%` | Minimum unit-price rise to flag inflation |
| Date from / Date to | Sidebar `date_input` | `None` | Filters displayed charts/tables via `_apply_date_filter()` |

---

## 7. Phase-wise Development Plan

### Phase 1 – Core Data Pipeline & Dashboard (Part 1, v1.0.0) ✅

**Scope:** Build the end-to-end ingestion, cleaning, unit-price calculation, shrinkflation classification, SQLite persistence, and initial 10-tab Streamlit UI.

**Key deliverables:**
- `file_parser.py`: Multi-format parser supporting UTF-8/BOM/Latin-1/CP1252 CSVs (comma, semicolon, tab, pipe), `.xlsx`/`.xls` workbooks, and record/split/index/columns JSON
- `column_mapper.py`: Maps arbitrary columns to `SCHEMA_FIELDS` (6 required fields: `product_name`, `brand_name`, `observation_date`, `net_quantity`, `displayed_price_inr`, `selling_price_inr`; 10 optional fields) using exact, keyword, and `SequenceMatcher` fuzzy similarity plus content inference
- `data_profiler.py`: Computes `ProfilingResult` with cardinality, date range, missingness, invalid prices/quantities, and a 0–100 `quality_score`
- `data_cleaner.py`: Non-destructive cleaning (`clean_dataframe`) producing a separate cleaned copy and structured `AuditLog` (`TransformRecord`)
- `unit_price_engine.py`: Normalises `kg`→`g` (×1000), `l`/`litre`→`ml` (×1000), `pcs`/`nos`→`count` and computes `unit_price_inr` per 100g, 100ml, or 1 unit
- `shrinkflation_detector.py`: Classifies transitions into `EventCategory` labels using `DetectionConfig`
- `storage.py`: Session-based SQLite storage preserving raw data separately from cleaned and analysed tables

---

### Phase 2 – Testing, Hardening & Ground-Truth Validation (Part 2, v2.0.0) ✅

**Scope:** Stress-test every Part 1 module, eliminate edge-case defects, benchmark performance up to 50,000 rows, and validate classification accuracy against ground-truth synthetic data.

**Key outcomes (`test_results.md`):**
- **104/104 automated tests passed** across 10 categories (A–J) with **89% core coverage**
- **Ground-truth evaluation** against `packtruth_master_analytics-v3.csv`: **Precision = 1.000, Recall = 1.000, F1 = 1.000** (48 transition rows evaluated: 24 TP, 24 TN, 0 FP, 0 FN)
- **23 confirmed defects fixed**, including:
  - `file_parser.py`: 100 MB file-size limit, 0-byte rejection, duplicate column deduplication
  - `column_mapper.py`: Required fields prioritised first, multi-word keyword matching fixed
  - `data_cleaner.py`: Pandas 2.x `StringDtype` compatibility, vectorised unit conversion, CoW-safe negative price handling
  - `unit_price_engine.py`: Vectorised `groupby().shift()` change detection eliminating $O(N^2)$ lookups
  - `shrinkflation_detector.py`: Added `REQUIRES_REVIEW` category for borderline `price_down + qty_down + UP_up` cases
  - `storage.py`: `_ALLOWED_TABLES` SQL-injection whitelist, `with conn:` transactions, `finally` connection closing

---

### Phase 3 – Advanced Analytics & Decision Intelligence (Part 3, v3.0.0) ✅

**Scope:** Extend Part 1 with deep product, brand, category, store, consumer-impact, trend, explainable-insight, and CSV report modules.

**Modules implemented:**
- `product_intelligence.py`: `build_product_timelines()`, `build_product_detail()`, `product_period_comparison()`, `compute_price_volatility()`
- `brand_category_analytics.py`: `brand_intelligence()`, `brand_rankings()`, `category_intelligence()` (quartile distributions), `category_rankings()`
- `store_benchmarking.py`: `store_product_benchmark()` (same product & unit), `store_summary()`, `find_cheapest_store_for_product()`
- `consumer_impact.py`: `compute_consumer_impact()`, `impact_summary()` — calculates theoretical `equivalent_qty_cost` and `additional_cost_per_purchase` with explicit non-expenditure disclaimer
- `trend_analysis.py`: `monthly_trends()`, `quarterly_trends()`, `category_monthly_trends()`, `brand_monthly_trends()`, `store_monthly_trends()` with `_mark_gaps()` gap detection
- `insight_engine.py`: Structured `Insight` dataclass with `evidence`, `comparison_period`, `n_observations`, `sufficient_data`, and `severity`
- `report_generator.py`: CSV byte-stream builders for Product, Shrinkflation Events, Brand, Category, Store Comparison, Consumer Impact, Insights, and Complete Analytical Summary
- `advanced_analytics.py`: `run_part3()` orchestrator returning `Part3Result`

**Verification (`part3_test_results.md`):** 94 new Part 3 tests (**198/198 cumulative pass**, **90% combined coverage**), plus 3 defects fixed (`storage.py` allowlist, `report_generator.py` empty-shrinkflation handling, `consumer_impact.py` `old_price` derivation).

---

### Phase 4 – AI-Powered Anomaly Detection, Forecasting & Alerts (Part 4, v4.0.0) ✅

**Scope:** Add machine-learning anomaly detection, chronological time-series forecasting, model evaluation, early-warning alerts, and template-based explainable AI insights without data leakage.

**Modules implemented:**
- `anomaly_detector.py`: `run_anomaly_detection()` combining 3 detectors per measurement-unit group:
  1. Statistical Z-score / IQR bounds (`_statistical_anomalies`)
  2. Isolation Forest (`_isolation_forest_anomalies`, min 10 rows, `RobustScaler`, `contamination=0.05`)
  3. Store Divergence (`_store_divergence_anomalies`, ≥30% divergence from cross-store median)
  *(Enforces rule: anomaly ≠ shrinkflation; `is_shrinkflation` is never assumed from anomaly flags.)*
- `forecasting_engine.py`: `run_forecasting()` & `forecast_single_product()` using chronological 75%/25% train/validation split (`_VAL_FRACTION = 0.25`), evaluating Holt-Winters ETS (`MIN_OBS_FORECAST = 6`), ARIMA (`MIN_OBS_ARIMA = 12`), SMA, and Naive baselines; outputs labelled as `[PREDICTION]` with confidence intervals
- `model_evaluator.py`: `run_model_evaluation()` reporting MAE, RMSE, MAPE (with zero-division guard), baseline comparisons, and optional labelled confusion matrix (`Precision`, `Recall`, `F1`, `FPR`)
- `alert_engine.py`: `run_alert_engine()` producing deduplicated, severity-ranked alerts (`HIGH_RISK`, `WARNING`, `REQUIRES_VERIFICATION`, `INFORMATIONAL`) from `HISTORICAL`, `ANOMALY`, and `FORECAST` sources
- `ai_insights.py`: `generate_ai_insights()` generating deterministic, evidence-traceable `AIInsight` items (no LLM calls; `[PREDICTION]` prefixed on forecasts)
- `model_manager.py`: `run_part4()` orchestrator and `store_part4_results()` SQLite persistence

**Verification (`part4_test_results.md`):** 92 new Part 4 tests (**290/290 cumulative pass**, **89% combined coverage**), plus 5 defects fixed.

---

### Phase 5 – Final Integration, Security & Production Deployment (Part 5, v5.0.0) ✅

**Scope:** Validate end-to-end user journeys, failure recovery, database integrity, security boundaries, performance benchmarks, and container/cloud deployment readiness.

**Deliverables completed:**
- `packtruth/tests/test_part5.py`: 114 tests across Scenarios A–H, Failure & Recovery (file, processing, DB, ML), DB Integrity, Security, Performance (1K, 7,680, 50K rows), Regression, Deployment Config, and Report Generation
- `Dockerfile` & `.dockerignore`: Non-root `packtruth` user, `python:3.11-slim`, port `8501`, `_stcore/health` check
- `.env.example` & `PACKTRUTH_DB_PATH` support in `storage.py`
- Documentation suite: `DEPLOYMENT.md`, `TESTING.md`, `SECURITY.md`, `CHANGELOG.md`, and `part5_test_results.md`

---

### Phase 6 – Final Presentation & Repository Polish 🔄

| Deliverable | Status | Notes |
|---|---|---|
| `README.md` (Parts 1–5) | ✅ Complete | Covers usage, API, schema, troubleshooting, test summaries |
| `plan.md` (this document) | ✅ Complete | Full project planning & inspection reference |
| `.gitignore` creation | 🔄 Pending | `test_gitignore_exists` skipped in Part 5 because `.gitignore` does not yet exist in repo root |
| Application screenshots | 🔄 Pending | Capture checklist in Section 14 |
| Docker / Cloud live deployment | 🔄 Pending | Ready via `Dockerfile` and `DEPLOYMENT.md` |
| Presentation slides & demo script | 🔄 Planned | For project showcase / evaluation |

---

## 8. Timeline and Milestones

| Phase | Activities | Deliverables | Technologies | Status | Dependency |
|---|---|---|---|---|---|
| 1 – Core Pipeline | Parsing, mapping, profiling, cleaning, unit price, shrinkflation detector, 10-tab UI | `packtruth/core/*` (Part 1), `app.py` | Python, Pandas, Streamlit, Plotly, SQLite | ✅ Completed | None |
| 2 – QA & Hardening | 104 tests, ground-truth validation, vectorisation, 23 bug fixes | `test_packtruth.py`, `test_results.md` | pytest, pytest-cov | ✅ Completed | Phase 1 |
| 3 – Decision Intel | Product/brand/category/store/consumer/trend analytics, insight engine, CSV reports | 8 Part 3 modules, `test_part3.py`, `part3_test_results.md` | Pandas, NumPy, Plotly | ✅ Completed | Phase 2 |
| 4 – AI & Forecasting | Anomaly detection, ETS/ARIMA/SMA forecasting, alerts, evaluator, AI insights | 6 Part 4 modules, `test_part4.py`, `part4_test_results.md` | scikit-learn, statsmodels, scipy | ✅ Completed | Phase 3 |
| 5 – Integration & Ops | 114 integration/security/perf tests, Dockerfile, deployment/security docs | `test_part5.py`, `Dockerfile`, `DEPLOYMENT.md`, `SECURITY.md`, `TESTING.md`, `CHANGELOG.md` | Docker, python-dotenv, pytest | ✅ Completed | Phase 4 |
| 6 – Final Polish | Add `.gitignore`, capture UI screenshots, live deploy, prepare presentation | `.gitignore`, `screenshots/`, slides | Git, Streamlit Cloud / Docker | 🔄 In Progress | Phase 5 |

---

## 9. Analytical & ML Methods

### 9.1 Rule-Based & Statistical Methods (Parts 1–3)

| Method | Implementation | Module | Purpose |
|---|---|---|---|
| Fuzzy + Keyword Column Mapping | `SequenceMatcher` + keyword scoring + content inference | `column_mapper.py` | Maps arbitrary headers to 16 standard fields |
| Data Quality Scoring | Deduction-based 0–100 score (`_compute_score`) | `data_profiler.py` | Quantifies missingness, duplicates, invalid values |
| Dimension-Safe Unit Pricing | `(price / net_quantity) * ref_qty` (100g, 100ml, 1 unit) | `unit_price_engine.py` | Normalises prices across pack sizes |
| Period-over-Period Deltas | Vectorised `groupby().shift()` percentage deltas | `unit_price_engine.py` | Tracks quantity, price, and unit-price changes |
| Shrinkflation Classification | Threshold rules via `DetectionConfig` (`_classify_row`) | `shrinkflation_detector.py` | Assigns 9 `EventCategory` labels |
| Quartile & Volatility Stats | Std dev, coefficient of variation, quartiles | `product_intelligence.py`, `brand_category_analytics.py` | Measures brand/category inflation severity |
| Equivalent-Quantity Cost | `old_qty * (new_unit_price / ref_qty)` | `consumer_impact.py` | Computes theoretical extra cost per purchase |
| Temporal Gap Detection | Monthly/quarterly aggregation + missing period flags | `trend_analysis.py` | Prevents fabricated interpolation over gaps |

### 9.2 Shrinkflation Event Categories (`EventCategory`)

| Category | Condition |
|---|---|
| `SHRINKFLATION_PRICE_UNCHANGED` | Quantity ↓ (≥ threshold) + price within tolerance + unit price ↑ |
| `SHRINKFLATION_AND_PRICE_INCREASE` | Quantity ↓ (≥ threshold) + price ↑ (> tolerance) + unit price ↑ |
| `PRICE_INCREASE_ONLY` | Quantity unchanged + price ↑ + unit price ↑ |
| `PACKAGE_REDUCTION_NO_UNIT_INCREASE` | Quantity ↓ without meaningful unit-price increase |
| `QUANTITY_INCREASE` | Quantity ↑ (≥ threshold) |
| `PRICE_DECREASE` | Price ↓ |
| `NO_MATERIAL_CHANGE` | Changes within tolerance |
| `INSUFFICIENT_DATA` | First observation or missing numeric inputs |
| `REQUIRES_REVIEW` | Borderline combinations (e.g. price ↓ + qty ↓ + unit price ↑) |

### 9.3 Machine Learning & Time-Series Methods (Part 4)

| Method | Implementation | Module | Key Constraints |
|---|---|---|---|
| Statistical Z-Score / IQR | Robust MAD-based Z-score (`≥ 3.0`) & IQR fence (`2.5×`) | `anomaly_detector.py` | Grouped per product & unit dimension |
| Isolation Forest | `sklearn.ensemble.IsolationForest` with `RobustScaler` | `anomaly_detector.py` | `contamination=0.05`, min 10 rows per unit group |
| Store Price Divergence | Cross-store deviation ≥ 30% from product median | `anomaly_detector.py` | Requires multi-store observations |
| Holt-Winters ETS | `statsmodels.tsa.holtwinters.ExponentialSmoothing` | `forecasting_engine.py` | Min 6 monthly obs; chronological 25% val split |
| ARIMA | `statsmodels.tsa.arima.model.ARIMA` | `forecasting_engine.py` | Min 12 monthly obs; fallback to ETS/SMA/Naive |
| Forecast Evaluation | MAE, RMSE, MAPE vs Naive/SMA baseline | `model_evaluator.py` | Chronological holdout; zero-division safe |
| Supervised Benchmark Eval | Confusion matrix, Precision, Recall, F1, FPR | `model_evaluator.py` | Only computed when external benchmark labels exist |

---

## 10. Database Design

**Engine:** SQLite3 (`packtruth/core/storage.py`)
**Path Resolution:** `PACKTRUTH_DB_PATH` environment variable → fallback `<workspace_root>/packtruth/data/packtruth.db`
**Connection Pragmas:** `PRAGMA journal_mode=WAL;` and `PRAGMA foreign_keys=ON;`

### 10.1 Schema Overview (13 Tables)

| Table | Layer | Purpose | Key Columns |
|---|---|---|---|
| `upload_sessions` | Metadata | Master session registry (`PRIMARY KEY`) | `session_id`, `filename`, `upload_ts`, `raw_rows`, `raw_cols`, `file_format`, `quality_score`, `meta_json` |
| `raw_data` | Part 1 | Immutable raw uploaded rows (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `cleaned_data` | Part 1 | Standardised & cleaned rows (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `analysis_results` | Part 1 | Unit-price & shrinkflation outputs (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `audit_log` | Part 1 | Row-level transformation history (`FK → upload_sessions`) | `id`, `session_id`, `column_name`, `operation`, `rows_affected`, `before_example`, `after_example`, `note` |
| `insights` | Part 1 | Plain-text insight strings (`FK → upload_sessions`) | `id`, `session_id`, `insight_text`, `created_ts` |
| `part3_brand_intel` | Part 3 | Brand intelligence table (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `part3_category_intel` | Part 3 | Category quartile & severity table (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `part3_consumer_impact` | Part 3 | Consumer financial impact rows (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `part3_advanced_insights` | Part 3 | Structured `Insight` JSON objects (`FK → upload_sessions`) | `id`, `session_id`, `insight_json`, `created_ts` |
| `part4_anomalies` | Part 4 | Flagged anomaly records (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `part4_alerts` | Part 4 | Early-warning alert records (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |
| `part4_ai_insights` | Part 4 | Explainable AI insights (`FK → upload_sessions`) | `id`, `session_id`, `row_index`, `data_json` |

### 10.2 Key Design & Security Decisions

| Decision | Reason |
|---|---|
| `JSON` row payloads (`data_json`) | Supports arbitrary extra user columns without rigid ALTER TABLE migrations |
| `_ALLOWED_TABLES` `frozenset` whitelist | Blocks SQL injection in dynamic table-name helper `_store_df()` |
| Parameterised `?` placeholders everywhere | Prevents SQL injection in all `session_id` and value queries |
| `with conn:` + `finally: conn.close()` | Guarantees atomic transactions and prevents descriptor leaks |
| `CREATE TABLE IF NOT EXISTS` migrations | Backward-compatible schema evolution for Parts 3 and 4 |
| Session isolation (`WHERE session_id = ?`) | Prevents cross-contamination across repeated uploads |

---

## 11. Dashboard Modules

Implemented in `packtruth/app.py` using dynamic `st.tabs()` that automatically reveal Part 3 and Part 4 tabs only when the corresponding results are available.

### 11.1 Part 1/2 Core Tabs (Always Present on Upload)

| Tab Label | Renderer Function | Contents |
|---|---|---|
| 📊 Overview | `_tab_overview()` | 8 KPI metrics, dataset date span, Event Category donut chart |
| 🗂️ Data Quality | `_tab_data_quality()` | Quality score (0–100), deductions, missing-value chart, dtype breakdown |
| 💡 Insights | `_tab_insights()` | Auto-generated Part 1 plain-language dataset insights |
| 📉 Shrinkflation | `_tab_shrinkflation()` | Shrinkflation timeline, unit-price change histogram, flagged product table |
| 🏷️ Products | `_tab_products()` | Per-product drill-down (price, net quantity, unit price over time) |
| 🏢 Brands & Categories | `_tab_brands_categories()` | Comparative brand and category inflation summaries |
| 🏪 Stores | `_tab_stores()` | Store-level price and event comparison |
| 📋 Data Explorer | `_tab_data_explorer()` | Switch between Raw, Cleaned, and Analysed views + CSV download |
| 🔧 Column Mapping | `_tab_column_mapping()` | Mapped fields, confidence scores, unmapped columns, warnings |
| 📜 Audit Log | `_tab_audit_log()` | Every cleaning transformation applied + downloadable audit CSV |

### 11.2 Part 3 Advanced Analytics Tabs (Dynamic)

| Tab Label | Renderer Function | Contents |
|---|---|---|
| 🔬 Product Intelligence | `_tab_product_intelligence()` | Product timelines, period-over-period comparisons, price volatility |
| 📊 Brand Intelligence | `_tab_brand_intelligence()` | Brand rankings, avg unit-price increase, shrinkflation frequency |
| 📈 Category Inflation | `_tab_category_inflation()` | Category quartile distributions and affected product counts |
| 🏪 Store Benchmarking | `_tab_store_benchmarking()` | Multi-store unit-price comparisons and cheapest-store lookup |
| 💰 Consumer Impact | `_tab_consumer_impact()` | Theoretical equivalent-quantity cost & additional cost per purchase |
| 📅 Trend Analysis | `_tab_trend_analysis()` | Monthly/quarterly inflation trends with gap indicators |
| 🔎 Evidence Explorer | `_tab_evidence_explorer()` | Row-level event transition evidence filterable by category/date |
| 💡 Explainable Insights | `_tab_explainable_insights()` | Structured `Insight` cards with evidence dictionaries & severity |
| ⬇️ Download Reports | `_tab_download_reports()` | One-click CSV downloads for all 8 Part 3 report types |

### 11.3 Part 4 AI/ML Tabs (Dynamic)

| Tab Label | Renderer Function | Contents |
|---|---|---|
| 🤖 Anomaly Detection | `_tab_p4_anomaly()` | Anomaly timeline, severity/method filters, methodology disclosure |
| 📈 Price Forecasting | `_tab_p4_forecasting()` | Historical + `[PREDICTION]` forecast charts with confidence bands & category forecasts |
| 🚨 Early Warnings | `_tab_p4_alerts()` | Deduplicated alerts by source (`HISTORICAL`/`ANOMALY`/`FORECAST`) & severity |
| 🧠 AI Insights | `_tab_p4_ai_insights()` | Expandable template-based AI insights with evidence & severity filter |
| 📐 Model Evaluation | `_tab_p4_model_evaluation()` | Unsupervised anomaly counts, forecast MAE/RMSE/MAPE, beat-baseline table |

---

## 12. Testing and Verification

### 12.1 Executed Test Suite Summary (`part5_test_results.md`)

| Test File | Scope | Collected | Passed | Failed | Skipped |
|---|---|---|---|---|---|
| `packtruth/tests/test_packtruth.py` | Parts 1 & 2 (Parsing, Mapping, Cleaning, Unit Price, Detector, Analytics, Storage, Pipeline, Perf, Ground-Truth) | 104 | 104 | 0 | 0 |
| `packtruth/tests/test_part3.py` | Part 3 (Product, Brand/Category, Store, Consumer Impact, Trends, Insights, Reports, Storage, Orchestrator) | 94 | 94 | 0 | 0 |
| `packtruth/tests/test_part4.py` | Part 4 (Anomaly Detector, Forecasting Engine, Alert Engine, Model Evaluator, AI Insights, Model Manager, Storage, Pipeline) | 92 | 92 | 0 | 0 |
| `packtruth/tests/test_part5.py` | Part 5 (Scenarios A–H, Failure & Recovery, DB Integrity, Security, Benchmarks, Regression, Deployment, Reports) | 114 | 113 | 0 | 1 |
| **TOTAL** | **Full Platform (Parts 1–5)** | **404** | **403** | **0** | **1** |

> **Skipped test note:** `test_gitignore_exists` in `test_part5.py` was skipped because `.gitignore` is not present in the workspace root (cannot be written by the automated Bob tool).

### 12.2 Verified Benchmarks & Quality Metrics

- **Code Coverage:** 89% combined baseline across `packtruth/core/` (Parts 1–4); 90% in Part 3 run
- **Ground-Truth Accuracy (`packtruth_master_analytics-v3.csv`):** Precision = **1.000**, Recall = **1.000**, F1 = **1.000** (0.00% FPR on evaluated transition rows)
- **Performance:**
  - Parse 1,000 rows: `< 1s`
  - Clean 7,680 rows: `< 5s`
  - Full pipeline (Parts 1–2) 7,680 rows: `< 20s` (Part 2 run `< 5s`)
  - Full pipeline (Parts 1–2) 50,000 rows: `< 90s` (Part 2 run `< 20s`)
  - Part 4 on 7,680 rows: anomaly `< 60s`, alerts `< 30s`, forecasting `< 120s`
- **Database Integrity:** `PRAGMA integrity_check` = `ok`, `PRAGMA foreign_key_check` = `[]`, WAL mode verified
- **Security Controls Verified (7/7 tests):** SQL injection blocked via `_ALLOWED_TABLES`, file extension & 100 MB size limit enforced, session isolation verified, path traversal safe

### 12.3 Test Execution Commands

```bash
# Run full suite with coverage
py -m pytest packtruth/tests/ -v --tb=short --cov=packtruth/core --cov-report=term-missing

# Regenerate synthetic test datasets
py packtruth/tests/generate_test_data.py
```

---

## 13. Deployment Plan

### 13.1 Local Deployment

```bash
python -m pip install -r requirements.txt
py -m streamlit run packtruth/app.py
# Opens at http://localhost:8501
```

### 13.2 Docker Deployment (`Dockerfile`)

```bash
# Build production image (python:3.11-slim, non-root user 'packtruth')
docker build -t packtruth:latest .

# Run with persistent SQLite volume
docker volume create packtruth_data
docker run -p 8501:8501 \
  -v packtruth_data:/app/packtruth/data \
  -e PACKTRUTH_DB_PATH=/app/packtruth/data/packtruth.db \
  packtruth:latest
```

### 13.3 Streamlit Community Cloud Deployment

| Step | Action | Status |
|---|---|---|
| 1 | Create `.gitignore` excluding `*.db`, `.env`, `__pycache__/`, `.venv/` | 🔄 Pending |
| 2 | Push repository to GitHub | 🔄 Pending |
| 3 | Connect repository at `share.streamlit.io` with main file `packtruth/app.py` | 🔄 Pending |
| 4 | Configure `PACKTRUTH_DB_PATH` in Streamlit Secrets | 🔄 Pending |
| 5 | Deploy & verify `_stcore/health` | 🔄 Pending |

### 13.4 Security & Operational Caveats (`SECURITY.md` & `DEPLOYMENT.md`)

- **No built-in authentication:** PackTruth is a single-tenant tool; public deployments must sit behind a reverse proxy (Nginx + Basic Auth, Caddy, Cloudflare Access, or SSO) with TLS termination.
- **SQLite single-writer:** Concurrent multi-user writes queue; ephemeral containers/Streamlit Cloud lose `.db` state on restart unless backed by a persistent volume or migrated to PostgreSQL.
- **CSV formula injection:** Standard CSV export limitation if opened in spreadsheet software without quoting/sanitisation.

---

## 14. Screenshot Checklist

> **Status: Not yet captured.** Capture while running `streamlit run packtruth/app.py` with `packtruth/data/packtruth_test_dataset.csv` or `packtruth_master_analytics-v3.csv`.

| # | Screenshot | Suggested Filename | Part | Priority |
|---|---|---|---|---|
| 1 | Idle home screen with format guide & sidebar uploader | `01_home_upload_prompt.png` | Part 1 | ⭐ High |
| 2 | Sidebar with uploaded file, threshold sliders & date filters | `02_sidebar_controls.png` | Part 1 | ⭐ High |
| 3 | Overview tab — 8 KPI cards & Event Category donut chart | `03_overview_dashboard.png` | Part 1 | ⭐ High |
| 4 | Data Quality tab — 0–100 score & missing-value breakdown | `04_data_quality.png` | Part 1 | Medium |
| 5 | Column Mapping tab — auto-mapped schema & confidence scores | `05_column_mapping.png` | Part 1 | ⭐ High |
| 6 | Audit Log tab — transformation records & download button | `06_audit_log.png` | Part 1 | Medium |
| 7 | Shrinkflation tab — timeline, histogram & flagged products | `07_shrinkflation_tab.png` | Part 1 | ⭐ High |
| 8 | Products / Brands & Categories / Stores tabs | `08_products_brands_stores.png` | Part 1 | Medium |
| 9 | Product Intelligence & Consumer Impact tabs | `09_part3_product_consumer_impact.png` | Part 3 | ⭐ High |
| 10 | Store Benchmarking & Trend Analysis tabs | `10_part3_store_trends.png` | Part 3 | Medium |
| 11 | Explainable Insights & Download Reports tabs | `11_part3_insights_reports.png` | Part 3 | ⭐ High |
| 12 | Anomaly Detection tab (Isolation Forest / Z-Score / Store Divergence) | `12_part4_anomaly_detection.png` | Part 4 | ⭐ High |
| 13 | Price Forecasting tab (`[PREDICTION]` chart + confidence interval) | `13_part4_price_forecasting.png` | Part 4 | ⭐ High |
| 14 | Early Warnings & AI Insights tabs | `14_part4_alerts_ai_insights.png` | Part 4 | ⭐ High |
| 15 | Model Evaluation tab (MAE/RMSE/MAPE & baseline comparison) | `15_part4_model_evaluation.png` | Part 4 | Medium |
| 16 | SQLite `packtruth.db` tables & pytest 403/404 pass terminal output | `16_sqlite_and_pytest.png` | Part 5 | ⭐ High |

---

## 15. Current Project Status

### Overall Status: **v5.0.0 – Feature Complete & Production-Hardened**

| Area | Status | Notes |
|---|---|---|
| Part 1: Core Data Pipeline & 10-Tab UI | ✅ Complete | Parsing, mapping, profiling, cleaning, unit price, shrinkflation, SQLite |
| Part 2: QA, Hardening & Ground-Truth | ✅ Complete | 104/104 tests pass, 23 defects fixed, F1=1.000 on ground truth |
| Part 3: Advanced Decision Intelligence | ✅ Complete | 8 modules, 94/94 tests pass, 8 CSV report generators |
| Part 4: AI/ML Anomaly, Forecasting & Alerts | ✅ Complete | 6 modules, 92/92 tests pass, chronological validation |
| Part 5: Integration, Security & Docker Ops | ✅ Complete | 113/114 tests pass (1 skip for missing `.gitignore`), Dockerfile & docs ready |
| `.gitignore` File | 🔄 Pending | Needs manual creation in workspace root |
| Screenshots & Presentation | 🔄 Pending | Checklist in Section 14 |
| Live Cloud / Container Hosting | 🔄 Pending | Instructions ready in `DEPLOYMENT.md` |

---

## 16. Future Scope

The following enhancements are **[PLANNED]** / not implemented in v5.0.0:

| # | Feature | Complexity | Rationale |
|---|---|---|---|
| 1 | Manual column-mapping override UI in Streamlit | Low | Currently supported in Python API (`manual_column_overrides`) but read-only in UI |
| 2 | User authentication & RBAC (login / SSO) | Medium | Currently relies on reverse proxy per `SECURITY.md` |
| 3 | PostgreSQL storage backend | Medium | Overcomes SQLite single-writer & ephemeral cloud disk limitations |
| 4 | Automated retail web/API price ingestion | High | Eliminates manual CSV/XLSX/JSON file uploads |
| 5 | PDF executive report export | Medium | Supplements existing CSV report exports |
| 6 | Cross-session historical comparison UI | Medium | DB stores all sessions, while UI displays the active session |
| 7 | CSV formula-injection cell prefix sanitisation | Low | Mitigates downstream Excel/Sheets formula execution risk |
| 8 | Sample dataset one-click loader in sidebar | Low | Mentioned in early README notes; `app.py` currently uses `file_uploader` |

---

## 17. Final Deliverables

| # | Deliverable | File / Location | Status |
|---|---|---|---|
| 1 | Streamlit Dashboard | `packtruth/app.py` | ✅ Complete |
| 2 | Part 1/2 Core Pipeline (9 modules) | `packtruth/core/{file_parser,column_mapper,data_profiler,data_cleaner,unit_price_engine,shrinkflation_detector,analytics,storage,pipeline}.py` | ✅ Complete |
| 3 | Part 3 Advanced Analytics (8 modules) | `packtruth/core/{product_intelligence,brand_category_analytics,store_benchmarking,consumer_impact,trend_analysis,insight_engine,report_generator,advanced_analytics}.py` | ✅ Complete |
| 4 | Part 4 AI/ML Modules (6 modules) | `packtruth/core/{anomaly_detector,forecasting_engine,model_evaluator,alert_engine,ai_insights,model_manager}.py` | ✅ Complete |
| 5 | Test Suites & Data Generator (5 files) | `packtruth/tests/{generate_test_data,test_packtruth,test_part3,test_part4,test_part5}.py` | ✅ Complete |
| 6 | Synthetic & Test Datasets | `packtruth_master_analytics-v3.csv`, `dataset.csv`, `packtruth/data/*` | ✅ Complete |
| 7 | Container & Env Config | `Dockerfile`, `.dockerignore`, `.env.example`, `.streamlit/config.toml`, `requirements.txt`, `pytest.ini` | ✅ Complete |
| 8 | Documentation & Test Reports | `README.md`, `CHANGELOG.md`, `DEPLOYMENT.md`, `TESTING.md`, `SECURITY.md`, `*test_results.md` | ✅ Complete |
| 9 | Project Planning Document | `plan.md` (this file) | ✅ Complete |
| 10 | `.gitignore` | `.gitignore` | 🔄 Pending |
| 11 | Screenshot Package & Slides | `screenshots/`, presentation deck | 🔄 Pending |

---

*PackTruth v5.0.0 — Hidden Inflation Detector*
*Document generated by inspecting actual project source files, test reports, and deployment configurations.*
