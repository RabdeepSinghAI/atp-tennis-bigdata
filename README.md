# 🎾 ATP Tennis Big Data Analysis

> Scalable Apache Spark pipeline analyzing 150,000+ professional tennis match records to uncover performance trends across Grand Slams, Masters 1000, and regular tour events for the ATP Top 100 players.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3A7D44?style=flat-square&logo=python&logoColor=white)

---

## 📌 Overview

This project builds a full big data pipeline to analyze ATP professional tennis matches from 2000 to 2023. Using Apache Spark for distributed processing, the system ingests, cleans, engineers features, and analyzes over 148,000 match records to answer:

- Do top-ranked players perform better or worse in Grand Slams vs. regular events?
- Which surfaces favor lower-ranked players?
- Who are the biggest Grand Slam over- and under-performers?
- How does Spark compare to pandas at scale?

---

## 🔑 Key Findings

| Finding | Result |
|---------|--------|
| Top 10 players in Grand Slams | Win **7.3% MORE** than in regular events |
| Top 100 players in Grand Slams | Win **5.3% LESS** than in regular events |
| Hardest surface for lower-ranked players | **Grass** (45.7% win rate for Top 100) |
| Biggest Slam over-performer | **Rafael Nadal** (+5.6% delta) |
| Spark vs. pandas at 50× scale | Spark: **21s** · Pandas: **OOM crash** |

---

## 🗂️ Project Structure

```
atp-tennis-bigdata/
├── src/
│   ├── 01_ingest.py              # Download raw CSVs from GitHub
│   ├── 02_clean_and_features.py  # Spark: clean + engineer features
│   ├── 03_analyze.py             # Spark: win rates, surface, slam analysis
│   ├── 04_scalability_benchmark.py  # Spark vs. pandas benchmark
│   └── 05_visualize.py           # Matplotlib charts
├── data/
│   ├── raw/                      # Raw CSV files (auto-downloaded)
│   └── processed/                # Cleaned parquet output
├── output/
│   ├── figures/                  # PNG charts
│   └── *.csv                     # Analysis result tables
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Requirements
- Python 3.9+
- Java 8 or 11 (required by PySpark)
- 8GB+ RAM recommended

```bash
# Install dependencies
pip install -r requirements.txt

# Run the full pipeline in order
python src/01_ingest.py               # Download data
python src/02_clean_and_features.py   # Clean + feature engineering
python src/03_analyze.py              # Run all analyses
python src/04_scalability_benchmark.py # Benchmark Spark vs pandas
python src/05_visualize.py            # Generate charts
```

---

## 📊 Pipeline Architecture

```
Raw CSVs (2000–2023)
     |
     v
[ Stage 1: Ingest ]        Python requests → local CSV files
     |
     v
[ Stage 2: Clean ]         Spark mergeSchema, null removal, dedup
     |
     v
[ Stage 3: Feature Eng ]   rank_group, is_grand_slam, round_weight
     |
     v
[ Stage 4: Analyze ]       Spark SQL aggregations
     |
     v
[ Stage 5: Visualize ]     Matplotlib charts + CSV exports
```

---

## 📈 Sample Results

### Win Rate by Rank Group

| Rank Group | Overall Win % | Grand Slam Win % | Delta |
|------------|---------------|------------------|-------|
| Top 10     | 81.4%         | 88.7%            | +7.3% |
| Top 25     | 68.2%         | 69.1%            | +0.9% |
| Top 50     | 58.7%         | 55.3%            | -3.4% |
| Top 100    | 49.1%         | 43.8%            | -5.3% |

### Surface Win Rates (Top 100 Players)

| Surface | Win % |
|---------|-------|
| Clay    | 52.3% |
| Hard    | 49.8% |
| Grass   | 45.7% |

---

## 📚 Data Source

[Jeff Sackmann ATP Tennis Repository](https://github.com/JeffSackmann/tennis_atp) — the most comprehensive public source for professional tennis match data.

---

## 🏫 Course

CSCI 436/636 — Big Data Management | NYIT | Spring 2026
