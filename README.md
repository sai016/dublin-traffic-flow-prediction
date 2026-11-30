# Dublin Traffic Flow Prediction

**A big data pipeline combining PySpark ETL, weather-integrated feature engineering and a five-model comparison on Dublin SCATS data.**

MSc dissertation project, Master of Science in Big Data Management and Analytics, Griffith College Dublin (May 2026).

The pipeline forecasts hourly traffic volume at Dublin SCATS junctions **one hour ahead** and turns each forecast into a congestion alert (Normal Flow / Busy / Congestion Likely) shown in an interactive notebook dashboard.

![Dashboard](figures/dashboard_site_6154_rf.png)

## Highlights

- **PySpark ETL** over a 440 MB SCATS sensor dump (May 2025): 739,472 hourly records across 959 junctions
- **Three data sources joined**: SCATS volumes, Met Éireann hourly weather (Dublin Airport) and Smart Dublin GeoJSON site coordinates, giving a 682,795-row master dataset stored as Parquet
- **Five models per junction**: Random Forest, XGBoost, LSTM, GRU and Bidirectional LSTM, all evaluated on a chronological 80/20 split
- **Congestion alert layer** using a site-specific 75th-percentile threshold
- **Interactive dashboard** (ipywidgets) with site and model dropdowns and a site map

## Results

Scope: the five busiest junctions (4071, 172, 35, 6041, 6154). Metrics are on the held-out test partition.

| Model | Mean MAE | Mean RMSE | Mean R² |
|---|---|---|---|
| Random Forest | 528.8 | 716.6 | **0.796** |
| XGBoost | 529.3 | 747.8 | 0.781 |
| GRU | 800.6 | 1052.2 | 0.710 |
| Bi-LSTM | 825.3 | 1033.4 | 0.679 |
| LSTM | 844.6 | 1111.4 | 0.652 |

R² per junction:

| Site | RF | XGBoost | LSTM | GRU | Bi-LSTM |
|---|---|---|---|---|---|
| 4071 | 0.975 | 0.970 | 0.900 | 0.906 | 0.911 |
| 172 | 0.973 | 0.972 | 0.827 | 0.777 | 0.874 |
| 35 | 0.804 | 0.793 | 0.735 | 0.740 | 0.771 |
| 6041 | 0.985 | 0.982 | 0.806 | 0.879 | 0.877 |
| 6154 | 0.242 | 0.186 | -0.011 | 0.054 | -0.035 |

### Key findings

1. **Tree-based models beat deep learning** at this data size (about 720 hourly observations per site). This is consistent with Lam (2024).
2. **The junction matters more than the model.** R² ranges from 0.985 down to about 0.24 for the best model, so models should be selected per junction, not network-wide.
3. **Lag features dominate.** The volume one hour ago and 24 hours ago, plus hour of day, carry most of the signal. Weather features matter little overall because most of May 2025 was clear or cloudy.
4. **Site 6154 is hard to predict** for every model. Its traffic is probably driven by factors outside the feature set.

## Pipeline

```
SCATS volume CSV ─┐
Met Éireann CSV ──┼─► PySpark ETL ─► Master dataset (Parquet) ─┬─► EDA (13 plots)
Smart Dublin JSON ┘  (parse, aggregate,                         ├─► Random Forest, XGBoost
                      classify, join, lag features)             ├─► LSTM, GRU, Bi-LSTM
                                                                └─► Dashboard + congestion alert
```

**Features:** Hour, DayOfWeek, Is_Weekend, Vol_Lag_1h, Vol_Lag_24h, Rainfall, Temperature, Visibility, WindSpeed, and one-hot Weather_Condition (Clear_Cloudy, Fog_Mist, Rain_Drizzle, Snow_Freezing, Storm_Heavy, Unknown).

**Deep learning setup:** 24-hour look-back window, two recurrent layers with dropout 0.2, Adam optimiser, MSE loss, EarlyStopping (patience 5), max 30 epochs, MinMax scaling. Bi-LSTM uses half the units per layer so parameter counts are comparable.

**Alert logic:** predicted volume ≥ 1.10 × site threshold is *Congestion Likely*, ≥ 0.90 × threshold is *Busy*, otherwise *Normal Flow*. The threshold is each site's 75th-percentile hourly volume.

## Tech stack

Python, Apache PySpark, pandas, scikit-learn, XGBoost, TensorFlow/Keras, ipywidgets, Matplotlib, Seaborn, Parquet, Google Colab / Jupyter.

## Data

The raw data is **not included** in this repository because of file size (the SCATS CSV is about 440 MB). Download it from:

| Dataset | Source |
|---|---|
| SCATS detector volumes (May 2025) | [Smart Dublin open data](https://data.smartdublin.ie) |
| SCATS site locations (GeoJSON) | [Smart Dublin open data](https://data.smartdublin.ie) |
| Hourly weather, Dublin Airport (station 532, `hly532.csv`) | [Met Éireann](https://www.met.ie) |

Place the files where the notebook's configuration cell expects them (see the input-file check at the top of the notebook).

## How to run

1. Download the three data files above.
2. Open `YOUR_NOTEBOOK_NAME.ipynb` in Google Colab (recommended) or a local Jupyter environment.
3. Install dependencies: `pip install -r requirements.txt`
4. Run the cells top to bottom: ETL, EDA, machine learning, deep learning, model comparison, dashboard.

A fixed seed (`SEED=42`) is used for reproducibility.

## Limitations

- Evaluation covers **one month** (May 2025), so seasonal generalisation is untested.
- The MinMaxScaler for the deep learning models was fit on train + test data, which introduces slight leakage on the scaling bounds. It affects all five models equally but may make absolute R² marginally optimistic.
- Only the five busiest junctions are modelled.
- The dashboard is a notebook prototype, not a deployed service, and the pipeline is batch only.

## Future work

Spark Structured Streaming ingestion, multi-month data, a site-pooled deep learning model with site embeddings, cyclic hour encoding, spatially aware (graph or Transformer) models, and a deployed operator dashboard.

## Report

The full dissertation, including literature review, methodology and per-site diagnostics, is available in `docs/`.

## Author

**Mani Sai Goud Katakam**, MSc Big Data Management and Analytics, Griffith College Dublin
Supervisor: Bipal Shakya

## Acknowledgements

Dublin City Council and Smart Dublin for the open SCATS data, and Met Éireann for the open hourly weather archive.
