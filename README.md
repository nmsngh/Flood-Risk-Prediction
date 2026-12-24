# Flood Risk Classification

Which locations flooded during a recorded flood event? Our team compared five classifiers using elevation, slope, historical surface water frequency and satellite rainfall across Southeast and East Asia.

**Introduction to Data Science · National Central University, Taiwan · Group 5**  
My contribution was writing the project README and preparing the presentation slides. I documented the workflow and explained how changing the decision threshold affected missed floods and false alarms.

## Data and evaluation

We extracted 25,235 location samples from 142 events (2001–2018) using Google Earth Engine. Of these samples, 3,935 were flooded (15.6%). We trained on the first 113 events and evaluated on the last 29, keeping all samples from each event together.

LightGBM achieved the highest average precision (0.9388) among LightGBM, XGBoost, Random Forest, CatBoost and logistic regression. At a threshold of 0.50, it identified 748 of 795 flooded test samples.

| LightGBM threshold | Recall | Precision | Missed flooded samples | False alarms |
|---|---:|---:|---:|---:|
| 0.50 | 94.1% | 76.6% | 47 | 228 |
| 0.30 | 96.5% | 64.7% | 28 | 418 |

Lowering the threshold caught 19 more flooded samples and generated 190 additional false alarms.

![ROC and precision–recall curves for the five classifiers](model_comparison.png)

SHAP ranked historical water frequency, elevation and slope as the most influential features for LightGBM. The notebook also maps test predictions with Folium.

**Scope.** Rainfall windows include the event day, and the surface water layer includes later observations. We also used the test results to compare models and explore thresholds. These findings describe historical classification and do not establish advance warning performance.

## Data sources

We used [Google Earth Engine](https://earthengine.google.com/) to sample locations from historical flood events and combine four datasets into [a CSV](flood_risk_dataset_GEE.csv).

- **Flood labels and event dates** — [Global Flood Database v1](https://developers.google.com/earth-engine/datasets/catalog/GLOBAL_FLOOD_DB_MODIS_EVENTS_V1), [Tellman et al. (2021)](https://doi.org/10.1038/s41586-021-03695-w). We excluded permanent water and sampled flooded and non-flooded locations. The source data and adaptations are subject to [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Credit the authors, indicate changes and use this material only for noncommercial purposes.
- **Elevation and slope** — [NASA/USGS/JPL-Caltech SRTM v3](https://developers.google.com/earth-engine/datasets/catalog/USGS_SRTMGL1_003), [Farr et al. (2007)](https://doi.org/10.1029/2005RG000183). We derived slope from elevation.
- **Surface water occurrence** — [JRC Global Surface Water v1.4](https://developers.google.com/earth-engine/datasets/catalog/JRC_GSW1_4_GlobalSurfaceWater), EC JRC/Google, [Pekel et al. (2016)](https://doi.org/10.1038/nature20584).
- **Rainfall** — [NASA GPM IMERG V07](https://developers.google.com/earth-engine/datasets/catalog/NASA_GPM_L3_IMERG_V07), [Huffman et al.](https://doi.org/10.5067/GPM/IMERG/3B-HH/07). We aggregated half-hourly precipitation into 1-, 3-, 7- and 14-day totals.

## Run the analysis

1. Open [the notebook](flood_classification.ipynb) in Google Colab.
2. Upload `flood_risk_dataset_GEE.csv` to the runtime's Files panel.
3. Run Sections 2–5 in order. The notebook installs CatBoost and SHAP and generates an interactive HTML map.

To rebuild the CSV, set your Earth Engine project ID in Section 1 and run it with an authorized account. For local Jupyter use, install dependencies with `python -m pip install -r requirements.txt` and put the CSV beside the notebook.
