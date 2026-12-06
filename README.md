# NYC Yellow Taxi Big Data Analytics

> Weather-enriched taxi trips on Spark: Meteostat ingestion → time-zone-aware join → 58.9M-trip Parquet dataset in
> GCS → fare regression and tip-rate classification.

![rows](https://img.shields.io/badge/Dataset-58.9M%20trips-00aa55?style=flat-square&labelColor=2a323d)
![runtime](https://img.shields.io/badge/ETL%20runtime-%E2%88%9270%25-00aa55?style=flat-square&labelColor=2a323d)
![rmse](https://img.shields.io/badge/Fare%20RMSE-3.667%20%E2%86%92%202.141-00aa55?style=flat-square&labelColor=2a323d)
![r2](https://img.shields.io/badge/R%C2%B2-0.982-00aa55?style=flat-square&labelColor=2a323d)

![course](https://img.shields.io/badge/UChicago-ADSP%2031013%20Big%20Data%20%26%20Cloud%20Computing-2a323d?style=flat-square&labelColor=2a323d)
![term](https://img.shields.io/badge/Term-Autumn%202025-2a323d?style=flat-square&labelColor=2a323d)
![scope](https://img.shields.io/badge/Scope-group%20project%20(5)-1f7a3d?style=flat-square&labelColor=2a323d)

![pyspark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![dataproc](https://img.shields.io/badge/GCP%20Dataproc-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![gcs](https://img.shields.io/badge/GCS%20%2F%20Parquet-4285F4?style=flat-square)
![mllib](https://img.shields.io/badge/Spark%20MLlib-E25A1C?style=flat-square)
![docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

NYC Yellow Taxi trips from 2024-01-01 to 2025-10-15, joined with hourly Meteostat weather and modelled two ways:
predicting the fare, and predicting how much a passenger tips.

**My part:** this was a group project of five, and I worked on every stage: the Meteostat weather pull, the
time-zone-aware taxi–weather join and Parquet output, the Spark tuning that cut runtime by about 70%, the Docker and
Dataproc environment, the EDA, both models and the final report.

## Pipeline

```mermaid
flowchart LR
    tlc["NYC TLC trip records<br/>2024-01 … 2025-10"] --> join
    met["Meteostat hourly<br/>NYC weather"] --> join
    join["join on time-zone-aware<br/>pickup / dropoff keys"] --> parq[("58.9M-trip Parquet<br/>in GCS")]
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

Both tasks use a 70/30 random split of all trips (seed 42), and every model is scored on the full 30% test set.

**Fare regression**

| Model | Trained on | RMSE | MAE | R² |
|---|---|---:|---:|---:|
| Linear regression (regularized) | full training set | 3.667 | 1.64 | 0.947 |
| Random forest, default settings | full training set | 3.438 | 1.874 | 0.953 |
| Random forest, tuned with 3-fold CV | 41K-trip sample (0.1%) | **2.141** | **0.834** | **0.982** |

Full-data fits of the tuned forest crashed the kernel, so it was trained on a 0.1% sample. The settings cross-validation
picked (100 trees, depth 10, 64 bins) are much deeper than Spark's defaults (20 trees, depth 5).

**Tip-rate classification** (seven tip tiers, class weights against the imbalance)

| Model | Trained on | Accuracy | Weighted F1 | Weighted precision |
|---|---|---:|---:|---:|
| Logistic regression | 207K-trip sample (0.5%) | 0.525 | 0.576 | 0.649 |
| Random forest | 207K-trip sample (0.5%) | **0.613** | **0.598** | 0.617 |
| Random forest, tuned, refit on all trips | full training set | 0.583 | 0.597 | 0.644 |

Tuning did not move weighted F1; it traded accuracy for precision. The interesting part is not the headline number:
error analysis across payment type, trip distance and time of day showed **systematic underprediction in specific
trip segments**, which is where a production version would need segment-specific handling rather than a single
global model.

## Engineering notes

Runtime fell by roughly **70%** through four changes, in rough order of payoff:

1. **CSV → Parquet** — columnar storage plus compression removed most of the scan cost.
2. **Predicate and aggregation pushdown** through Spark SQL DataFrame APIs, so filters
   execute at the scan rather than after materialising.
3. **`maxRecordsPerFile` tuning** to stop the small-files problem inflating task count.
4. **Broadcast joins and caching** for the iterative modelling workloads, where the
   same joined frame is read repeatedly.

The PySpark environment ran in Docker, so the Dataproc cluster and local development used the same image. The image
definition is not part of this repository.

## Running

The notebooks expect a Spark session and read from GCS. Data is not committed —
trip records come from the
[NYC TLC trip record page](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
and weather from [Meteostat](https://meteostat.net/).

## About

Group project (Group 8) for UChicago ADSP 31013 (Big Data and Cloud Computing), Autumn 2025, by Zihao Huang, Ray Gong,
Leo Liu, Wade Chen and Tom Chen.

---

Jiawei Liu · MS Applied Data Science, University of Chicago · [LinkedIn](https://www.linkedin.com/in/jiawei-liu-6637122a1/)
