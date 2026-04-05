# Urban Heat Island Explorer

Interactive web-based exploration of Urban Heat Island (UHI) classification across three cities using satellite imagery and machine learning.

**[View the Live Explorer](https://mickias-ambaye.github.io/UHI-Explorer/)**

## Overview

This project predicts Urban Heat Island intensity (High / Medium / Low) across three cities:

| City | Country | Grid Points | Model | F1 Score |
|------|---------|-------------|-------|----------|
| Rio de Janeiro | Brazil | 28,488 | XGBoost | 0.96 |
| Santiago | Chile | 21,662 | Random Forest | 0.690 |
| Freetown | Sierra Leone | 14,105 | RF+XGB Ensemble (Transfer) | 0.58 |

Models were trained on labelled satellite data from Rio de Janeiro and Santiago, then transferred to classify Freetown where no ground-truth labels exist.

## Data Sources

- **Sentinel-2 L2A** - 13 optical bands at 10-60m resolution
- **Landsat 8/9** - Thermal band (LWIR11) at 100m
- **Copernicus DEM GLO-30** - 30m elevation
- **3D-GloBFP** - Building footprints with height data (Brazil & Chile only)

## Features

39 engineered features across 4 categories:
- **5 spectral bands**: lwir11, LST, SWIR2_NIR, blue, nir08
- **13 spectral indices**: NDVI, NDBI, NDMI, BSI, EVI, Albedo, and more
- **15 building morphology metrics**: density, compactness, sky view proxy, etc.
- **6 interaction terms**: LST x NDVI, elev x LST, etc.

## Methodology

1. **Data Extraction** - Satellite imagery queried from Microsoft Planetary Computer STAC API
2. **Cloud Masking** - Sentinel-2 SCL + Landsat QA_PIXEL bit flags
3. **Gridding** - 100m resolution with 5x5 pixel neighborhood median (500m x 500m footprint)
4. **Feature Engineering** - 39 features from raw bands, indices, building data, and interactions
5. **QuantileTransformer + PCA** - Per-city normalization; PCA(3) retains 96% variance
6. **Source-Specialist Routing** - High -> Brazil XGB, Medium -> Chile RF, Low -> Combined
7. **Nelder-Mead Calibration** - Probability calibration on pseudo-labels

## Interactive Explorer

The web explorer includes:

- **Overview** - Project summary with animated statistics and city cards
- **EDA** - LST distributions, feature comparisons, correlation matrices across all 3 cities
- **Data Pipeline** - Interactive 7-stage pipeline visualization
- **City Maps** - Full-screen Leaflet maps with Actual/Predicted/Mismatch toggle views
- **Per-City Deep Dives** - Scroll below each map for detailed modeling analysis
- **Modeling** - Model comparison, ablation study, LOCO transfer diagnostics, challenge analysis
- **Insights** - Key findings and city-specific UHI mitigation recommendations with map links

## Project Structure

```
.
├── index.html                      # Interactive web explorer (self-contained)
├── data/
│   ├── brazil_pred.json            # Rio prediction data (sampled)
│   ├── santiago_pred.json          # Santiago actual vs predicted
│   ├── freetown_pred.json          # Freetown predictions
│   └── eda_stats.json              # Precomputed EDA statistics
├── UHI Classification.ipynb        # ML modeling notebook
├── UHI_Data_Extraction.ipynb       # Satellite data extraction notebook
├── dataset_100m_Brazil.csv         # Raw dataset - Rio de Janeiro
├── dataset_100m_Chile.csv          # Raw dataset - Santiago
├── dataset_100m_Sierra_Leone.csv   # Raw dataset - Freetown
├── buildings_Brazil.csv            # Building morphology - Rio
├── buildings_Chile.csv             # Building morphology - Santiago
├── brazil_submission.csv           # Brazil predictions with accuracy
├── Santiago_submission.csv         # Santiago predictions
├── sierra_leone_submission.csv     # Freetown predictions
└── brazil_within_city_predictions.csv
```

## Team

Carolina Trovisco, Filippo Beni, Joao Ponte, Mickias Ambaye, Youness Yachruti, Yousra Sajjad

## Built With

- Python (scikit-learn, XGBoost, pandas, numpy)
- Leaflet.js for interactive maps
- Microsoft Planetary Computer for satellite data
- EY & Hult International Business School Open Science Challenge
