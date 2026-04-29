# Credit Flow Optimization & Risk Analysis — Mission YUVA

> **Personal Project | Data Visualization & Analytics**
> A data analytics project using Python, Jupyter Notebooks, and Tableau to convert raw financial data into actionable business intelligence.

---

## Project Overview

| Field | Details |
|---|---|
| **Project Title** | Credit Flow Optimization & Risk Analysis |
| **Sector** | Finance |
| **Author** | Sibtain Ahmed Qureshi |
| **GitHub** | [Sibtain28](https://github.com/Sibtain28) |
| **Institute** | Newton School of Technology |

---

## Business Problem

This project analyzes credit flow patterns and risk factors within a financial dataset to uncover trends and provide actionable recommendations for lenders and financial institutions.

**Core Business Question**

> How can credit risk be minimized while optimizing loan approval decisions based on historical financial data?

**Decision Supported**

> This analysis enables financial decision-makers to identify high-risk credit profiles early, improve approval strategies, and reduce default rates.

---

## Dataset

| Attribute | Details |
|---|---|
| **Source Name** | Financial Credit Dataset |
| **Row Count** | > 5,000 |
| **Column Count** | > 8 meaningful columns |
| **Format** | CSV |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python + Jupyter Notebooks | ETL, cleaning, analysis, and KPI computation |
| Pandas, NumPy | Data manipulation and processing |
| Matplotlib, Seaborn | Exploratory data visualization |
| Tableau Public | Interactive dashboard design and publishing |
| GitHub | Version control |

---

## Repository Structure

```text
mission_yuva/
|
|-- README.md
|
|-- data/
|   |-- raw/                         # Original dataset (never edited)
|   `-- processed/                   # Cleaned output from ETL pipeline
|
|-- notebooks/
|   |-- 01_extraction.ipynb
|   |-- 02_cleaning.ipynb
|   |-- 03_eda.ipynb
|   |-- 04_statistical_analysis.ipynb
|   `-- 05_final_load_prep.ipynb
|
|-- scripts/
|   `-- etl_pipeline.py
|
|-- tableau/
|   |-- screenshots/
|   `-- dashboard_links.md
|
|-- docs/
|   `-- data_dictionary.md
|
|-- clean/
`-- requirements.txt
```

---

## Analytical Pipeline

1. **Extract** — Raw dataset sourced and committed to `data/raw/`
2. **Clean & Transform** — Cleaning pipeline in `notebooks/02_cleaning.ipynb`
3. **Analyze** — EDA and statistical analysis in notebooks `03` and `04`
4. **Visualize** — Interactive Tableau dashboard published on Tableau Public
5. **Recommend** — Data-backed business recommendations delivered

---

## Tableau Dashboard

| Item | Details |
|---|---|
| **Dashboard URL** | _Paste Tableau Public link here_ |
| **Main Filters** | _List the interactive filters used_ |

Store dashboard screenshots in [`tableau/screenshots/`](tableau/screenshots/) and document the public links in [`tableau/dashboard_links.md`](tableau/dashboard_links.md).

---

## Key Insights

_To be updated after analysis completion._

---

## Recommendations

_To be updated after analysis completion._

---

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

---

*Personal Project — Sibtain Ahmed Qureshi | Newton School of Technology*
