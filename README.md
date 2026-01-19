
---

# Unified Demographic Analytics Dashboard

A **robust, scalable Streamlit dashboard** for analyzing large-scale demographic datasets across multiple data categories.
The application supports **end-to-end analytical workflows** including forecasting, anomaly detection, clustering, supervised learning, and hierarchical heatmaps, while handling **schema variations safely and correctly**.

Designed for datasets with **millions of records** and frequent file changes.

---

## Purpose

This project solves a real-world analytics problem:

> *How do we build a single analytical system that works across multiple demographic data sources with different schemas—without breaking, lying, or overfitting?*

The dashboard prioritizes:

* correctness over convenience
* interpretability over complexity
* robustness over novelty

---

## Supported Dataset Categories

The application supports **three dataset types**, each with a different schema but shared primary keys.

### Enrolment Dataset

```
date | state | district | pincode | age_0_5 | age_5_17 | age_18_greater
```

### Demographic Dataset

```
date | state | district | pincode | demo_age_5_17 | demo_age_17_
```

### Biometric Dataset

```
date | state | district | pincode | bio_age_5_17 | bio_age_17_
```

All datasets share:

* `date`
* `state`
* `district`
* `pincode`

The app **auto-detects dataset type** and validates column compatibility before running any analysis.

---

## Core Features

### 1. Time-Series Forecasting

* Aggregates population data over time
* Trains an interpretable baseline regression model
* Displays actual vs forecasted trends
* Reports MAE and RMSE for transparency

**Use case:** trend analysis, capacity planning, long-term policy insights

---

### 2. Anomaly Detection

* Detects unusual population patterns by state and date
* Uses Isolation Forest for robust, unsupervised detection
* Displays anomalies in tabular form

**Use case:** audits, monitoring, data-quality validation, migration effects

---

### 3. Heatmaps (Hierarchical)

#### State-Level Heatmap

* State × Age-group matrix
* Normalized to show **population structure**, not size

#### District-Level Heatmap (With Filter)

* State selector limits cardinality
* District × Age-group normalized heatmap

**Use case:** regional comparison, structural insight, drill-down analysis

---

### 4. Geographic Clustering (Enrolment only)

* District-level demographic clustering
* Uses standardized features and K-Means
* Interactive cluster selection

**Use case:** regional segmentation, resource allocation

---

### 5. Supervised Learning (Enrolment only)

* Creates **derived labels** based on domain logic
* Trains a Random Forest classifier
* Displays classification metrics

**Use case:** automated district classification and decision support

---

## Robustness & Validation (Key Strength)

* Automatic dataset-type detection
* Column-level schema validation
* Graceful failure with clear user messages
* Prevents crashes during file changes
* Models run **only when assumptions are valid**

This avoids silent errors and misleading outputs.

---

## Project Structure

```
project/
|
|-app.py
|-requirements.txt
|-README.md
|-data/
    |- sample_files.csv
```

---

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd project
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate   # Linux / macOS
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Running the Application

```bash
streamlit run app.py
```

Open in browser:

```
http://localhost:8501
```

Upload any supported CSV dataset through the UI.

---

## Performance Considerations

* Designed for datasets with **25+ lakh rows**
* Aggregation-first modeling strategy
* Streamlit caching used for efficiency
* Avoids plotting raw high-cardinality data

Can be extended to:

* Polars or Dask
* Parquet file formats
* Distributed backends

---

## Design Philosophy

This project follows **applied data science best practices**:

* Aggregate before modeling
* Start with interpretable baselines
* Avoid unnecessary model complexity
* Validate assumptions explicitly
* Prefer clarity over cleverness

The dashboard is meant to **support decisions**, not impress with algorithms.

---

## Limitations

* Forecasting uses a baseline regression model (by design)
* Supervised labels are rule-derived, not ground truth
* Not intended for real-time streaming data

---

## Possible Extensions

* Multi-file ingestion (merge all three datasets)
* Scheduled model runs and alerts

---

## License

Intended for **educational, research, and internal analytics use**.
Add an explicit license file if distributing publicly.

---

## Author Notes

This project demonstrates **system-level analytical thinking**, not isolated ML techniques.
It is suitable as:

* a senior-level portfolio project
* an academic capstone
* a foundation for internal analytics tooling

The emphasis is on **correctness, robustness, and interpretability**.

---


