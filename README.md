# NYC Yellow Taxi Big Data Analytics

> Weather-enriched taxi trips on Spark: Meteostat ingestion → time-zone-aware join →
> 58M-row Parquet dataset → fare regression and tip-rate classification.

<p align="center">
  <img alt="rows" src="https://img.shields.io/badge/dataset-58M%2B%20rows-00aa55?style=flat-square&labelColor=2a323d">
  <img alt="runtime" src="https://img.shields.io/badge/ETL%20runtime--70%25-00aa55?style=flat-square&labelColor=2a323d">
  <img alt="rmse" src="https://img.shields.io/badge/fare%20RMSE-3.667%20→%202.141-00aa55?style=flat-square&labelColor=2a323d">
  <img alt="r2" src="https://img.shields.io/badge/R²-0.982-00aa55?style=flat-square&labelColor=2a323d">
</p>

<p align="center">
  <img alt="Course" src="https://img.shields.io/badge/Course-ADSP%2031013-DC143C?style=flat-square&labelColor=2a323d">
  <img alt="UChicago" src="https://img.shields.io/badge/UChicago-Big%20Data%20%26%20Cloud-800000?style=flat-square&labelColor=2a323d">
  <img alt="Term" src="https://img.shields.io/badge/Term-Fall%202025-2a323d?style=flat-square&labelColor=2a323d">
  <img alt="Team" src="https://img.shields.io/badge/Team-group%20project-1f7a3d?style=flat-square&labelColor=2a323d">
</p>

<p align="center">
  <img alt="PySpark" src="https://img.shields.io/badge/PySpark-3.5-E25A1C?style=flat-square&logo=apachespark&logoColor=white&labelColor=2a323d">
  <img alt="Dataproc" src="https://img.shields.io/badge/GCP-Dataproc-4285F4?style=flat-square&logo=googlecloud&logoColor=white&labelColor=2a323d">
  <img alt="GCS" src="https://img.shields.io/badge/Storage-GCS%20%2F%20Parquet-4285F4?style=flat-square&labelColor=2a323d">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white&labelColor=2a323d">
  <img alt="MLlib" src="https://img.shields.io/badge/Spark-MLlib-E25A1C?style=flat-square&labelColor=2a323d">
</p>

---

NYC Yellow Taxi trips from 2024-01-01 to 2025-10-15, joined with hourly Meteostat
weather and modelled two ways: predicting the fare, and predicting how much a
passenger tips.

## Pipeline

```mermaid
flowchart LR
    tlc["NYC TLC trip records<br/>2024-01 … 2025-10"] --> join
    met["Meteostat hourly<br/>NYC weather"] --> join
    join["join on time-zone-aware<br/>pickup / dropoff keys"] --> parq[("58M+ row Parquet<br/>in GCS")]
    parq --> eda["EDA<br/>distributions · demand patterns"]
    eda --> fare["fare regression<br/>RMSE 3.667 → 2.141"]
    eda --> tip["tip-rate classification<br/>7 classes · weighted F1 0.598"]
```

## What is in here

| Notebook | What it does |
|---|---|
| [`fetch_weather`](notebooks/fetch_weather.ipynb) | Pulls hourly NYC observations from Meteostat — temperature, precipitation, wind, pressure, weather code — into a clean time-indexed table |
| [`join_taxi_weather`](notebooks/join_taxi_weather.ipynb) | Joins trips to weather on time-zone-aware pickup/dropoff keys and writes Parquet to GCS |
| [`taxi_EDA`](notebooks/taxi_EDA.ipynb) | Schema, missingness, distributions, fare-vs-distance and time-of-day effects, borough and zone demand patterns |
| [`taxi_fare_pred`](notebooks/taxi_fare_pred.ipynb) | Spark ML regression on trip, spatial, temporal and weather features, with leakage variables excluded |
| [`taxi_tip_pred`](notebooks/taxi_tip_pred.ipynb) | Seven-class tip-rate classification with class weighting, plus error analysis by payment type, distance and hour |

The full write-up is in [`rendered/report.pdf`](rendered/report.pdf).

## Results

**Fare regression** — cross-validated tuning cut RMSE from 3.667 to **2.141**
(R² 0.982) against a linear baseline.

**Tip-rate classification** — a class-weighted seven-class model reached 0.613
accuracy and 0.598 weighted F1. The interesting part is not the headline number:
error analysis across payment type, trip distance and time of day showed
**systematic underprediction in specific trip segments**, which is where a
production version would need segment-specific handling rather than a single
global model.

## Engineering notes

Runtime fell by roughly **70%** through four changes, in rough order of payoff:

1. **CSV → Parquet** — columnar storage plus compression removed most of the scan cost.
2. **Predicate and aggregation pushdown** through Spark SQL DataFrame APIs, so filters
   execute at the scan rather than after materialising.
3. **`maxRecordsPerFile` tuning** to stop the small-files problem inflating task count.
4. **Broadcast joins and caching** for the iterative modelling workloads, where the
   same joined frame is read repeatedly.

The PySpark environment is containerised with Docker so the Dataproc cluster and
local development run the same image.

## Running

The notebooks expect a Spark session and read from GCS. Data is not committed —
trip records come from the
[NYC TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
and weather from [Meteostat](https://meteostat.net/).

## About

Course project for UChicago ADSP 31013 (Big Data Platforms), Autumn 2025.

Jiawei Liu — [LinkedIn](https://www.linkedin.com/in/jiawei-liu-6637122a1/)
