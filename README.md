# CODTECH Internship Task-1 — Big Data Analysis (PySpark)

**Project:** Big Data Analysis using PySpark  
**Author:** Datta Shyamrao Gavali  
**Dataset:** `covid_country_small.csv` (country-level COVID-19 daily stats, ~1500 rows)  
**Notebook:** `big_data_analysis.ipynb`

---

## Project Overview
This repository contains a compact PySpark notebook that demonstrates scalable data processing on a small, country-level COVID-19 dataset. The notebook is designed to run with PySpark but includes a pandas fallback so it is runnable in environments without Spark (ideal for laptop demonstrations).

The dataset contains daily new cases and new deaths for a set of countries across a 150-day period (~1500 rows) — sufficient to demonstrate big data workflows while remaining lightweight for quick sharing and testing.

## Objectives
- Demonstrate PySpark setup and basic DataFrame operations.  
- Perform data cleaning and transformations.  
- Compute key aggregations (top countries by total cases, daily trends).  
- Visualize a daily cases trend and summarize insights.

## Files in this repository
- `big_data_analysis.ipynb` — Jupyter Notebook with PySpark analysis and visualizations.  
- `covid_country_small.csv` — Sample dataset used by the notebook (~1500 rows).  
- `screenshot_light.png` — Light-mode project screenshot for GitHub.  
- `README.md` — This document.

## How to run
1. Clone the repository.  
2. (Optional) Create a virtual environment and install dependencies:  
```bash
pip install pyspark pandas matplotlib jupyter
```
3. Start Jupyter Notebook / Lab and open `big_data_analysis.ipynb`.  
4. If PySpark is available in the environment, the notebook will use it. Otherwise it will use pandas (no special setup required).

## Highlights from the notebook
- PySpark session creation (with a fallback to pandas).  
- Data ingestion from `covid_country_small.csv`.  
- Aggregations: total cases per country, top countries, daily rolling trends.  
- Visualization of daily case trend (sample plot included).

## Notes
This project is intended as a learning/demo artifact for an internship task and is intentionally small to make it easy to run locally. Replace the sample CSV with larger datasets (or connect to distributed storage) to test PySpark's scalability for real big data workloads.

---

**Author:** Datta Shyamrao Gavali  
**Date generated:** 2025-10-04
